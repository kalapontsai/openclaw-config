# OpenClaw Config — 公開範本

這是 `openclaw.json` 的公開版本，所有敏感性資料已以Placeholder 取代。

---

## 需自行填寫的 Placeholder

| Placeholder | 用途 | 取得方式 |
|------------|------|---------|
| `__MINIMAX_API_KEY__` | MiniMax API 金鑰 | MiniMax 開發者平台 |
| `__TELEGRAM_BOT_TOKEN_1__` | Telegram Bot 1 Token | @BotFather |
| `__TELEGRAM_BOT_TOKEN_2__` | Telegram Bot 2 Token | @BotFather |
| `__LINE_CHANNEL_ACCESS_TOKEN__` | LINE 官方帳號 Channel Access Token | LINE Developers Console |
| `__LINE_CHANNEL_SECRET__` | LINE 官方帳號 Channel Secret | LINE Developers Console |
| `__LINE_CHANNEL_ACCESS_TOKEN_BOT3__` | LINE Bot 3 Channel Access Token | LINE Developers Console |
| `__LINE_CHANNEL_SECRET_BOT3__` | LINE Bot 3 Channel Secret | LINE Developers Console |
| `__GATEWAY_AUTH_TOKEN__` | Gateway 認證 Token | 自己生成（UUID 或任意字串）|

---

## 設定內容範圍

### 身份與模型
- **Model Provider**: MiniMax Portal（API: anthropic-messages）
- **Model 清單**: M2.5 / M2.5-highspeed / M2.5-Lightning / M2.7 / M2.7-highspeed
- **Default Model**: M2.7
- **認證方式**: OAuth（minimax-portal:default）

### Agent 架構（3 個 Agent）
| Agent | Workspace | 用途 | 工具權限 |
|-------|-----------|------|---------|
| `agent-one` | workspace | 主要 Bot | full（含 gog, obsidian, tmux 等）|
| `agent-two` | workspace-two | 第二 Bot | full |
| `agent-three` | workspace-three | 最精簡 Bot | 僅 messages |

### 頻道設定
| 頻道 | Bot | 群組政策 | 允許名單 |
|------|-----|---------|---------|
| Telegram | bot-one | allowlist | 0123456789 |
| Telegram | bot-two | allowlist | 0123456789 |
| LINE | bot-three | allowlist | Ub-00000000000 |

### 工具
- **Web Search**: DuckDuckGo（已啟用）
- **Web Fetch**: 已啟用
- **Browser**: Brave（headless mode，CDP port 18800）

### Gateway
- **Port**: 18789
- **Mode**: local（loopback bind）
- **Control UI**: 仅限 localhost

### Plugins
- telegram, minimax, line, duckduckgo

---

## 使用方式

1. 複製此資料夾到本機
2. 將所有 `__*__` placeholder 替換成實際的金鑰與 Token
3. 比對真實路徑（workspace、agentDir）是否與本機環境相符
4. 重啟 OpenClaw Gateway

---