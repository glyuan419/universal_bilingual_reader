# Universal Bilingual Reader — Atlas Shell (v2.6.0)

本仓库仅托管 **Universal Bilingual Reader (UBR)** 的个人纯 Web 只读外壳（Atlas `index.html`），不再在 Git 仓库内存储 `library/` 论文包。

## 使用方式
1. 在主力电脑本地通过 **Matrix / Codex** 挂载本地 `library/` 文件夹进行离线精读与批注。
2. 增删论文 `.zip` 后，双击本地 `library/` 里的 `update_catalog.bat` 生成最新 `catalog.json`，由 Google Drive Desktop 自动同步上云。
3. 在其他设备浏览器打开本 GitHub Pages 站点，点击 **连接 Google Drive** 并填入你的 OAuth Client ID 与云盘文件夹链接（仅申请 `drive.readonly` 只读权限，配置仅保存在本机 `localStorage`），即可浏览书库并支持导出单篇纯净 `Leaf` HTML。

## 引擎更新
将新版外壳包解压覆盖仓库根目录并推送至 `main` 分支，GitHub Actions 会自动刷新 `sw.js` 缓存并发布。
