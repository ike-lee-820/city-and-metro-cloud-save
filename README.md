# 城市与地铁 社区版 · 云存档服务

独立的 [Cloudflare Worker + D1](https://developers.cloudflare.com/d1/) 部署仓库，供 [city-and-metro-community](https://github.com/ike-lee-820/city-and-metro-community) 客户端使用。

> 社区修改版，非官方；原版版权归 VinsonFung 所有，**仅限非商业使用**。

**固定域名 `https://metro.iobit.de5.net`，不能更换**（已写死在客户端与 `wrangler.toml`）。

## 部署前只需两样东西

1. Cloudflare 账号里该域名所在 zone，且 `metro.iobit.de5.net` 没有已存在的 CNAME 记录
2. 已有 D1 数据库：`f68972da-ced7-4e48-b3b9-dee138a96ced`，名称 `city-and-metro-saves`

在 GitHub 仓库 **Settings → Secrets and variables → Actions** 添加两个 Secrets：

| Secret | 获取方式 |
| --- | --- |
| `CLOUDFLARE_API_TOKEN` | CF 控制台 → My Profile → API Tokens → 创建含 **Edit Cloudflare Workers** 与 **D1:Edit** 权限的令牌 |
| `CLOUDFLARE_ACCOUNT_ID` | CF 控制台任意域名的 Overview 右下角 Account ID |

可选 Repository Variable：`WORKER_NAME` —— 如果 `metro.iobit.de5.net` 已经绑到一个默认 `Hello World` Worker，**填那个 Worker 的名字**，部署时会覆盖模板而不新建 Worker（默认 `city-and-metro-cloud-save`）。

## 一键部署（GitHub Actions）

在 Actions 手动运行 `部署云存档 Worker`；若想推送到 `main` 就自动部署，再加一个 Repository Variable `DEPLOY_ON_PUSH=true`（默认关闭，避免没配 Secrets 时推送产生失败记录）。工作流会依次：

1. 把 `wrangler.toml` 的 `name` 对齐到 `WORKER_NAME`（如设置）
2. 幂等执行 `schema.sql` 建表（`CREATE TABLE IF NOT EXISTS`，不会清空已有存档）
3. `wrangler deploy`，按 `[[routes]]` 绑定自定义域
4. `curl https://metro.iobit.de5.net/api/health`，断言返回 `{"ok":true,"service":"city-and-metro-cloud-save","d1":true}`

健康检查若仍返回 `Hello World`，工作流会明确报错，说明 `WORKER_NAME` 不对或部署到了别的 Worker。

## 本地部署（不用 Actions）

```bash
git clone https://github.com/ike-lee-820/city-and-metro-cloud-save.git
cd city-and-metro-cloud-save
npx wrangler login
npx wrangler d1 list                                             # 确认数据库名
npx wrangler d1 execute city-and-metro-saves --remote --file=./schema.sql
npx wrangler deploy
```

同样地：若域名已被默认模板占用，先把 `wrangler.toml` 的 `name` 改成那个 Worker 的名字，避免新建 Worker 抢域失败。

## 验证

```bash
curl -i https://metro.iobit.de5.net/api/health
```

- 期望：`{"ok":true,"service":"city-and-metro-cloud-save","version":1,"d1":true}`
- 响应头含 `access-control-allow-origin: *`（客户端跨域需要）
- 只返回 `Hello World` → Worker 代码没部署上去
- 403 `policy_default_denied` → Cloudflare Access / 防火墙拦截，给该 hostname 加 bypass
- 522/521 → Worker 未运行或自定义域没绑上
- `D1 数据库未绑定` → D1 binding 变量名必须是 `DB`

## 服务说明

- 无账号体系：客户端随机生成同步码，服务端只存 `SHA-256(同步码)` 作为 `account_id`，不保存明文
- 存档正文是原版存档信封原文，Worker 只做存取，不解析、不参与任何游戏计算
- 配额：单存档 8 MB / 每账号 50 个存档 / 每账号 100 MB
- 所有响应带 CORS 头，供本地文件、Electron 与 Capacitor 客户端接入

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/api/health` | 健康检查（无需同步码） |
| GET | `/api/saves` | 列出云端存档元数据 |
| GET | `/api/saves/:slotId` | 取存档信封原文 |
| PUT | `/api/saves/:slotId` | 上传 `{meta, text}`，可用 `If-Match` 做版本校验 |
| DELETE | `/api/saves/:slotId` | 删除 |

除 `/api/health` 外都需要 `Authorization: Bearer <同步码>`（≥20 字符）。

客户端配置、同步逻辑与排查表见主仓库的 `README.community.md`；`README.worker.md` 是原 Worker 目录自带的部署说明。
