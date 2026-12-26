# 旅帳 TripTab

旅帳是一個多人分帳網站。用 LINE 登入、建立旅遊或活動群組，再把邀請連結分享給同行的人。大家可以各自記錄支出，最後一起確認誰該轉多少錢給誰。

## 一筆旅費怎麼分？

14 人一起旅行，只有 5 人參加晚餐。小林先付 1,000 元，他也是用餐者之一。

新增這筆支出時，把付款人設為小林，只勾選用餐的 5 人。平均分攤後每人負擔 200 元，另外 9 人不受影響。如果群組裡只有這筆支出，小林應收回 800 元。

有其他共同支出時，可以到結算頁查看合併後的轉帳建議。

## 功能

- LINE Login（不需要 LINE Bot 或官方帳號）
- 建立多個分帳群組
- 每個群組產生專屬邀請連結
- 成員點擊連結、登入後自動加入
- 指定付款人、分類與任意參與分攤者
- 平均分攤或自訂每人金額，付款人可不在分攤名單內
- 單人墊付或多人共同湊款
- 指定金額後，剩餘金額由其他成員自動均分
- 依住宿天數、家庭人數等份數／權重比例分攤
- 退款／退押金以負數支出沖回原有負擔
- PostgreSQL 永久保存資料
- 即時計算每位成員的應收／應付
- 以淨額與零和子集合最佳化計算真正最少轉帳次數（18 位未結清成員內使用精確演算法）
- 結算方案會固定保存；完成轉帳只劃掉該筆，只有支出新增、修改或刪除後才重新計算
- 建議付款人可按「我已轉帳」，付款紀錄會更新雙方淨額直到完全結清
- 個人常用收款帳戶以 AES-256-GCM 加密保存，僅能由收款人主動提供給當下需要付款的人
- 手機與桌面響應式介面

## 環境變數

將 [`.env.example`](.env.example) 複製為 `.env`，填入 PostgreSQL 與 LINE Login 設定。`.env` 已列入 Git 忽略清單。

正式環境必須設定 `SESSION_SECRET`。建議另外設定穩定的 `BANK_ACCOUNT_ENCRYPTION_KEY`（32-byte base64）保護收款帳戶。金鑰不可直接更換，輪替前必須先完成舊資料解密與重新加密，否則既有帳戶將無法讀取。

LINE Developers Callback URL：

```text
https://你的網域/api/auth/line/callback
```

## 本機啟動

```bash
corepack enable
pnpm install
pnpm build
pnpm start
```

非 production 環境提供 `POST /api/dev-login`，供本機自動化測試使用；正式環境不會載入此端點。

```bash
pnpm test              # 分攤與最少轉帳演算法測試
pnpm test:integration  # 需要本機 server 與測試資料庫的 14 人資料流程測試
```

## Zeabur

Repository 內含多階段 `Dockerfile`，Zeabur 從 GitHub 匯入後會建置 Vite 前端，再由 Node.js 同源提供靜態網站、LINE OAuth callback 與 API，監聽平台提供的 `PORT`（預設 8080），服務啟動時會以安全的 `CREATE TABLE IF NOT EXISTS` 自動建立資料表。
