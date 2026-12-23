# 液压与气压传动刷题助手

这是一个可部署为分享链接、可添加到手机桌面的 PWA 静态网页应用。

## 本地预览
直接用浏览器打开 `index.html` 可以进行基础体验。离线安装和 Service Worker 需要通过 HTTPS 网站或 localhost 运行。

## 发布成分享链接（推荐 GitHub Pages）
1. 登录 GitHub，新建一个公开仓库，例如 `hydraulic-quiz`。
2. 上传本文件夹内的 `index.html`、`manifest.webmanifest`、`sw.js`。
3. 进入仓库 Settings → Pages。
4. 在 Build and deployment 中选择 Deploy from a branch，分支选 `main`、目录选 `/ (root)`，保存。
5. 等待发布完成，复制 GitHub Pages 给出的 HTTPS 链接发给同学。

也可以部署到 Netlify、Cloudflare Pages 等静态网站托管服务。

## 说明
- 不需要 ChatGPT 账号；任何拿到链接的人都能打开。
- 每位使用者的答题记录保存在自己的浏览器本地，彼此独立。
- 清理浏览器数据会清除本机记录；当前版本没有云端同步、排行榜或管理员后台。
- 当前内置知识点按上传的复习资料整理，客观题为依据知识点生成的练习题；老师指定的教材计算题和识图题尚未纳入。
- 如要发布为微信原生小程序，需要另行开发微信小程序前端并完成微信公众平台注册、审核和发布流程。
