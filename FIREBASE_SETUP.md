# FinVocab：匿名共用雲端紀錄設定

FinVocab 使用 Firebase Realtime Database REST API 同步學習資料，不需要 Google 登入或任何帳號。每個瀏覽器會有自己的裝置識別碼，所有裝置的資料會合併到同一個共用學習空間。

## 1. 建立 Firebase 專案與資料庫

1. 開啟 [Firebase Console](https://console.firebase.google.com/)。
2. 建立一個 Firebase 專案。
3. 左側選擇 **Build → Realtime Database**。
4. 按 **Create Database**，選擇資料庫位置並完成建立。
5. 建立後，在 Realtime Database 頁面複製資料庫網址。網址通常類似：
   - `https://your-project-default-rtdb.firebaseio.com`
   - 或 `https://your-project.region.firebasedatabase.app`

只需要資料庫根網址，不要加上 `/finvocab/devices.json`。

## 2. 設定匿名共用讀寫規則

在 Realtime Database 的 **Rules** 分頁，將規則設定為：

```json
{
  "rules": {
    "finvocab": {
      ".read": true,
      ".write": true
    }
  }
}
```

按 **Publish** 儲存規則。

> **安全警告：** 這是刻意採用的「不登入、單一共用紀錄」設定。任何取得資料庫網址的人都可以讀取、修改或刪除 `/finvocab` 底下的資料。資料庫網址不是密碼，也沒有使用者身分驗證。請勿存放個人識別資訊、聯絡方式或其他敏感資料。若要限制他人存取，必須改用登入驗證或其他具備存取控制的後端。

## 3. 在 FinVocab 啟用同步

1. 開啟已部署的 FinVocab 網站。
2. 點右上角 **備份與部署**。
3. 在「跨裝置共用學習紀錄」欄位貼上剛才複製的 Realtime Database 根網址。
4. 按 **儲存並開始同步**。
5. 等待狀態顯示「已同步」。

首次同步會把目前瀏覽器的單字、複習進度及測驗統計合併到雲端，不會直接清空原本的本機資料。請先在你最常使用、資料最完整的裝置完成第一次同步，再到其他裝置輸入相同資料庫網址。

## 4. 同步內容與運作方式

- 單字庫：合併各裝置的單字資料。
- 複習進度：依單字的複習次數合併；次數相同時，以較新的下次複習時間為準。
- 測驗統計：依裝置分開記錄，再加總顯示，避免同一份統計在不同裝置重複累加。
- 同步時機：開啟網站、修改資料後約 1 秒、切回網站，以及頁面保持開啟時每 45 秒。
- 本機備援：資料仍會保存在瀏覽器；建議定期使用「匯出完整 JSON 備份」。

若看到「同步失敗」，先確認資料庫網址正確、Realtime Database 已建立，以及 Rules 已發布。若 Firebase 顯示權限錯誤，通常是規則尚未套用或資料庫網址貼錯。

## 5. 跨裝置測試

1. 在第一台裝置完成設定，新增或複習一個單字。
2. 在第二台裝置開啟同一個 FinVocab 網站，輸入相同資料庫網址。
3. 按「儲存並開始同步」或「立即同步」。
4. 確認第二台裝置出現相同單字與複習狀態。

雲端資料位於 `/finvocab/devices/`。請勿手動刪除這個路徑，否則可能清除所有裝置的共用紀錄。
