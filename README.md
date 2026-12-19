# Universal Bilingual Reader — Atlas Shell (v2.6.2)

本仓库仅托管 **Universal Bilingual Reader (UBR)** 的个人纯 Web 只读外壳（Atlas `index.html`），不再在 Git 仓库内存储 `library/` 论文包。

## 使用方式
1. 在主力电脑本地通过 **Matrix / Codex** 挂载本地 `library/` 文件夹进行离线精读与批注。
2. 增删论文 `.zip` 或更新外壳后，双击根目录一体化脚本 `sync_ubr.bat`，自动生成 `library/catalog.json`（含等效页数估算，由 Google Drive Desktop 同步上云）并按需推送外壳改动。
3. 在其他设备浏览器打开本 GitHub Pages 站点，点击 **连接 Google Drive 书库** 完成只读授权（`drive.readonly`）即可浏览书库、按篇幅排序、刷新保留当前论文页，并支持导出单篇纯净 `Leaf` HTML。

## 引擎更新
将新版外壳包解压覆盖仓库根目录并推送至 `main` 分支，GitHub Actions 会自动刷新 `sw.js` 缓存并发布。
