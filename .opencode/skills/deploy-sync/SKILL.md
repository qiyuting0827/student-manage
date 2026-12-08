---
name: deploy-sync
description: 静态应用上线与跨设备云同步：GitHub Pages 发布、Supabase 表/RPC、Cloudflare 中转、PWA 图标与离线、同步码、验收与排错。用于"上线/发布/加云同步/跨设备同步/同步不了/连不上 Supabase/PWA/应用图标"等请求。
---

# 静态应用上线与同步（GitHub Pages + Supabase + Cloudflare）

适用：纯静态 HTML/CSS/JS 应用需要公网访问、跨设备共享少量数据，并希望安装到手机。全流程已在 vocab-drill 实测。

## 0. 三条原则

1. **应用托管与数据同步分离**：应用放 GitHub Pages；数据放 Supabase；网络不通时加 Cloudflare 中转。不要把整套应用发布到中转站。
2. **只在服务端使用强密钥**：前端和仓库只放 Supabase publishable/anon key；`service_role`、secret key 绝不进前端、仓库或聊天记录。
3. **同步码就是数据钥匙**：用 25 位以上随机码；不同应用/不同用户用不同码；不要用姓名、日期等可猜值。

## 1. 架构

```text
手机/电脑浏览器（可安装为 PWA）
  ├─ GitHub Pages：index.html + JS/CSS + manifest + sw.js
  ├─ localStorage：本机数据、同步码、revision
  └─ POST https://<relay>/?p=/rest/v1/rpc/app_sync_get|put
        └─ Cloudflare 中转（转发请求，带 publishable key）
              └─ Supabase RPC
                    └─ public.app_sync（code + payload jsonb + revision）
```

- Supabase 域名在部分网络被 SNI 重置，浏览器不要直连 `*.supabase.co`。
- 中转只做 HTTP 转发，不保存业务数据；数据在 Supabase。
- 应用更新走 GitHub Pages；中转只在同步接口变化时更新。

## 2. GitHub Pages 发布

1. 仓库推到 GitHub，默认分支 `main`。
2. 添加 `.github/workflows/deploy-pages.yml`：

```yaml
name: Deploy static site to GitHub Pages
on:
  push: { branches: [main] }
  workflow_dispatch:
permissions:
  contents: read
  pages: write
  id-token: write
concurrency:
  group: pages
  cancel-in-progress: true
jobs:
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with: { path: . }
      - id: deployment
        uses: actions/deploy-pages@v4
```

3. 仓库 Settings → Pages → Build and deployment → Source 选 **GitHub Actions**。
4. push 后 Actions 成功，访问 `https://<user>.github.io/<repo>/`。
5. 资源路径用相对路径；更新后加 `?v=<commit>` 绕过 10 分钟缓存。
6. 自定义域名：Settings → Pages → Custom domain，按提示配 DNS 并开 HTTPS。

## 3. Supabase：表与 RPC

免费版限制：同一所有者跨所有组织最多 2 个 active 免费项目。**新应用优先复用现有项目**，不要为每个应用建新项目。

在 SQL Editor 执行（按应用改 `app_sync` 前缀）：

```sql
create table if not exists public.app_sync (
  code text primary key,
  payload jsonb not null,
  revision bigint not null default 1,
  updated_at timestamptz not null default now()
);
alter table public.app_sync enable row level security;
revoke all on table public.app_sync from anon, authenticated;

create or replace function public.app_sync_get(p_code text)
returns jsonb language sql security definer set search_path = public as $$
  select jsonb_build_object('payload', payload, 'revision', revision, 'updatedAt', updated_at)
  from public.app_sync where code = p_code;
$$;

create or replace function public.app_sync_put(p_code text, p_payload jsonb, p_revision bigint)
returns jsonb language plpgsql security definer set search_path = public as $$
declare v_row public.app_sync%rowtype;
begin
  insert into public.app_sync as t (code, payload)
  values (p_code, p_payload)
  on conflict (code) do update
    set payload = excluded.payload,
        revision = t.revision + 1,
        updated_at = now()
    where t.revision = p_revision
  returning * into v_row;
  if v_row.code is null then
    raise exception 'revision conflict' using errcode = '40001';
  end if;
  return jsonb_build_object('payload', v_row.payload, 'revision', v_row.revision, 'updatedAt', v_row.updated_at);
end;
$$;

revoke all on function public.app_sync_get(text) from public;
revoke all on function public.app_sync_put(text, jsonb, bigint) from public;
grant execute on function public.app_sync_get(text) to anon, authenticated;
grant execute on function public.app_sync_put(text, jsonb, bigint) to anon, authenticated;
```

