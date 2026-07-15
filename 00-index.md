# 從零建專案：初階工程師的 Agent 協作工作流程

> 一套教你「用有紀律的 AI Agent 自己開一個專案」的工作流程。
> 核心工具：**Superpowers**（工程方法論 skill）+ **Context7**（即時查最新文件的 MCP）。

---

## 這系列在教什麼？

大部分人用 AI 寫程式的失敗模式都一樣：需求還沒講清楚，agent 就開始狂寫 code，沒測試、沒文件、沒邊界，最後產出一個「跑得動但不能維護」的原型。

這系列要教你把 agent 從「聰明但衝動的實習生」變成「有紀律的資深工程師」：先釐清需求 → 寫規格 → 排計畫 → 用 TDD 實作 → code review → 開 PR。整條線都有工具在背後幫你守規矩。

**適合對象**：已經會基本 git / 前端、想學會「怎麼帶 agent 自己開專案」的初階工程師。

**你會得到的心智模型**：
- Agent 不是拿來「代替你思考」，而是拿來「放大你的紀律」。
- 文件（AGENT.md、docs/architecture）不是寫給人看的裝飾，而是餵給 agent 的上下文。
- 「查最新文件」比「相信模型記憶」重要——這就是為什麼要裝 Context7。

---

## 前置需求

| 項目 | 說明 |
| --- | --- |
| Claude Code | 本系列以 Claude Code 為主要操作環境 |
| Node.js 18+ | Context7 與前端工具鏈需要 |
| pnpm | 本系列指定的套件管理器 |
| git | 版本控制，後面會用到 git worktree |
| 一個空資料夾 | 你的練習專案 |

---

## 目錄與學習路徑

建議照順序讀。前三篇是「開場設定」，後三篇是「實際開專案」。

| # | 檔案 | 一句話 |
| --- | --- | --- |
| 0 | 本篇 `00-index.md` | 總覽、前置需求、學習地圖 |
| 1 | [`01-setup-superpower-context7.md`](./01-setup-superpower-context7.md) | 安裝 Superpowers skill 與 Context7 MCP（選配再加 awesome-design-md 設計 skill） |
| 2 | [`02-base-tech-stack.md`](./02-base-tech-stack.md) | 基礎前端技術棧：一份「已知良好」的預設（含 Motion 動畫） |
| 3 | [`03-requirement-gap-analysis.md`](./03-requirement-gap-analysis.md) | 用 `/using-superpowers` 描述需求，比對基礎架構夠不夠，不夠就查 Context7 決策 |
| 4 | [`04-folder-structure-boundaries.md`](./04-folder-structure-boundaries.md) | 讓 agent 查文件、規劃資料夾結構與清楚的架構邊界 |
| 5 | [`05-agent-md-progressive-disclosure.md`](./05-agent-md-progressive-disclosure.md) | 用漸進式揭露規劃 AGENT.md、docs/architecture，並寫範例與 correct/against pattern |
| 6 | [`06-superpower-workflow.md`](./06-superpower-workflow.md) | Superpowers 完整流程：spec → plan → worktree → subagent → TDD → review → PR |

```
[1] 裝工具  ──►  [2] 認識預設技術棧  ──►  [3] 需求 vs 架構的缺口分析
                                                    │
                                                    ▼
[6] 完整開發流程  ◄──  [5] 寫 AGENT.md / 文件 / 範例  ◄──  [4] 規劃資料夾與邊界
```

---

## 兩個工具各扮演什麼角色？

- **Superpowers**：提供「怎麼做事」的方法論。它會在你開始寫東西時攔住你，逼你先講清楚需求、再排計畫、再用 TDD 實作。這是「流程紀律」。
- **Context7**：提供「正確的知識」。它會即時抓官方最新版文件塞進 agent 的上下文，避免 agent 用兩年前的 React 寫法寫你的 React 19 專案。這是「知識新鮮度」。

兩者互補：**紀律 + 新鮮知識**，缺一個都會翻車。

---

> 下一步：翻到 [`01-setup-superpower-context7.md`](./01-setup-superpower-context7.md) 開始安裝。
