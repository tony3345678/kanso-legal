# Kanso 簡帳：政策與條款頁

純靜態頁面，可直接用 GitHub Pages 發布，不需要建置。

| 頁面 | 路徑 |
| :--- | :--- |
| 首頁（連到兩份文件） | `index.html` |
| 隱私權政策 | `privacy/index.html` |
| 服務條款 | `terms/index.html` |

所有連結都是相對路徑，所以放在 `https://<帳號>.github.io/<repo>/` 這種子路徑，或綁定自訂網域都能用。`.nojekyll` 讓 GitHub Pages 直接提供原始檔。

## 發布步驟

1. 在 GitHub 建立公開 repo（例如 `kanso-legal`），把本資料夾的內容放在 repo 根目錄並推送到 `main`。
2. repo 的 Settings → Pages → Build and deployment：Source 選「Deploy from a branch」，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
3. 約一分鐘後即可開啟：
   - 隱私權政策：`https://<帳號>.github.io/kanso-legal/privacy/`
   - 服務條款：`https://<帳號>.github.io/kanso-legal/terms/`
4. 把這兩個網址填入 App 的 `app/env/<flavor>.json`（`PRIVACY_POLICY_URL`、`TERMS_URL`），以及 App Store Connect 與 Google Play Console 的隱私權政策欄位。

## 修改內容時

- 同時更新頁面上方的「最後更新」日期。
- 重大變更（新增蒐集的資料類別或使用目的）需在 App 內通知使用者。
- App Store 的「App 隱私權」標籤與 Google Play 的「資料安全性」表單要與隱私權政策一致。
