# Requirements: Lab 9 — Optimizing Agent Quality

## 目標
Trace-driven prompt/tool recommendations and Gateway A/B testing to validate and ship improvements.

## 需求
- [ ] 至少完成一輪 trace-driven 的 prompt/tool 優化建議並套用
- [ ] 若使用 A/B testing，記錄評估指標與判斷標準

## Checkpoint 要精確到單一工作單位（來自過去參考專案最貴的 cost bug）
❌ 錯誤：整批 checkpoint——一個失敗，整批（含已成功的部分）重跑，重複花錢
✅ 正確：每個工作單位（例如每個使用者請求、每個資料項目）獨立 checkpoint，只重跑真正失敗的部分

```python
# 錯誤示範：批次全部成功才前進 state
if all(coin_succeeded for coin in batch):
    advance_state()

# 正確示範：逐項 checkpoint
for coin in batch:
    result = process(coin)
    if result.status == "succeeded":
        checkpoint(coin)  # 個別前進，不等整批
```

## 花錢前先驗證，不要在花錢迴圈裡驗證
- [ ] `agentcore_status()` 或類似的健康檢查，要在進入付費呼叫迴圈**之前**執行，而不是迴圈內部才發現設定錯誤

## 保留實際執行的模型 ID
- [ ] 若有 fallback/override 邏輯改變了實際呼叫的模型，成本紀錄（cost ledger）必須記錄「實際執行的模型」，不能只記錄「原本設定的模型」

## Governed egress
- 優化建議本身是否也走統一的 LLM 呼叫路徑？

## Cost per invocation
- 這是本 Lab 的核心主題——務必量化每一項優化帶來的成本節省
