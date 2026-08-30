# Requirements: Lab 7 — Govern Agent Actions with Policies

## 目標
Fine-grained Cedar policies to control tool access at the Gateway.

## 需求
- [ ] 用 Cedar policy 定義工具存取權限（而非只在應用層做 if/else 判斷）
- [ ] 定義至少一條「拒絕」規則並驗證生效

## 核心原則：Fail closed, loudly, at the boundary
借用過去參考專案的做法——寧可明確拒絕，也不要默默允許不該允許的操作：

```python
def create_agent():
    raise RuntimeError("Model access is disabled: unmanaged Bedrock clients are forbidden")
    # 保留原始程式碼於下方（不可達但保留），標記原因與復原條件
```

- [ ] 規則：整個系統**只允許一條受管控的 LLM 呼叫路徑**。第二條未經稽核的 Bedrock client 即視為違規，即使它能正常運作
- [ ] `get_provider()` 或類似的設定讀取函式，任何讀取失敗（檔案不存在、JSON壞了、key不存在）都要**預設回退到安全/便宜的選項**，不能預設回退到昂貴/危險的選項

## Governed egress
- 本 Lab 本身就是 governed egress 的核心實作

## Cost per invocation
- Policy 檢查本身是否有效能/成本開銷？
