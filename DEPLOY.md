# 部署指南 · 抓小猫

> 手机/电脑都能玩，免费，无需服务器。

## 第一步：创建 GitHub 仓库

1. 打开 https://github.com ，登录你的账号
2. 点右上角 + 号 → "New repository"
3. 仓库名填 `catch-the-cat`（或你喜欢的名字）
4. 选 Public（公开）
5. 不要勾选任何初始化选项（README、.gitignore 都不选）
6. 点 "Create repository"

## 第二步：上传文件

创建完仓库后，页面会显示上传指引。选择 "uploading an existing file" 这条路径：

1. 点 "uploading an existing file" 链接
2. 把整个 AIGAME 文件夹里的所有文件和子文件夹，拖拽到浏览器上传区域
   （index.html、GAME_DESIGN.md、cats/ 文件夹……全部拖进去）
3. 底部 "Commit changes" 直接点绿色的 "Commit changes" 按钮

## 第三步：开启 GitHub Pages

1. 进入仓库首页，点顶部的 "Settings"
2. 左侧菜单点 "Pages"
3. "Branch" 下拉选 `main`，旁边选 `/ (root)`，点 "Save"
4. 等 30 秒，刷新页面，顶部会出现一行绿色提示：
   "Your site is live at https://你的用户名.github.io/catch-the-cat/"

## 完成

点那个网址，手机电脑都能打开。
把这个链接发微信给朋友也能直接玩。

## 以后更新游戏

每次开发改了文件后，重复上传步骤（拖拽覆盖旧文件 → Commit），
GitHub Pages 会自动更新，30 秒后刷新网页就能看到新版。
