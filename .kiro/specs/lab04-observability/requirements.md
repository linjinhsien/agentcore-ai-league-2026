# Requirements: Lab 4 — Production Observability

## 目標
Session management, traces, and logs via CLI and CloudWatch.

## 需求
- [ ] 啟用 Transaction Search（CloudWatch，本 Lab 前置條件）
- [ ] Runtime 狀態顯示至少 5 種狀態：`configured | misconfigured | inactive | checking | unavailable`
- [ ] **絕不謊稱連線成功**：API 呼叫失敗時 UI 要明確顯示 `unavailable`，不能靜默或誤報成功
- [ ] Status 回應不能洩漏敏感資訊（例如 ARN 字串不能出現在回應 body 裡）
- [ ] 錯誤訊息只回傳 exception 類型名稱，不回傳完整錯誤內容（避免資訊洩漏）

## Governed egress
- Observability 資料本身是否也走同一條稽核路徑？

## Cost per invocation
- CloudWatch 記錄是否有額外成本？

## 已知陷阱（來自過去參考專案的真實 bug）
```python
# 錯誤：缺失的 statusCode 預設當成成功
status = "succeeded" if int(response.get("statusCode", 200)) < 400 else "failed"

# 正確：明確要求 statusCode 存在、是 int、且為 2xx
if "statusCode" not in response:
    raise ValueError("missing statusCode")
code = int(response["statusCode"])
status = "succeeded" if 200 <= code < 300 else "failed"
```

## 測試要求
- 至少一個測試案例明確命名為類似「does not claim a connection when the API fails」，驗證 API 失敗時 UI 不會誤報成功