- 表对 anon 直接查询应返回 `42501 permission denied`，这是正确的；只允许 RPC。
- 同项目多应用：每应用一组独立表/RPC，或共用一张表但用 `<app>_<code>` 命名空间。
- 同步码 25 位随机字符，足以隔离数据。

## 4. Cloudflare 中转

### 4.1 接口契约

中转把 Supabase REST 路径作为查询参数，例如：

```text
POST https://lz-sync.pages.dev/?p=%2Frest%2Fv1%2Frpc%2Fapp_sync_get
Headers: apikey: <publishable>; Authorization: Bearer <publishable>; Content-Type: application/json
Body: {"p_code":"..."}
```

`put` 路径为 `/rest/v1/rpc/app_sync_put`，body `{"p_code":...,"p_payload":{...},"p_revision":...}`。
响应就是 Supabase RPC 的 JSON：`{payload,revision,updatedAt}` 或 `null`。

### 4.2 部署要求

- Cloudflare Pages Function 或 Worker 均可；只接受 `POST/OPTIONS`，只允许 `/rest/v1/rpc/<白名单>`。
- 转发客户端 `apikey`/`Authorization`，或服务端注入 publishable key；不要注入 secret key。
- CORS 允许应用域名；限制 body 2MB；校验 code 16–128、payload 为对象、revision 为整数/null。
- 对非白名单路径、非 GET/POST、跨域异常请求直接 400/403。
- 部署后先测健康检查：`GET <relay>/?p=/rest/v1/` 应返回 Supabase 401/200，而不是 HTML 或 404。
- 不要把整套应用发布到中转；中转站点可以是占位页或仅函数。

## 5. 客户端同步（默认全自动）

用户只应看到**同步码 + 状态**，不要出现「上传到云端 / 从云端恢复 / 测试连接 / 立即同步」等手动按钮。同步是后台行为，失败不阻塞使用。

1. **同步元数据与业务数据分离**：单独存 localStorage（如 `app.sync.v1` = `{code,lastAt,localAt,serverAt,dirty,forcePull,failed}`）。不要把同步码放进业务快照，否则应用云端数据时会把自己的码覆盖掉。
2. **首次生成**：本地已有数据且无同步码时，自动生成 25 位码并开始上传；全新空设备不自动生成，设置页提供「粘贴已有同步码」一次性连接。
3. **启动先拉取**：有码先 `get`。远端无数据 → 推送本地；远端有数据且不是本机刚推的版本 → 应用远端；本机有未上传修改且比远端新 → 推送本地。不要无条件用本地覆盖云端。
4. **自动上传**：业务 `save()` 成功后标记 `dirty=true`，防抖 1.5–2 秒推送；推送期间又有修改，保留 dirty 并在完成后补推一次。
5. **自动拉取**：启动、回到前台（`visibilitychange`）、`online`、窗口聚焦，以及可见时每 45–60 秒拉取一次；输入框/文本域/下拉聚焦时跳过，8 秒后重试，避免打断编辑。
6. **并发控制**：RPC 方案带 `revision`，冲突（40001）拉取后合并重试；直接表方案每次写显式更新 `updated_at`，用 `PATCH ...&updated_at=eq.<旧值>` 或 `POST` + 唯一键冲突检测，返回空数组/409 视为冲突。
7. **冲突策略**：个人/班级整包数据默认「后写覆盖」（LWW），先比较服务端 `updated_at` 与本地 `localAt`；不要做字段级合并，容易把删除又合并回来。确有共享编辑需求再做记录级合并。
8. **应用远端**：解密 → `migrate()` → 在 `applyingRemote=true` 中 `save(true)`（防止回环上传）→ 重渲染当前页，不要强制跳首页 → 更新 `serverAt/lastAt`、清 dirty。
9. **状态 UI**：未连接 / 同步中 / 已同步+时间 / 同步失败+自动重试；只保留「复制同步码」和可选的「退出同步」。退出只删本机同步元数据，不删本机与云端数据。
10. **删除要传播**：整包快照天然传播删除；本地删除后必须立即推整份快照，不能只做并集。换设备时先确认旧设备能上传，再在新设备连接。

