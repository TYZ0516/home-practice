# 扶助班回家練習（home-practice）

學生頁面：`index.html`（用 5 碼班級座號＋姓名登入）。老師後台：`admin.html`。
以原民班的學習系統 learn-path 為底（2026/12/03 複製），拿掉了診斷測驗匯入與升級前測，路線改成老師勾選。

## 檔案
| 檔案 | 用途 |
|---|---|
| index.html | 學生頁面：本週任務、本週練習天數、我的路線、關卡（觀念、例題、三層練習、出場券） |
| admin.html | 老師後台：學生進度、勾選路線與本週任務、學生名單、列印每週練習單與答案 |
| modules.js | 關卡內容（由 learn-path 複製，36 個關卡） |
| store.js | 資料層：示範模式（瀏覽器）或 Firebase，資料放在 `practice/` |
| config.js | Firebase 設定（扶助班的 math-after-class 專案） |
| mock.js | 示範模式的模擬學生 |
| qrcode.js | 產生練習單上的 QR code（MIT 授權） |
| style.css、sw.js、manifest.webmanifest、*.png | 樣式、加到手機桌面 |

## 第一次設定
1. **Firebase 規則**：照 `practice-rules.txt`，把 practice 那一段加進 math-after-class 的規則（原本前測用的 tests 那一段不要動），按「發布」。
2. **GitHub**：新增 public repository `home-practice`，上傳上表的所有檔案（`practice-rules.txt` 不用上傳），Settings → Pages → Branch 選 `main`、`/ (root)` → Save。
3. 授權網域 `tyz0516.github.io` 之前已經加過，不用再加。
4. 學生網址：https://tyz0516.github.io/home-practice/
   老師後台：https://tyz0516.github.io/home-practice/admin.html

## 每週流程
1. 後台「學生名單」：一行一位「班級座號 姓名」，按「加入 / 更新」（只要第一次做）。
2. 「安排路線與本週任務」：點格子切換 空白 → ● 路線 → ★ 本週任務；填「練習單交回日期」→「儲存」。
3. 「列印全部練習單」：每位有本週任務的學生一張 A4（題目數字依班級座號和交回日期產生，每個人不同）。「列印練習單答案」印一張對答案用。
4. 週三上課收回上週的練習單，發新的一張。新的一週先按「新的一週：清除所有 ★」，再標新的 ★。

## 資料路徑
- `practice/students/{班級座號}`：姓名、路線 route、本週任務 week、交回日期 due
- `practice/progress/{班級座號}/{關卡}`：三層練習與出場券；`_days` 是每天的練習秒數（打卡用）
- `practice/logs/{班級座號}/{自動編號}`：登入、作答、通過練習、出場券

## 測試
網址加 `?demo`（例如 `admin.html?demo`、`index.html?demo`）會用示範模式，資料只存在這台裝置的瀏覽器，不會寫入 Firebase。

## 新增關卡
在 `modules.js` 的 `CATALOG` 加一行（id、名稱、年級：9 是高一），再在 `MOD` 裡加內容（goal、wrong、concept、widget、example、tiers）。上傳後，後台的勾選表就會出現。
