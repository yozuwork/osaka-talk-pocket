# 大阪旅行日語
手機用情境單字卡。入口為 `site/index.html`，不依賴外部圖片或字型。
公開版使用虛構的入住姓名範例。

## 部署至 GitHub Pages
1. 將專案推到自己的 GitHub repository（Git 的 `origin`）。
2. 執行 `npm ci`、`npm run deploy`。
3. 首次部署後，在 **Settings → Pages** 選擇 **Deploy from a branch**，來源為 `gh-pages` 的 `/(root)`。
4. 之後更新 `site/index.html`，提交到 `main`，再執行 `npm run deploy`。

這是 ChatGPT Sites 第 5 版的匯出，不會與原站自動同步。每次匯出更新前請檢查並移除不適合公開的資料。
