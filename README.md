# AgentCore AI League 2026 — 大中華區備賽 repo

## 賽事資訊

- **賽事名稱**：AI League: Build Your First Agent (Greater China)
- **競賽週**：2026年9月7日（一）～ 9月11日（五）
- **每日時間**：09:00 ～ 17:00 CST
- **平台**：AWS AI Virtual League（https://awsaivirtualleague.splashthat.com/）
- **任務**：使用 Amazon Bedrock AgentCore 建構一個能連接工具、處理多步驟推理、完成複雜工作流程的 Agent
- **官方 Workshop 參考**：[Bedrock AgentCore Notion](https://victorious-moat-3d0.notion.site/Bedrock-agent-core-028aab1d8b608308b6b981b2486dd6ad)

## Workshop 9 個 Lab（總計約 3.5 小時）

| Lab | 主題 | 預估時間 | 對應本 repo |
|---|---|---|---|
| 1 | Create Agent Prototype | ~20分 | `.kiro/specs/lab01-prototype/` |
| 2 | Add Memory | ~20分 | `.kiro/specs/lab02-memory/` |
| 3 | Scale with Gateway & Identity | ~30分 | `.kiro/specs/lab03-gateway-identity/` |
| 4 | Production Observability | ~15分 | `.kiro/specs/lab04-observability/` |
| 5 | Evaluate Agent Performance | ~15分 | `.kiro/specs/lab05-evaluation/` |
| 6 | Build Customer Interface | ~20分 | `.kiro/specs/lab06-customer-interface/` |
| 7 | Govern Agent Actions (Policy) | ~20分 | `.kiro/specs/lab07-policy/` |
| 8 | Zero-Code Agents with Harness | ~25分 | `.kiro/specs/lab08-harness/` |
| 9 | Optimizing Agent Quality | ~30分 | `.kiro/specs/lab09-optimization/` |

## 環境設定（Prerequisites）

```bash
# 1. AWS CLI（最新版）
aws --version

# 2. Node.js 20.x 以上
node --version

# 3. uv (Python package manager)
curl -LsSf https://astral.sh/uv/install.sh | sh
uv --version

# 4. AgentCore CLI
npm install -g @aws/agentcore
agentcore --version

# 5. 驗證
aws sts get-caller-identity
agentcore --help
```

## 已知的坑（來自過去參考專案分析，避免重蹈覆轍）

本 repo 建立前已分析過台灣「雲湧智生黑客松」中實際使用 AgentCore 的公開專案（[cancleeric/trustforge](https://github.com/cancleeric/trustforge)，該題目優選作品），整理出以下務必注意的技術陷阱：

### 1. Entrypoint 打包路徑（部署第一個坑）
❌ 錯誤：`entrypoint: main.py` + `codeLocation: app/YourAgent/` → 無法 import 共用模組
✅ 正確：`entrypoint: app/YourAgent/main.py` + `codeLocation: "."`

### 2. Session ID 長度限制
AgentCore Memory 要求 session ID **33–256 字元**。
- ❌ `uuid.uuid4().hex`（32字元，無dash）→ 會被拒絕
- ✅ `str(uuid.uuid4())`（36字元，含dash）

### 3. Status 判斷邏輯不能把「缺失」當「成功」
❌ `int(response.get("statusCode", 200)) < 400` — 缺失狀態碼時預設200，等於預設成功
✅ 明確要求 statusCode 存在、是 int、且為 2xx，否則視為失敗

### 4. UI 絕不能謊稱連線成功
狀態顯示至少要有 5 種狀態：`configured | misconfigured | inactive | checking | unavailable`，API 呼叫失敗要顯示「unavailable」，不能靜默或誤報成功。

### 5. 每個 spec 都要包含這兩個小節
- **Governed egress**（受管控的LLM出口路徑，避免出現第二條未稽核的Bedrock呼叫）
- **Cost per invocation**（每次呼叫的成本追蹤，checkpoint 要精確到單一工作單位，不要整批checkpoint，否則重試會重複花錢）

### 6. Gateway 跟 Identity 是差異化機會
過去參考專案完全沒用到這兩個服務（都是手刻API key/自訂驗證取代），這次比賽這兩個Lab值得做得完整扎實。

### 7. Bound 每一個 remote response
- 大小上限（例如 1MB）、事件數上限（例如4096）
- 明確檢查 chunk 型別
- Client 要設 `retries`、`connect_timeout`、`read_timeout`

## Repo 結構

```
.
├── README.md                          # 本檔案
├── docs/                               # 架構決策、進度筆記
├── app/                                 # Agent 程式碼（依 Lab 進度逐步填入）
└── .kiro/specs/
    ├── lab01-prototype/
    ├── lab02-memory/
    ├── lab03-gateway-identity/
    ├── lab04-observability/
    ├── lab05-evaluation/
    ├── lab06-customer-interface/
    ├── lab07-policy/
    ├── lab08-harness/
    └── lab09-optimization/
```

每個 `.kiro/specs/labXX-*/` 底下有 `requirements.md`、`design.md`、`tasks.md` 三個檔案，依照 Lab 進度填寫。

## 參考資料

- [Amazon Bedrock AgentCore 官方 Workshop（Notion）](https://victorious-moat-3d0.notion.site/Bedrock-agent-core-028aab1d8b608308b6b981b2486dd6ad)
- [cancleeric/trustforge](https://github.com/cancleeric/trustforge) — 雲湧智生黑客松優選作品，含 AgentCore Runtime/Memory/Evaluation 整合範例
- [linjinhsien/Profit-Prophet](https://github.com/linjinhsien/Profit-Prophet) — 我自己的黑客松作品（智慧長照陪伴），README 裡已點名「上生產前需補回 Bedrock AgentCore 處理配額、驗證與稽核」，這次比賽正好補上這塊
