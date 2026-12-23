# Web Design Studio｜網頁設計與視覺編排實驗室

這是一個可部署於 GitHub Pages 的純前端教學網站原型。沒有後端、登入系統或資料庫需求。

## 本機預覽
直接以瀏覽器開啟 `index.html`。若要測試更完整的本機伺服器行為，可在此資料夾執行：

```bash
python3 -m http.server 8000
```

再開啟 `http://localhost:8000`。

## 部署至 GitHub Pages
1. 建立 GitHub repository，例如 `web-design-studio`。
2. 將本資料夾內的所有檔案上傳至 repository 根目錄。
3. 在 repository 的 Settings → Pages，選擇 Deploy from a branch。
4. Branch 選 `main`、資料夾選 `/ (root)`，儲存。
5. 等待 GitHub Pages 完成部署，取得公開網址。

## 嵌入 Google Sites
1. 開啟 Google Sites 編輯器。
2. 插入 → 嵌入 → 網址，貼上 GitHub Pages 網址。
3. 調整嵌入區塊高度與寬度。
4. 發布 Google Sites。

## 目前功能
- 響應式課程首頁與 16 週課程地圖。
- HTML / CSS 雙分頁編輯器、iframe 即時預覽、Desktop / Mobile 預覽切換。
- 還原教師示範範例、下載單檔 HTML。
- CSS Grid 欄數、間距與版型比例互動實驗，可複製 CSS。

## 待後續補齊
- 教師正式講義、課堂示範與下載素材。
- 每週專屬範例載入與任務說明。
- ZIP 多檔案匯出、作品儲存功能（如有需要）。
- 依 Google Sites 實際版面測試嵌入尺寸。

注意：學生程式碼目前只在自己的瀏覽器中處理，不會上傳或集中保存。編輯器預覽使用 sandbox iframe；請勿在課程範例中放入不可信任的第三方程式碼。
