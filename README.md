# 江同学 — 个人介绍页

江同学的个人介绍网页，适合微信朋友圈和社交平台分享。

## 本地预览

用浏览器直接打开 `index.html` 即可。

## 部署

推送到 GitHub Pages：

1. 创建 GitHub 仓库 `jiang-tongxue`
2. 推送代码到 `main` 分支：
   ```bash
   git init
   git add index.html README.md
   git commit -m "初始化江同学个人介绍页"
   git branch -M main
   git remote add origin https://github.com/<用户名>/jiang-tongxue.git
   git push -u origin main
   ```
3. 仓库 Settings → Pages → Source: Deploy from a branch → 选择 `main` 分支，目录选 `/ (root)` → Save
4. 等待构建完成，访问 `https://<用户名>.github.io/jiang-tongxue/`
