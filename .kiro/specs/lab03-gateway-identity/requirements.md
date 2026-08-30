# Requirements: Lab 3 — Scale with Gateway & Identity

## 目標
Centralize tools via Lambda + AgentCore Gateway. （差異化機會：過去參考專案完全沒做這塊）

## 需求
- [ ] 至少 1 個工具透過 Lambda + AgentCore Gateway 集中管理（而非手動硬編呼叫）
- [ ] 用 AgentCore Identity 管理憑證/OAuth，而非自訂 API key / SSM token
- [ ] Gateway 的呼叫合約要有清楚文件（避免像過去參考專案那樣只能靠 prose 描述 `?verify=<TOKEN>&action=...`）

## Governed egress
- Gateway 是否是所有工具呼叫的單一入口？

## Cost per invocation
- Gateway 呼叫是否有額外成本？如何監控？

## 差異化亮點
這是本次比賽相對於過去參考專案的主要加分點——務必把 Gateway/Identity 做得比手刻方案更完整、更有文件化。
