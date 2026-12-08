# 山歌有字｜客語拼音 × 歌曲創作靈感

純原生 HTML、CSS、JavaScript 製作的客語詞彙與歌曲靈感工具。沒有建置步驟或外部執行期，可直接放到 GitHub，並以 Render Static Site 發佈。

## 功能

- 30 筆客語詞彙，含四縣腔、海陸腔、大埔腔拼音，以及 IPA、英文近似音、日語、韓語與台羅創作參考。
- 即時搜尋、分類篩選、腔調切換及一鍵複製拼音。
- 隨機或自選主題、曲風、情緒及人聲，生成含歌名、故事、主副歌、拼音、翻譯、押韻提示與關鍵詞的創作提案。
- 依條件組合 Suno / Udio 英文 Style Prompt 和結構化歌詞模板。
- 收藏詞彙與提案至瀏覽器 `localStorage`，並匯出 UTF-8 `.txt`。
- 手機與桌機響應式介面，載入 Google Fonts 作為字體增強；離線時會回退至系統字體。

## 專案結構

```text
.
├── index.html
├── css/
│   └── style.css
├── js/
│   ├── data.js
│   └── app.js
└── README.md
```

## 本機預覽

可直接以瀏覽器開啟 `index.html`。也可在專案目錄執行簡易靜態伺服器，例如 `python -m http.server 8000`，再瀏覽 `http://localhost:8000`。

## 部署至 Render Static Site

1. 將此資料夾推送到 GitHub repository。
2. 登入 Render，選擇 **New + → Static Site** 並連結該 repository。
3. 設定 **Branch** 為要部署的分支（通常是 `main`）。
4. **Root Directory** 留空（或填 repository 根目錄）。
5. **Build Command** 留空；本專案不需要建置。
6. **Publish Directory** 填 `.`，建立 Static Site。
7. 後續推送到指定分支，即可由 Render 自動部署。

## 資料說明

客語讀音有腔調與地區差異。本專案內建資料是學習及歌曲創作的參考素材；跨語言諧音是聽感提示，並非標準轉寫。正式教材、出版或語言研究用途，請再與客語辭典及母語使用者核對。收藏內容儲存在當前瀏覽器，不會同步到其他裝置。
