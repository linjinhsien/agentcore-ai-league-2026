# Requirements: Lab 6 — Build Customer Interface

## 目標
Flask chat frontend connected to your deployed agent.

## 需求
- [ ] 前端只走 same-origin `/api/*`，**絕不從瀏覽器直接 poll runtime port**（會有CORS問題且不安全）
- [ ] 狀態指示器要有無障礙屬性：`role="status"`、`aria-live="polite"`、`aria-label`、`title`
- [ ] 提供窄螢幕/行動裝置的簡短標籤變體（`shortLabel`）
- [ ] 每個 API 回應都要在邊界做型別驗證（不要信任回應格式）
- [ ] 用 `AbortSignal` 處理元件卸載後的延遲回應，避免過期回應覆寫新狀態

## Governed egress
- 前端呼叫是否都走統一的 API 層？

## Cost per invocation
- 前端輪詢頻率是否會造成不必要的額外呼叫成本？

## i18n
- 若面向多語言使用者，狀態文字需要多語系支援（過去參考專案有 zh-TW/en 雙語）
