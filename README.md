# 鍛刀挑戰：架站與排行榜設定教學

整個流程全部免費，大約 15–30 分鐘。你需要一個 Google 帳號（給 Firebase 用）和一個 GitHub 帳號。

資料夾裡有：

| 檔案 | 用途 |
|---|---|
| `index.html` | 遊戲本體 |
| `three.min.js`、`OrbitControls.js` | 3D 引擎 |
| `firebase-config.js` | 你的 Firebase 設定（步驟 5 要改） |
| `firestore.rules` | 排行榜的安全規則（步驟 4 要貼） |

---

## 一、建立 Firebase 排行榜資料庫

1. **建立專案**：到 https://console.firebase.google.com ，按「新增專案」，取個名字（例如 `forge-game`）。Google Analytics 可以關掉。
2. **開啟匿名登入**：左側選「Build → Authentication」→「開始使用」→「登入方式」分頁 → 點「匿名」→ 打開「啟用」→ 儲存。
   - 玩家不用註冊。遊戲會自動給每個玩家一個匿名身分，用來確認每個人只能改自己的成績。
3. **建立資料庫**：左側選「Build → Firestore Database」→「建立資料庫」→ 選「以正式版模式啟動」→ 位置選 `asia-east1（台灣）`→ 啟用。
4. **貼上安全規則**：在 Firestore 頁面上方點「規則」分頁，把裡面的內容全部刪掉，貼上 `firestore.rules` 的全部內容，然後按「發布」。
5. **取得網頁設定**：
   1. 點左上角齒輪 →「專案設定」→ 往下找到「你的應用程式」→ 點網頁圖示 `</>`，取個暱稱後按「註冊應用程式」。
   2. 畫面會出現一段 `const firebaseConfig = { ... }`，把大括號那段複製起來。
   3. 用記事本打開 `firebase-config.js`，把最後一行改成：
      ```js
      window.FIREBASE_CONFIG = { apiKey: "...", authDomain: "...", projectId: "...", storageBucket: "...", messagingSenderId: "...", appId: "..." };
      ```
   - 這組 apiKey 本來就是公開給網頁用的，不是密碼。真正保護資料的是步驟 4 的安全規則。

6. **（選填）贊助連結**：同一個 `firebase-config.js` 的最後一行 `window.DONATE_URL = null;`，改成你的 Ko-fi、Buy Me a Coffee 或 Portaly 網址（要用 `https://` 開頭，前後加雙引號）。改好之後，開始畫面和結果卡會出現「請作者喝杯咖啡」。

## 二、用 GitHub Pages 上線

7. **建立 repository**：登入 https://github.com ，右上角「+」→「New repository」，名字例如 `forge-game`，選 **Public**，按「Create repository」。
8. **上傳檔案**：在新 repository 的頁面點「uploading an existing file」，把資料夾裡的所有檔案拖進去（`index.html`、兩個 `.js` 引擎檔、改好的 `firebase-config.js`），按「Commit changes」。`README.md` 和 `firestore.rules` 要不要一起傳都可以。
9. **開啟 Pages**：repository 上方「Settings」→ 左側「Pages」→ Source 選「Deploy from a branch」，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。等 1–2 分鐘，頁面上方會出現網址，格式像 `https://你的帳號.github.io/forge-game/`。
10. **把網域加進 Firebase 白名單**：回到 Firebase →「Authentication」→「設定」分頁 →「授權網域」→「新增網域」→ 填 `你的帳號.github.io`（不要加 `https://`，也不要加後面的路徑）。

## 三、測試

11. 打開你的網址，在開始畫面按「看排行榜」。顯示「還沒有人上榜」就代表連線成功。
12. 玩一把（可以用「自由練習」），在結果卡輸入名字，按「上傳成績」，排行榜就會出現你的名字。
13. 把網址貼到 Threads，大家就能一起玩了。

---

## 常見問題

- **排行榜顯示「尚未設定」**：`firebase-config.js` 沒改到，或者上傳到 GitHub 的是舊檔。
- **顯示「排行榜連線失敗：auth/…」**：步驟 2 的匿名登入沒開，或步驟 10 的網域沒加。
- **上傳時顯示 `permission-denied`**：步驟 4 的規則沒有發布成功，回去重新貼一次再按發布。
- **改了檔案之後網站沒變**：GitHub Pages 更新要等 1–2 分鐘，然後強制重新整理（Ctrl+Shift+R）。
- **想清空或刪掉某筆成績**：Firebase →「Firestore Database」→「資料」→ `scores` 集合，可以直接刪除文件。

## 規則與限制

- 每個玩家在每個題目只留最佳成績，而且只能用更高分覆蓋，不能改別人的成績。
- 總榜每個人只算最好的一把。點一列可以看那把刀用了哪些工法。
- 試刀失敗的刀不能上傳。
- 分數是在玩家的瀏覽器裡算出來的。懂程式的人可以偽造分數，安全規則只能把分數限制在 0–100 分。朋友之間玩沒問題；如果發現亂來的成績，到 Firestore 手動刪除就好。
- 換瀏覽器或清除網站資料後，系統會把你當成新玩家，舊成績還在，但不能再覆蓋。
- Firebase 免費額度是每天讀取 5 萬次、寫入 2 萬次，幾百人一起玩綽綽有餘。

## 語言（中文／English）
- 遊戲會依玩家瀏覽器語言自動切換：中文系統顯示中文，其他一律英文。
- 右上角按鈕可以手動切換，選擇會記住。
- 網址加 `?lang=en` 或 `?lang=zh` 可以強制指定語言（分享給外國朋友時好用）。
- 排行榜中英文玩家共用同一份，題目名稱會自動翻成看的人的語言。
