# Hermes + OpenClaw 雙 Agent 設置筆記

> 架構:User (WhatsApp) → **Hermes**(守門人:過濾 + 批准 + 記錄)
> → 結構化 handoff → **OpenClaw**(執行者:只執行 + 回報) → Hermes 總結通知 User
>
> 設計原則:defense-in-depth、least privilege、full audit、human-in-the-loop。

---

## 0. 系統概述

| 角色 | 工具 | 職責 | 技術棧 |
|------|------|------|--------|
| 守門人 / Brain | Hermes Agent (Nous Research) | 接收請求、政策過濾、安全審核、優先級、批准/拒絕/要求澄清 | Python 3.11 + Node v22(installer 自動裝) |
| 執行者 / Hands | OpenClaw | 接收「已批准」任務、執行工具、回報結果 | Node 24(或 22.19+) |

```
┌─────────┐   request   ┌──────────┐   approved task   ┌──────────┐
│  User   │ ──────────► │  HERMES  │ ────────────────► │ OPENCLAW │
│(WhatsApp)│ ◄────────── │(gatekeep)│ ◄──────────────── │(execute) │
└─────────┘   summary    └──────────┘     result/ESC    └──────────┘
                              │  audit log (approval ID 貫穿全程)
                              ▼
```

---

## 1. 前置準備

### 1.1 伺服器
- OS:Ubuntu(macOS / WSL2 同樣支援)。
- **唯一硬性前置(非 Windows):`git`**,確認:`git --version`。
- Hermes installer 會自動裝:`uv`、Python 3.11、Node.js v22、`ripgrep`、`ffmpeg`、Playwright(Chromium)。你**唔需要**手動裝呢啲。
- ⚠️ Low-RAM 提示(你嘅 deployment,非文件內容):
  - Hermes 跑頻繁 → 揀細啲嘅 quantized 本地模型;OpenClaw 真正執行先用大啲。
  - 監控 `htop`,設 swap;headless 唔需要 browser 時,Hermes 用 `--skip-browser` 慳資源。

### 1.2 帳號 / Key
- **LLM provider**:文件示範用 Nous Portal 或 OpenRouter。⚠️ 若你要本地 Ollama,係透過 `hermes model` 揀本地 endpoint(文件未明寫 Ollama,出片前自己 `hermes model` 行一次確認選項)。
- ⚠️ **WhatsApp**:建議用 dedicated number(避免主號被 ban)。
- ⚠️ **Google Drive**:用 service account,least privilege,只 whitelist 指定 folder。
- Secrets:一律放 `.env` / systemd `EnvironmentFile`,**唔好 hardcode**。

---

## 2. 安裝 Hermes(守門人)

### 2.1 安裝
```bash
# Linux / macOS / WSL2 / Android(Termux)
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash

# headless 唔要 browser automation:
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash -s -- --skip-browser
```
Windows(原生 PowerShell):
```powershell
iex (irm https://hermes-agent.nousresearch.com/install.ps1)
```
> installer 會自動處理所有 dependency、clone repo、建 venv、設好全域 `hermes` 指令、配置 LLM provider。

### 2.2 安裝後
```bash
source ~/.bashrc          # 或 source ~/.zshrc
hermes doctor             # 檢查環境(會講你缺咩、點 fix)
hermes setup              # 完整 wizard
# 最快路徑(一條 command 登入 Nous + 開 Tool Gateway):
hermes setup --portal
```
個別重設:
```bash
hermes model              # 揀 LLM provider / model(本地模型喺呢度設)
hermes tools              # 開關 tools(做 tool gating)
hermes gateway setup      # 設 WhatsApp 等 messaging platform
hermes config set KEY value
```

### 2.3 安裝佈局
| 安裝方式 | 程式碼位置 | binary | 資料目錄 |
|---|---|---|---|
| Per-user(git installer) | `~/.hermes/hermes-agent/` | `~/.local/bin/hermes` | `~/.hermes/` |
| Root-mode(sudo) | `/usr/local/lib/hermes-agent/` | `/usr/local/bin/hermes` | `/root/.hermes/` 或 `$HERMES_HOME` |

### 2.4 守門人邏輯(你嘅設計)
- Decision schema:`APPROVE / REJECT / CLARIFY / ESCALATE` + reason + rules_version + approval_id。
- 分類 request:info query / action / sensitive / financial / irreversible。
- 全部 decision 寫入 audit log(request ID + timestamp + reason)。
- ⚠️ Hermes 有 learning loop / skills,初期可能 over- 或 under-filter,要人手 review skills 成長。

### 2.5 Troubleshooting(文件)
| 問題 | 解決 |
|---|---|
| `hermes: command not found` | `source ~/.bashrc` 或檢查 PATH |
| API key not set | `hermes model` 或 `hermes config set OPENROUTER_API_KEY your_key` |
| 更新後 config 唔見 | `hermes config check` → `hermes config migrate` |
| 萬用診斷 | `hermes doctor` |

---

## 3. 安裝 OpenClaw(執行者)

### 3.1 系統需求
- Node 24(推薦)或 22.19+(installer script 會自動處理 Node)。
- `pnpm` 只喺 build from source 先需要。

### 3.2 安裝(推薦 installer script)
```bash
# macOS / Linux / WSL2
curl -fsSL https://openclaw.ai/install.sh | bash

# 唔行 onboarding:
curl -fsSL https://openclaw.ai/install.sh | bash -s -- --no-onboard
```
Windows(PowerShell):
```powershell
iwr -useb https://openclaw.ai/install.ps1 | iex
```