## 6. PWA 与图标

### 6.1 manifest

`manifest.webmanifest` 放应用根：

```json
{
  "name": "应用名",
  "short_name": "应用名",
  "start_url": "./index.html",
  "scope": "./",
  "display": "standalone",
  "background_color": "#f5f6f8",
  "theme_color": "#2563eb",
  "icons": [
    { "src": "icons/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "icons/icon-512.png", "sizes": "512x512", "type": "image/png" },
    { "src": "icons/icon-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ]
}
```

- 图标至少 192/512，另做 180 apple-touch；maskable 图标四周留安全边距。
- 可用 Pillow 生成：纯色底 + 白色字/图形；同一源图缩放导出。
- `index.html` head 加 manifest、`theme-color`、`apple-touch-icon`、`apple-mobile-web-app-capable`。

### 6.2 Service Worker

- 只处理同源 GET；跨域请求和所有 POST（尤其同步接口）直接放行，不缓存。
- `install` 预缓存应用壳（HTML、JS、manifest、图标），`skipWaiting()`。
- `activate` 删除旧版本缓存，`clients.claim()`。
- 导航请求 network-first，失败回退缓存的 `index.html`；静态资源 network-first 或 stale-while-revalidate。
- 缓存名带版本；改应用壳后更新版本。
- 注册：

```js
if ('serviceWorker' in navigator) {
  window.addEventListener('load', function () {
    navigator.serviceWorker.register('sw.js', { updateViaCache: 'none' }).catch(function () {});
  });
}
```

- 验证：`getRegistration()` 最终 `active.state === 'activated'`、`controller === true`、`caches.keys()` 有当前版本；首次检查可能仍在 installing，等 2 秒再读。

### 6.3 安装与离线

- Android Chrome：菜单「安装应用 / 添加到主屏幕」。
- iPhone Safari：分享 → 添加到主屏幕。
- 安装后独立窗口、有图标；首次联网加载后应用壳可离线，云同步仍需联网。
- 数据仍在本机 localStorage；换设备用同步码恢复，不要指望 PWA 安装自动同步。

## 7. 部署顺序

1. Supabase 建表/RPC，测 `get` 返回 null、`put` 返回 revision 1。
2. 部署 Cloudflare 中转，测 RPC 路径与 CORS。
3. 客户端切到中转地址，改版本参数，跑测试。
4. push GitHub Pages，等 Actions 成功。
5. 线上验证创建同步码、上传、清空 localStorage 后输入同步码恢复。
6. 上传 manifest/sw/icons 后再验证 PWA 安装与离线。

## 8. 验收清单

- [ ] 应用首页 200，Console 0 error，手机宽度无横向溢出。
- [ ] 同步接口健康检查通过，未带 key 时不会泄露数据。
- [ ] 新建同步码 → 上传 → 第二台设备/清空 localStorage → 输入同步码恢复名单、历史、错题。
- [ ] `revision` 冲突能拉取合并，不静默覆盖。
- [ ] manifest/sw/icons 均 200；SW `activated`、`controller:true`、缓存存在。
- [ ] 断网重开仍能进入应用；同步显示离线/失败但不丢本机数据。
- [ ] Android/iPhone 可添加到主屏幕，独立窗口打开。

## 9. 排错表

