# Requirements: Lab 1 — Create Agent Prototype

## 目標
Scaffold a project, add custom tools, test locally.

## 需求
- [ ] 用 `agentcore` CLI scaffold 一個新專案
- [ ] 選定框架（Strands Agents / LangGraph / CrewAI / 其他）
- [ ] 加入至少 1 個自訂 tool
- [ ] 本機測試通過（`agentcore invoke` 或本機執行）

## Governed egress（受管控的 LLM 出口）
- 記錄：本專案使用哪個 Bedrock 模型、透過哪個統一的呼叫入口
- 規則：**只允許一條 LLM 呼叫路徑**，禁止在其他模組建立未經稽核的 Bedrock client

## Cost per invocation（每次呼叫成本）
- 記錄：預估單次 invoke 的 token 用量與成本
- 記錄：是否有 daily cap / budget guard 機制
