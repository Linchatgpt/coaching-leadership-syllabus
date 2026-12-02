# 教練式領導力：成功主管心領導（企業內訓課綱介紹網站）

## 專案結構
- `index.html`：完整單頁式應用程式（包含課程全景主頁、5 個獨立單元子頁面、Hash 網址分享路由、Netlify Forms 企業諮詢表單與 YouTube 短影音嵌入接口）。

## 日後更新 YouTube 短影音方式
1. 開啟 `index.html`，搜尋 `const syllabusData = [`。
2. 找到對應的單元（`module-1` 至 `module-5`），將 YouTube 網址中的 11 碼影片 ID 填入 `youtubeId: ''` 欄位（例如：`youtubeId: 'AbCdEfGh123'`）。
3. 儲存並推送至 GitHub，Netlify 將自動完成更新。
