# Requirements: Lab 2 — Add Memory

## 目標
Persistent memory across sessions with SEMANTIC and SUMMARIZATION strategies.

## 需求
- [ ] 設定 SEMANTIC 記憶策略（namespace 範例：`/users/{actorId}/facts`）
- [ ] 設定 SUMMARIZATION 記憶策略（namespace 範例：`/summaries/{actorId}/{sessionId}`）
- [ ] 設定 `eventExpiryDuration`（記憶保留天數，需要明確決定並記錄理由）
- [ ] Session ID 長度符合 AgentCore 要求（**33–256 字元**，`str(uuid.uuid4())` 可用，`uuid4().hex` 不可用）
- [ ] 記憶功能可透過環境變數開關（預設關閉，方便demo對比有無記憶的差異）

## Governed egress
- 記憶讀寫是否經過同一條稽核路徑？

## Cost per invocation
- 記憶讀寫是否會增加額外的 API 呼叫成本？如何追蹤？

## 已知陷阱
- Session ID 太短會被拒絕，務必在單元測試涵蓋這個邊界情況
