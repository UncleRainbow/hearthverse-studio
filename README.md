# 烟火诗意工作室 · 静态官网站点包

生成时间：2026/12/25 23:43:40。
站点为纯静态文件，无构建步骤、零外部依赖，可部署到任意静态托管。

## 站点内容

- `index.html` — 官网首页（hero / 游戏列表 / 试玩弹层 / 页脚）
- `about.html` — 关于我们
- `games/<slug>/index.html` — 每个游戏的试玩页（素材物化为包内相对路径文件）
- `.nojekyll` — GitHub Pages 跳过 Jekyll 处理（保留原样文件）

## 收录游戏

- **元素炼成** → `games/game-2f56728e/index.html`
- **星河节拍** → `games/game-a393d4ca/index.html`
- **萤火消消** → `games/game-afbb7a2a/index.html`
- **星云合成** → `games/game-5a8e9b33/index.html`
- **竹林灵蛇** → `games/game-6531f48e/index.html`
- **星图配对** → `games/game-2b2d687e/index.html`
- **菜园保卫战** → `games/game-3e5215b5/index.html`
- **深海排雷** → `games/game-fec045ff/index.html`
- **风景拼图** → `games/game-9247b7df/index.html`
- **弹珠花房** → `games/game-a1ef7ae1/index.html`
- **屋檐上的猫** → `games/game-9680a528/index.html`
- **萤火迷宫** → `games/game-8b581b30/index.html`
- **星落棋盘** → `games/game-60dadd51/index.html`

## 部署到 GitHub Pages（免费托管）

1. 在 GitHub 新建一个仓库（如 `my-games`，公开仓库免费）。
2. 解压本包，把**包内全部文件**（含 `.nojekyll`）上传到仓库根目录：
   - 网页端：仓库页「Add file → Upload files」拖入全部文件后 Commit；
   - 或命令行：`git init && git add -A && git commit -m "site" && git remote add origin <仓库地址> && git push -u origin main`。
3. 仓库「Settings → Pages → Build and deployment」，Source 选「Deploy from a branch」，分支选 `main` / 目录 `/(root)`，保存。
4. 等待 1~2 分钟，访问 `https://<用户名>.github.io/<仓库名>/` 即为官网首页。
   - 想用 `https://<用户名>.github.io/` 根域名：仓库名用 `<用户名>.github.io`。
5. 后续更新游戏：重新生成站点包并覆盖上传即可（页面全部为相对路径，子路径部署无需配置）。

## 其他托管方式

- 任意静态服务器：解压后直接托管本目录（入口 `index.html`），如 `npx serve .`、
  Nginx `root` 指向本目录、对象存储静态网站托管（OSS/COS/COS+CDN）等。
- 本地预览：解压后 `npx serve .` 或 `python3 -m http.server`，浏览器打开本机地址。
