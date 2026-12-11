# 人力通 · 移动端（前端）

人力系统移动端只读页面的纯前端代码：**5 个 Tab**（待办 / 人员 / 培训 / 薪酬 / 通知）+ 登录页，单文件 `index.html`，无构建步骤。

后端（Node.js + MySQL）**不在本仓库**，独立部署在内网服务器，前端通过 API 地址访问。

## 在线访问

**https://llmjyjx.github.io/hr-mobile-frontend/**

当前后端地址：`https://hundreds-correction-princess-clock.trycloudflare.com`（Cloudflare Quick Tunnel，隧道重启会变，变了改 `index.html` 的 `<meta name="api-base">` 或配置仓库 Variables `API_BASE_URL`）

推送 `main` 分支即自动发布（工作流 `.github/workflows/deploy-pages.yml`）。
首次使用需在 **Settings → Pages → Source** 选择 **GitHub Actions**。

## 配置后端地址（重要）

前端是纯静态页，必须知道后端在哪。地址写在 `index.html` 的 `<head>` 里：

```html
<meta name="api-base" content="https://你的后端地址">
```

- 留空 `content=""` 表示**同源**（前端与后端由同一个域名提供，如 Nginx 反代 `/api`）
- 填完整地址则表示**跨域**调用后端（后端已开启 CORS）

后端换地址后，两种改法：

1. 直接改这一行 → 提交推送，Pages 自动重新发布；
2. 不改代码：仓库 **Settings → Secrets and variables → Actions → Variables** 新建 `API_BASE_URL`，工作流发布时会自动覆盖。

## 对接的后端接口

| 接口 | 说明 |
|---|---|
| `POST /api/login` | 登录，返回 JWT |
| `GET /api/bootstrap` | 首页聚合数据（按登录用户权限过滤） |
| `GET /api/health` | 健康检查 |

登录态存 `localStorage.hrMobileToken`；接口返回 401 时自动回到登录页。

## 本地预览

```bash
# 只开静态页（需先把 api-base 改成后端地址，否则同源请求会 404）
python3 -m http.server 8080
# 打开 http://localhost:8080
```

## 说明

- 页面内所有数据均为**只读展示**，无新增/编辑/审批/导出入口
- 敏感字段（身份证、手机号）由后端脱敏后返回，前端不再二次处理
- `index.html` 内置一份兜底数据，仅用于后端不可达时避免白屏
