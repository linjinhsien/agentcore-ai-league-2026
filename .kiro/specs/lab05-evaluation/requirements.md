# Requirements: Lab 5 — Evaluate Agent Performance

## 目標
Continuous quality monitoring with built-in evaluators.

## 需求
- [ ] 設定 `onlineEvalConfigs`，至少包含 `Builtin.GoalSuccessRate` 與 `Builtin.Correctness`
- [ ] `samplingRate` 明確設定並記錄理由
- [ ] `enableOnCreate: true`（部署時就啟用評估，不要事後補）

## 評估資料誠實性原則
借用過去參考專案的 `review_status: draft | human_verified` 概念：
> 一份 draft 參考資料是評估工作的半成品。除非明確標記為 `human_verified`，絕不能被描述成人工標註的黃金標準資料。

- [ ] 若使用任何非人工標註的評估資料，明確標記狀態，不可誤導評審

## Governed egress
- 評估過程是否會產生額外的 LLM 呼叫？是否計入稽核路徑？

## Cost per invocation
- 評估的 sampling rate 如何影響整體成本？
