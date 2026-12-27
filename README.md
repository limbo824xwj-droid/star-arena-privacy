# 星域合约 · 隐私政策（公开页面）

本目录是《星域合约》Android 应用的隐私政策公开页面源文件，用于 TapTap 开发者后台「隐私政策链接」。

- 线上地址（GitHub Pages）：<https://limbo824xwj-droid.github.io/star-arena-privacy/>
- 上线状态：已上线（2026-12-27 验证 HTTPS 200；线上页面与本地 `index.html` 字节完全一致；HTTP 自动 301 到 HTTPS）
- 运营主体 / 开发者：超脑工作室
- 联系邮箱：2418463251@qq.com
- 更新日期 / 生效日期：2026-12-27 · v1.0
- 适用：Android 版「星域合约」v1.3.0（包名 `com.stararena.app`）及本页面

## 内容要点（与 APK 实际行为一致）

- 完全离线、无 INTERNET 权限、不申请任何系统权限
- 无账号、无登录、无广告/统计/推送/支付 SDK、无第三方 SDK
- 不收集、不上传、不共享任何个人信息
- 游戏记录仅保存在本机 WebView `localStorage`；CSV 仅在用户主动导出时由系统保存到本机
- 本地数据可通过「系统设置 → 应用 → 星域合约 → 清除数据」或卸载删除

## 发布方式

页面为单文件静态 HTML（`index.html`），无外部字体/图片/脚本/统计，托管于 GitHub Pages：

- 仓库：<https://github.com/limbo824xwj-droid/star-arena-privacy>（公开）
- 分支：`main`，根目录 `index.html`
- 修改 `index.html` 并在仓库提交后，GitHub Pages 会自动重新发布（一般 1–2 分钟生效）

**以后怎么改**：编辑本目录 `index.html` 后，把新文件上传/提交到 GitHub 仓库根目录（网页端 Add file → Upload files，或命令行 `git` / GitHub API）；生效后打开线上地址核对。本次发布由本机通过 GitHub API 完成（仓库创建、上传 `index.html`/`README.md`/`.nojekyll`、开启 Pages）。

**不要把链接换成 TapTap 论坛帖**：TapTap 审核明确暂不接受论坛帖承载隐私政策；本页面是独立的静态页面。

> 注意：这是《星域合约》的隐私政策页面，不是 TapTap 平台自身的隐私政策。更新政策时请同时更新页面内的「更新日期」与版本号，并保持与 App 内实际行为一致。
