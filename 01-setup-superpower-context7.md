# 01 · 安裝 Superpowers Skill 與 Context7 MCP

> 目標：把兩個工具裝好並驗證。你可以自己敲指令，也可以「直接把 GitHub 網址丟給 agent 幫你裝」。

---

## 先搞懂：這兩個是不同層級的東西

| | Superpowers | Context7 |
| --- | --- | --- |
| 類型 | Claude Code **plugin / skill 集合** | **MCP server**（工具伺服器） |
| 給 agent 的能力 | 一套工程方法論（brainstorm、plan、TDD、review…） | 即時查詢函式庫的最新版官方文件 |
| 安裝方式 | 透過 plugin marketplace | 透過 `claude mcp add` 或 plugin |
| 作者 | Jesse Vincent（GitHub: obra）/ Prime Radiant | Upstash |

---

## 方法 A（推薦）：把 GitHub 丟給 agent 自己裝

這是最省事的做法。開一個 Claude Code session，貼給它類似這樣的 prompt：

```text
請幫我在這台機器的 Claude Code 安裝兩個東西，裝完後跟我確認每一步的結果：

1. Superpowers（工程方法論 skill 框架）
   GitHub: https://github.com/obra/superpowers
   請用官方建議的 plugin marketplace 方式安裝。

2. Context7 MCP（即時查最新文件）
   GitHub: https://github.com/upstash/context7
   請用 Claude Code 的 remote HTTP 方式安裝，先不要用 API key（先跑免費額度）。

安裝完成後，請列出：
- Superpowers 有哪些可用的 slash 指令（例如 /superpowers:brainstorm）
- Context7 提供哪些工具（例如 resolve-library-id、get-library-docs）
- 各自的驗證指令與預期輸出
```

Agent 會去讀官方 README 並照著做。**但你仍然要自己看得懂它敲了什麼、結果對不對**——所以下面手動版你也要讀過一遍。

---

## 方法 B：手動安裝 Superpowers

Superpowers 透過 Claude Code 的 plugin marketplace 安裝。在 Claude Code 裡依序執行：

```text
# 1. 加入 marketplace
/plugin marketplace add obra/superpowers-marketplace

# 2. 安裝 superpowers plugin
/plugin install superpowers@superpowers-marketplace
```

> 也可以走 Anthropic 官方 marketplace：`/plugin install superpowers@claude-plugins-official`。兩條路擇一即可。

### 驗證 Superpowers

```text
/help
```

你應該要看到類似這幾個指令：

- `/superpowers:brainstorm` — 互動式釐清需求與設計
- `/superpowers:write-plan` — 產生實作計畫
- `/superpowers:execute-plan` — 分批執行計畫

Superpowers 的 skill 會**自動觸發**：當它偵測到你要開始寫東西，就會先跳出來要你講清楚需求，而不是直接寫 code。它也有 session-start hook，會在每個 session 開頭注入 `using-superpowers` 這個 bootstrap skill。

---

## 方法 B：手動安裝 Context7

對 Claude Code 來說，最簡單是用 remote HTTP 方式。在**終端機**（不是 Claude Code 對話框內）執行：

```bash
# 免費版（不帶 API key，有基本 rate limit）
claude mcp add --transport http context7 https://mcp.context7.com/mcp
```

如果你之後遇到 rate limit，可以到 context7.com/dashboard 申請免費 API key，再改成帶 header 的版本：

```bash
claude mcp add --scope user \
  --header "CONTEXT7_API_KEY: YOUR_API_KEY" \
  --transport http context7 https://mcp.context7.com/mcp
```

> 想完全在本機跑（stdio 版）也可以，需要 Node 18+：
> ```bash
> claude mcp add context7 -- npx -y @upstash/context7-mcp@latest
> ```

### 驗證 Context7

```bash
claude mcp list        # 應該看到 context7
claude mcp get context7  # 看細節與連線狀態
```

Context7 主要提供兩個工具：
- `resolve-library-id`：把「react」「zustand」這種一般名字，轉成 Context7 專用的 library ID（例如 `/vercel/next.js`）。
- `get-library-docs`：用 library ID 拉該版本的官方文件。

