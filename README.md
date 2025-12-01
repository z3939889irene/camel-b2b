# camel-b2b 智能識別入口頁

這個專案用來為「小駱駝批發 / B2B 團購合作」建立一個統一的入口頁，  
依不同渠道（官網、FB、IG、YT、TikTok、廣告等）自動帶入不同的「關鍵字」，  
方便在 LINE 官方帳號內辨識客戶來源。

---

## 1. 專案資訊

- GitHub 帳號：`z3939889irene`
- Repository 名稱：`camel-b2b`
- GitHub Pages 網址（主入口）：  
  `https://z3939889irene.github.io/camel-b2b/`
- LINE 官方帳號 ID：`@camel-b2b`
- 桌機版標題：`加入官方Line@可諮詢專人・新好友還能領取好禮!`
- 手機版按鈕 CTA：`點擊加入官方Line@可諮詢專人・新好友還能領取好禮!`

---

## 2. 建立 GitHub Repository 並上傳檔案

1. 登入 GitHub，前往：[https://github.com/new](https://github.com/new)
2. **Repository name** 輸入：`camel-b2b`
3. 選擇 **Public**
4. 建立完成後，進入該 repo 頁面。
5. 點選 **「Add file → Upload files」**
6. 上傳本專案的兩個檔案：
   - `index.html`
   - `README.md`
7. 下方輸入簡短訊息（例如：`init landing page`），按下 **Commit changes**。

---

## 3. 啟用 GitHub Pages

1. 進入 repo 後，點上方的 **Settings**。
2. 左側選單找到 **Pages**。
3. 在 **Build and deployment** 區塊中設定：
   - **Source**：`Deploy from a branch`
   - **Branch**：`main`
   - **Folder**：`/ (root)`
4. 按 **Save**。
5. 稍等約 10～60 秒，GitHub 會顯示：
   - `Your site is live at: https://z3939889irene.github.io/camel-b2b/`
6. 此時入口頁就已經上線。

---

## 4. 各渠道入口網址（帶關鍵字）

每個渠道的網址結構為：

`https://z3939889irene.github.io/camel-b2b/?k=關鍵字`

以下是本次設定的清單：

| 渠道 | 關鍵字 | 完整網址 |
|------|--------|----------|
| 官網 | 加入小駱駝批發拓展商機 | https://z3939889irene.github.io/camel-b2b/?k=加入小駱駝批發拓展商機 |
| FB | 加入小駱駝批發賺外快 | https://z3939889irene.github.io/camel-b2b/?k=加入小駱駝批發賺外快 |
| IG | 成為小駱駝批發團購主 | https://z3939889irene.github.io/camel-b2b/?k=成為小駱駝批發團購主 |
| YT | 成為小駱駝批發團購王 | https://z3939889irene.github.io/camel-b2b/?k=成為小駱駝批發團購王 |
| TikTok | 與小駱駝批發團購合作 | https://z3939889irene.github.io/camel-b2b/?k=與小駱駝批發團購合作 |
| 官網（下廣告時用） | 超多好物我要一起來團 | https://z3939889irene.github.io/camel-b2b/?k=超多好物我要一起來團 |

將對應的網址放到各渠道（官網按鈕、FB 貼文、IG 個人檔案連結、YT 影片說明、TikTok 個人頁、廣告落地頁等），  
使用者透過該入口加入 LINE 時，就會自動帶入對應的關鍵字。

---

## 5. 使用者看到的畫面與行為

### 📱 手機版（Mobile）

- 網頁會自動偵測為手機裝置。
- 顯示：
  - 標題：`加入官方Line@可諮詢專人・新好友還能領取好禮!`
  - 一行小字：`本次關鍵字：xxx`
  - 一顆綠色 CTA 按鈕：`點擊加入官方Line@可諮詢專人・新好友還能領取好禮!`
- 按下按鈕後：
  - 會開啟 LINE，並對 `@camel-b2b` 發送一則訊息，內容為本次關鍵字（例如「加入小駱駝批發拓展商機」）。

### 💻 桌機版（Desktop）

- 網頁會自動偵測為桌機或筆電。
- 顯示：
  - 標題：`加入官方Line@可諮詢專人・新好友還能領取好禮!`
  - 一行小字：`本次關鍵字：xxx`
  - 一段提示文字：「請使用手機 LINE 掃描下方 QR 加入官方Line@並自動帶入本次關鍵字」
  - 一張 QR 圖（已內含 LINE 官方帳號 + 本次關鍵字）
- 使用者用手機 LINE 掃描 QR 後，就會開啟與 `@camel-b2b` 的聊天視窗，並自動帶入該關鍵字。

---

## 6. 想新增或調整關鍵字怎麼辦？

1. 要新增新渠道，只需複製一份網址並改掉 `k=` 後面的字串，例如：

   - `https://z3939889irene.github.io/camel-b2b/?k=新的廣告活動名稱`

2. 若要改變現有渠道的關鍵字，可以：
   - 直接在你放在 FB/IG/廣告上的網址中，修改 `k=` 後面的字句。
   - 若希望 README 也同步更新，重新編輯 README 並再 Commit 即可。

---

## 7. 修改標題或按鈕文案

若將來想改標題或按鈕文字：

1. 打開 GitHub 中的 `index.html`
2. 點擊右上角 ✏️（Edit this file）
3. 搜尋以下文字並修改：

   - 標題：`加入官方Line@可諮詢專人・新好友還能領取好禮!`
   - 按鈕文字：`點擊加入官方Line@可諮詢專人・新好友還能領取好禮!`

4. 修改完畢後，按 **Commit changes**。
5. GitHub Pages 會自動更新，約數秒後重新整理頁面即可看到新內容。