其他方式:
```bash
# 本地 prefix(裝喺 ~/.openclaw,唔依賴系統 Node)
curl -fsSL https://openclaw.ai/install-cli.sh | bash

# npm
npm install -g openclaw@latest
openclaw onboard --install-daemon

# pnpm(裝完要批准 build script)
pnpm add -g openclaw@latest
pnpm approve-builds -g
openclaw onboard --install-daemon

# from source
git clone https://github.com/openclaw/openclaw.git
cd openclaw
pnpm install && pnpm build && pnpm ui:build
pnpm link --global
openclaw onboard --install-daemon
```

### 3.3 驗證
```bash
openclaw --version          # CLI 在唔在
openclaw doctor             # config 問題檢查
openclaw gateway status     # Gateway 有冇 running
```

### 3.4 Managed startup(daemon)
- macOS:`openclaw onboard --install-daemon` 或 `openclaw gateway install`(LaunchAgent)。
- Linux / WSL2:同上指令 → systemd user service。
- Windows:Scheduled Task(失敗則 fallback Startup-folder)。

### 3.5 ⚠️ 執行者安全限制(你嘅設計,文件未列出細節)
> 以下 `SOUL.md`、`AGENTS.md`、`agents.defaults.sandbox.mode` 等屬假設,**請去 OpenClaw 文件嘅 Agents / Capabilities 章節核實確切檔名同 config key 先正式採用**。
- 強制格式:OpenClaw 只接受以 `Hermes Approved [ID: xxx]` 開頭嘅任務,否則回 `ESCALATE_TO_HERMES`。
- Sandbox:非主要 session 收緊 tool 權限(deny browser / cron / gateway 等)。
- 每個 tool call 必須帶 approval metadata(Hermes request ID)。

### 3.6 Troubleshooting:`openclaw` not found(文件)
```bash
node -v               # Node 裝咗未
npm prefix -g         # 全域 package 喺邊
echo "$PATH"          # 全域 bin 有冇喺 PATH
# 若 $(npm prefix -g)/bin 唔喺 PATH:
export PATH="$(npm prefix -g)/bin:$PATH"   # 加落 ~/.zshrc 或 ~/.bashrc
```

> 📌 OpenClaw 文件側欄有「**Migrating from Hermes**」一頁。出片前值得睇,因為佢可能影響你係「兩個並存」定「OpenClaw 取代 Hermes 部分功能」嘅取捨。

---

## 4. 兩者串連

> ⚠️ 全節屬架構設計,非任一文件直接提供嘅官方 handoff 機制。

流程:
1. User → WhatsApp → Hermes gateway。
2. Hermes 過濾 + 政策 + 決定(approve / reject / clarify)。
3. approve → 輸出**結構化 handoff**(original request、approved plan、rules_version、priority、approval_id)。
4. OpenClaw 接收,只執行明確批准部分。
5. OpenClaw 回報結果 → Hermes 總結通知 User。

串連方式(由淺到深):
- 簡單:兩者共用同一 WhatsApp / dedicated chat,Hermes 用 JSON message 傳 OpenClaw。
- 中級:Hermes 用 tool / skill 觸發 OpenClaw。
- 進階:subagent delegation / ACP(若雙方支援 — **需核實**)。

安全:handoff message 驗證來源(shared secret / 簽名);approval_id 貫穿所有 audit;OpenClaw 遇 ambiguous / risky 即 ESCALATE。

---

## 5. 設規則(核心)

- 存放:獨立 `rules/`(git versioned),`RULES.md`(人睇)+ JSON/YAML(機器讀)。
- 分類(高 → 低優先):
  1. Core Safety(non-negotiable)
  2. Privacy & Compliance(⚠️ HK PDPO:PII 最小化、consent、GDrive 限 whitelist folder)
  3. Operational Boundaries(action whitelist、WhatsApp 只 send pre-approved contacts、irreversible 行動須人手確認)
  4. Priority & Triage
  5. Escalation Triggers(uncertainty / 高風險 / rules conflict / 低 confidence)
  6. Executor-specific(OpenClaw 只執行、不規劃)
- 寫法:imperative + specific + positive/negative few-shot examples;明確 conflict resolution order;每條配 adversarial test case。
- Hermes 端:skills + learning loop 強化 filtering;system prompt 注入 core rules。
- OpenClaw 端:⚠️ `SOUL.md`(executor persona,須先確認檔名)。

---

## 6. 常見問題 + 安全提醒

**Troubleshooting**
- Hermes:`hermes doctor`;command not found → reload shell;API key → `hermes model`。
- OpenClaw:`openclaw doctor` / `openclaw gateway status`;not found → 修 PATH(見 3.6)。
- ⚠️ Ollama OOM / 慢(low-RAM):quantization、限 context、唔好兩個 heavy model 同時跑。
- ⚠️ WhatsApp 掉線 / ban:dedicated number、rate limit handling。
- Handoff 格式錯:標準化 JSON schema + validation。

**安全提醒(分級)**
- 🔴 Critical:irreversible / financial / external send / delete → 強制 human-in-the-loop。
- 🔴 Least privilege 貫穿(sandbox、folder whitelist、tool scope)。
- 🟠 完整 audit log(approval + tool call + result)+ retention policy。
- 🟠 監控異常(approval rate 突升、blocked 激增)。
- 🟡 定期 backup(prompts / rules / workspace / logs);staging 先 test 新 rules / tools。
- 🟡 Incident response:revoke → notify → rollback → review rules。

**Maintenance**
- systemd auto-restart;定期 `hermes doctor` + `openclaw doctor`。
- 簡單 dashboard:approval rate、top blocked categories、latency、RAM。
