# Jordan Trip Planner

## 目前版本
- Google 登入（僅允許指定的兩個 Email）
- Firestore 即時共同資料：行程、住宿、交通票券、地點、支出、待辦
- 手機優先介面與基本 PWA 快取
- 不使用 Google Maps API；地圖以使用者提供的 Google Maps 連結開啟
- 不包含 Firebase Storage 上傳（先避免啟用可能要求 Blaze 的儲存服務）

## Firebase 設定
此版本已填入 Jordan 專案的 Web App 設定。Firebase Web API key 是前端識別設定，不是管理員私鑰。絕不可把 Service Account 私鑰放進前端。

## 發布前必做
1. Firebase Console → Authentication → Settings → Authorized domains，加入正式網站網域（例如 `YOURNAME.github.io`）。
2. Firestore Rules 必須限制已驗證且 email_verified 的兩個帳號，並確保資料路徑與前端一致。
3. 不要切換到 Blaze，不要啟用需要付費方案的服務。
4. GitHub Pages 部署時，使用 HTTPS。
5. 目前資料由 Firestore 線上同步；Service Worker 只快取網站外殼。首次登入、同步及離線讀取雲端資料仍需網路。請另行把重要 PDF/QR 票券下載到手機。

## 建議 Firestore Rules
請在 Firebase Console → Firestore Database → Rules 使用下列規則（部署前核對專案與授權 Email）：

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function allowedUser() {
      return request.auth != null
        && request.auth.token.email_verified == true
        && request.auth.token.email in [
          'a0815806@gmail.com',
          'lilisasahouse@gmail.com'
        ];
    }
    match /tripData/{category}/items/{itemId} {
      allow read, write: if allowedUser()
        && category in ['itinerary','stays','transport','places','expenses','checklist'];
    }
  }
}

## 重要
這是可連接 Firebase 的第一版起始專案，不是已上線網站。部署前需要完成授權網域與 Rules 檢查，並用兩個帳號分別測試。請勿將私人門鎖密碼放在公開文件或截圖中。
