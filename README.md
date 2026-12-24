# 數學魔法師的奇幻冒險王國（v6・最終完整版）

## v6 已完整保留 v5 正確項目
- 全 7 關魔王立繪（`assets/boss_1.png`～`boss_7.png`）與專屬背景（`assets/bg_1.jpg`～`bg_7.jpg`）。
- 賽璐璐青藍神殿畫風與深色 HUD，已移除 `hue-rotate` 染色濾鏡。
- 跨裝置 PWA（`viewport-fit=cover`、`manifest.json`、圖示）。

## v6 補齊項目
1. **神殿召喚獸被動加成**：實裝 `getSummonBonuses()`，並在商店與夥伴頁面、過關結算視窗顯示加成說明（每隻 +2 金幣上限 +10、會心 +1 秒上限 +5）。
2. **本機存檔備援**：保留 `localStorage`（`math_wizard_kingdom_v3`）與 `notebookAppApi` 雙軌讀寫。
3. **外部 JSON 題庫擴充**：新增 `questions.json` 範本與自動載入機制，未來可直接編輯 `questions.json` 擴充題目而不用改程式碼。

## 上傳方式
解壓縮後，將所有檔案（`index.html`、`manifest.json`、`questions.json`、`README.md` 與 `assets/`）上傳到 `giku5269/math-game` 的 `main` 分支根目錄覆蓋並 Commit 即可。
