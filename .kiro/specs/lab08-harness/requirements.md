# Requirements: Lab 8 — Zero-Code Agents with Harness

## 目標
Declarative harness agents, shell access, inline functions for human-in-the-loop.

## 需求
- [ ] 定義至少一個 declarative harness agent
- [ ] 若涉及 shell access，需要明確的沙箱邊界

## Bound 每一個 remote response（來自過去參考專案的真實安全修正）
- [ ] 設定回應大小上限（例如 1MB）
- [ ] 設定事件數量上限（例如 4096 筆）
- [ ] 明確檢查每個 chunk 的型別（`isinstance(chunk, bytes)`）
- [ ] 用 `read(limit+1)` 之類的技巧偵測超量溢位，而非信任對方回報的大小

## Bound client 設定
```python
client = boto3.client(
    "bedrock-agentcore",
    config=Config(
        retries={"max_attempts": 2, "mode": "standard"},
        connect_timeout=10,
        read_timeout=120,
    ),
)
```

## 契約測試（強烈建議）
寫一個 round-trip contract test：mock client → 呼叫 adapter → 從 `call_args.kwargs` 取出實際序列化後的 payload → 餵回 runtime 的驗證函式。
這個測試能在不真正部署的情況下抓出 adapter/runtime 之間的 schema drift，是投資回報率最高的測試。

## Governed egress
- Harness 執行的程式碼是否也走統一稽核路徑？

## Cost per invocation
- Harness 執行是否有額外的運算/儲存成本？