| 现象 | 原因 / 处理 |
|---|---|
| 打开 supabase.co 重置/超时 | 网络拦 SNI；必须走中转 |
| 中转返回 `bad path` | 路径不是 `?p=/rest/v1/...`，或中转只支持特定路由 |
| `PGRST102 Empty or invalid json` | POST body 未发送/被引号吃掉；用 `--data-binary @file` 重测 |
| `42501 permission denied for table` | 直接查表被 RLS/revoke 拒绝，正常；改走 RPC |
| `relation ... does not exist` / schema cache | 没建表或没刷新 schema；重跑 SQL |
| `40001 revision conflict` | 两端并发写；拉取合并后用新 revision 重试 |
| `401 Secret API key required` | 没带 apikey；带 publishable key，别用 secret |
| 同步一直“连接中” | 中转冷启动/网络慢；3–5 秒属正常，检查健康接口 |
| 页面旧版 | 缓存；加 `?v=<commit>` 或强刷 |
| manifest 200 但无法安装 | 缺 192/512 图标、SW 未 activated、非 HTTPS、start_url 跨 scope |
| SW `active:null` | 首次安装未完成，等待 2 秒；仍失败查预缓存 404 |
| 离线打不开 | SW 未控制页面或未缓存 index；检查 fetch 分支与缓存版本 |
| GitHub Actions 成功但站点没更新 | Pages Source 不是 GitHub Actions；或缓存未刷新 |
| GitHub Actions 绿但部署没触发 | secret 为空时脚本可能 `exit 0`；看日志是否真的调用了 hook |
| 中转改了但线上没变 | 中转需重新部署；应用更新不会自动更新中转 |
| 两台设备互相覆盖 | 启动先拉取、写入带 revision、冲突合并；重要数据先导出备份 |

## 10. 安全与额度

- 同步码是唯一凭据；泄露等于数据泄露。学生姓名/成绩属个人信息，必要时先加密再上传。
- `service_role`/secret key 只放服务端，绝不进前端；publishable key 可公开。
- 表开启 RLS 并 revoke anon 直接权限，只开 RPC；RPC `security definer` 固定 `search_path`。
- 备份：控制台导出 `students/history/mistakes` JSON；恢复前先退出同步。
- Supabase 免费项目有限；复用项目、分表/分命名空间，别为每个小应用建项目。
- Cloudflare/Netlify 免费额度有限；中转只在同步代码变化时部署，普通应用更新走 GitHub Pages。
- 删除云端数据前确认；同步是整包快照，误删会传播。

## 11. 参考实现

### 11.1 乐智托管（全自动 + 直表 + AES-GCM）

- 应用：`https://qiyuting0827.github.io/student-manage/`（v2.13.0 起全自动，无手动同步按钮）
- 中转：`https://lz-sync.pages.dev`（Cloudflare Pages `_worker.js`）
- 表：`public.sync(code text primary key, payload text, updated_at timestamptz)`，客户端 PBKDF2 + AES-GCM，云端只存 `{iv,ct}`
- 自动：保存后 1.8s 防抖上传；启动/可见/联网/聚焦/每 45s 拉取；`updated_at` 乐观锁；冲突比较 `localAt` 后 LWW
- 元数据：`localStorage['bzr-workbench-sync-v1']`，不放进业务快照

### 11.2 vocab-drill（RPC + revision）

- 应用：`https://qiyuting0827.github.io/vocab-drill/`
- 中转：`https://lz-sync.pages.dev/`（Cloudflare 通用 Supabase 代理）
- RPC：`vocab_sync_get` / `vocab_sync_put`
- 同步码 25 位；PWA `manifest.webmanifest` + `sw.js` + `icons/`
- 测试：`node --test "vocab-drill/*.test.js"`（48 项）
- 该实现可直接作为模板；新应用只需替换表/RPC 前缀、同步码、manifest 名称与图标。

## 12. 回复格式

1. 一句结论/根因。
2. 具体步骤与路径（写全）。
3. 预期结果。
4. 失败对应排查项。
5. 验证命令或线上地址。

## 13. 本机已确认的项目配置

- Supabase 项目 URL：https://ruscbaukapxxlzwburre.supabase.co
- Publishable key：sb_publishable_XSUF6UfFcymamNqBdJwWkQ_YPieFolG（可公开，仅用于前端/中转；**不是** secret/service_role，不要替换成 secret）
- 中转：https://lz-sync.pages.dev/?p=<路径>（通用 Supabase 代理）
- 本应用（pvz-spelling / 单词花园）表与 RPC 前缀：pvz_sync，即 public.pvz_sync 表与 pvz_sync_get / pvz_sync_put 函数。新建时不要改动其他应用的 pp_sync / ocab_sync_* 对象。