### 怎麼用 Context7

最簡單的用法：在任何需要「最新、正確版本文件」的 prompt 尾巴加上 `use context7`。例如：

```text
用 TanStack Query v5 寫一個帶 Zod 驗證的 useQuery 範例。use context7
```

Context7 會自動辨識你講的函式庫、抓對應版本的文件、塞進 agent 上下文，讓它寫出**符合當前版本**的 code，而不是憑記憶掰。

你也可以直接指定 library ID 跳過比對步驟，例如 `/tanstack/query`。

---

## 讓 Context7 自動生效（選配但強烈建議）

與其每次手動打 `use context7`，不如寫進專案規則，讓 agent 在需要文件時自動去查。在專案根目錄的 `CLAUDE.md`（或你的 `AGENT.md`）加一條規則：

```markdown
## 文件查詢規則
當我需要任何函式庫 / API 的用法、設定、範例時，
一律先用 Context7 MCP 查最新版官方文件，不要憑記憶回答。
```

---

## 加碼（選配）：awesome-design-md — DESIGN.md 設計系統 skill

除了「方法論」（Superpowers）與「最新文件」（Context7），還有一塊常被初階工程師忽略：**視覺一致性**。agent 很會刻功能，但每個畫面的顏色、間距、字級、互動常常各做各的，最後拼起來很雜。

[**awesome-design-md**](https://github.com/VoltAgent/awesome-design-md)（VoltAgent 維護，MIT 授權）就是補這一塊的。它是一份精選的 **`DESIGN.md`** 集合。

| | awesome-design-md |
| --- | --- |
| 類型 | 一份**純文字設計系統**（`DESIGN.md`）語料庫，非套件、無需安裝工具 |
| 給 agent 的能力 | 讓 agent 讀一份設計規範，產出**風格一致**的 UI |
| 內容 | 73+ 個知名品牌（Stripe、Vercel、Shopify、Claude…）拆解出的設計系統，含色票、字體、元件規格、排版與互動準則 |
| 由來 | `DESIGN.md` 是 Google Stitch 提出的格式——一份給 AI agent 讀、用來產一致 UI 的純文字設計文件 |

### 怎麼裝、怎麼用

它不是傳統「安裝」，而是**把一份 `DESIGN.md` 放進專案根目錄，再叫 agent 遵守它**：

```text
1. 到 https://github.com/VoltAgent/awesome-design-md 挑一個接近你想要風格的品牌，
   複製它的 DESIGN.md（或當靈感自己改一份）。

2. 存成專案根目錄的 DESIGN.md。

3. 在 CLAUDE.md / AGENT.md 加一條規則，讓 agent 每次寫 UI 都先讀它。
```

在 `CLAUDE.md`（或 `AGENT.md`）加規則，讓它像 Context7 一樣自動生效：

```markdown
## 設計規範
所有 UI（顏色、間距、字級、圓角、互動、動畫節奏）一律遵守根目錄的 `DESIGN.md`。
需要新元件或樣式時，先讀 `DESIGN.md` 對齊既有 token，不要自己另創一套風格。
```

這樣它會和第 2 篇的 **Tailwind + Shadcn + Motion** 搭起來：Shadcn 給你能改的元件、Motion 給你動畫、`DESIGN.md` 給 agent 一致的品味基準。

---

## 常見問題

- **`/plugin` 指令找不到？** 確認你的 Claude Code 版本夠新，plugin 系統是較新的功能。
- **Context7 回傳空的工具清單 / 連線錯誤？** 可能是舊版 client 不支援 Streamable HTTP。改用 stdio 版（`npx -y @upstash/context7-mcp`）當退路，並升級 client。
- **裝完 agent 還是憑記憶亂寫？** 檢查你有沒有在 prompt 裡實際觸發 Context7（加 `use context7` 或寫進規則），MCP 裝了不代表每次都會用。

---

> 工具就緒後（Superpowers、Context7，選配再加 awesome-design-md），翻到 [`02-base-tech-stack.md`](./02-base-tech-stack.md)，認識我們的預設技術棧。
