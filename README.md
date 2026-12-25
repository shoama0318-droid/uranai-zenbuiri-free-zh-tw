# 占卜全集 ― 瓏瓏的占卜屋（免費版）GitHub Pages 發布用

把這個資料夾的內容原樣放到 GitHub 儲存庫根目錄，
就能用 GitHub Pages 發布免費版。已支援 PWA，可加入智慧型手機主畫面，
開啟過一次後離線也能使用。

## 組成
- `index.html` … 免費版本體（今日運勢＋生命靈數・塔羅・御神籤＋3種占術一次看完）
- `manifest.webmanifest` … PWA 資訊清單（名稱・圖示・顯示方式）
- `sw.js` … service worker（離線快取）
- `icon-192.png` / `icon-512.png` / `icon-maskable-512.png` … 主畫面圖示
- `apple-touch-icon.png` / `favicon-32.png` … iOS 圖示／網站圖示

## 發布步驟（Shohei 的 go 之後實施）
1. 在 GitHub 建立發布用儲存庫（例: `uranai-zenbuiri-zh-tw-free`、Public）
2. 把這個資料夾的內容 push 到儲存庫根目錄
3. 儲存庫 Settings → Pages 中，Source 選「Deploy from a branch」，
   Branch 選 `main` / `(root)` 儲存
4. 幾分鐘後在 `https://<帳號名>.github.io/uranai-zenbuiri-zh-tw-free/` 發布
5. 用手機開啟，確認加入主畫面與離線顯示

## 更新步驟
- 更新本體後替換 `index.html`，並提升 `sw.js` 快取名稱的版本
- 改變免費版範圍時，從原建置（hidden_files/zh-tw/build.py）重新產生

## 注意
- 儲存資料（個人資料等）僅儲存在使用者的瀏覽器內，不傳送到外部
- 占卜結果當作娛樂享受的說明已顯示在本體中
