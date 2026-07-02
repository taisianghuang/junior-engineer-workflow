# 03 · 需求 vs 架構的缺口分析

> 目標：用 Superpowers 的 `using-superpowers` / `brainstorming` 流程，把你的真實需求講清楚，然後**逐項比對**第 2 篇的基礎技術棧夠不夠。缺口就查 Context7 找候選方案，由你決策；沒缺口就直接往下。

---

## 為什麼這一步不能跳

初階工程師最常見的錯：需求還很模糊就開始選套件、開資料夾。結果做到一半發現「這個需求現有技術棧根本 cover 不了」，整個打掉重來。

正確順序是：**先把需求逼出來 → 再跟基準線比對 → 有缺口才補**。Superpowers 的 brainstorming 就是設計來逼你做第一步的。

---

## Step 1：啟動 Superpowers 釐清需求

在 Claude Code 裡執行：

```text
/superpowers:brainstorm
```

接著描述你要做的東西。**重點：講「你想達成什麼」，不要講「你想用什麼技術」**。Superpowers 會用蘇格拉底式的提問把細節逼出來。

描述需求的 prompt 範本：

```text
我想做一個 [產品一句話描述]。

使用者是誰：[誰會用、他們的情境]
核心流程：[使用者從進來到達成目標的主要步驟]
必要功能：[列 3~7 個]
資料從哪來：[自己的後端 API？第三方？localStorage？即時 WebSocket？]
有沒有特殊需求：[即時協作 / 離線 / 大量表格 / 動畫 / 檔案上傳 / 權限角色 / 圖表 …]
規模預期：[使用者量、資料量級]

請用 brainstorming 幫我把上面沒講清楚的地方問出來，最後產出一份需求摘要。
```

Superpowers 會分段把設計/需求丟回來給你確認（每段短到你真的讀得完），確認完會存成一份設計文件。**這份文件就是後面比對的依據。**

---

## Step 2：拿需求逐項比對基礎技術棧

有了需求摘要後，用下面這張檢查表逐項問自己（或直接叫 agent 幫你對）：

| 需求面向 | 基礎技術棧的預設答案 | 若需求超出，缺口在哪 |
| --- | --- | --- |
| 客戶端狀態 | Zustand | 需要複雜狀態機 / 時光旅行 debug？→ 可能要 XState / Redux Toolkit |
| 伺服器狀態 / 快取 | TanStack Query | 需要即時同步（WebSocket / 協作）？→ 可能要補即時層 |
| 資料驗證 | Zod | — 通常夠 |
| 路由 | （基礎棧未指定）| 有多頁面？→ 需補 TanStack Router / React Router |
| 表單 | （基礎棧未指定）| 複雜表單？→ 需補 React Hook Form（+ Zod resolver） |
| UI 元件 | Shadcn UI / Radix | 需要資料表格 / 圖表 / 日曆？→ 補 TanStack Table / 圖表庫 |
| 樣式 | Tailwind | — 通常夠 |
| 效能 | React Doctor | 有大型列表？→ 可能要虛擬化（TanStack Virtual） |
| 測試 | Vitest + RTL + Playwright | — 通常夠 |

> 這張表只是起點。brainstorming 過程如果冒出「離線優先」「多語系」「權限系統」「檔案上傳」等需求，都要另外列一行。

叫 agent 幫你做比對的 prompt：

```text
這是我剛剛的需求摘要：[貼上 brainstorming 產出]

這是我的基礎技術棧：[貼上第 2 篇的表格]

請逐項比對：
1. 哪些需求，基礎技術棧「已經 cover」？
2. 哪些需求，基礎技術棧「沒有對應工具」（缺口）？
3. 每個缺口，先不要幫我選，只要告訴我「缺什麼類別的工具」。
```

---

## Step 3：有缺口 → 查 Context7 找候選 → 你來決策

對每個缺口，用 Context7 拉「當前生態系」的候選方案與最新版用法，讓決策建立在真實文件上，而不是模型的舊記憶。

查詢 prompt 範本：

```text
我有一個缺口：[例如「需要客戶端路由」]。
專案限制：React 19、TypeScript strict、Vite、盡量少依賴、要跟 TanStack Query 相容。

請用 Context7 查 2~3 個主流候選方案的「最新版」文件，然後給我一張比較表：
- 候選名稱與版本
- 是否原生 TypeScript 支援
- 與現有技術棧的相容 / 衝突點
- 學習曲線（給初階工程師）
- 你的推薦與理由

use context7
```

**決策原則（給初階工程師）**：
1. **能不加就不加**：每個依賴都是未來的維護成本。
2. **選跟現有棧同生態的**：例如已經用 TanStack Query，路由就優先看 TanStack Router，設定與心智模型一致。
3. **選文件清楚、社群大的**：出問題時查得到答案。
4. **相容性 > 潮**：新潮但跟 React 19 有雷的，先跳過。

---

## Step 4：把決策記下來（輕量 ADR）

每做一個「加/不加某工具」的決定，就記一小段。這叫 ADR（Architecture Decision Record）的輕量版。以後你或 agent 回頭都知道「為什麼當初這樣選」。

範本（存成 `docs/decisions/0001-routing.md`）：

```markdown
# ADR-0001：客戶端路由選型

## 背景
需求有 5 個獨立頁面，需要 client-side routing。基礎技術棧未指定路由。

## 決策
採用 TanStack Router vX.Y。

## 理由
- 與已採用的 TanStack Query 同生態，設定心智一致。
- 原生 TypeScript、型別安全路由。
- （用 Context7 查到的版本相容性佐證）

## 被否決的方案
- React Router：可行，但型別安全與現有棧整合度略低。
```

---

## 這一步的產出

做完這篇，你手上會有：
1. 一份**釐清過的需求摘要**（brainstorming 產出）。
2. 一份**最終技術棧**（基礎棧 + 補上的缺口工具）。
3. 幾份**決策紀錄**，解釋為什麼這樣選。

這三樣是第 4、5 篇的輸入。

---

> 下一步：翻到 [`04-folder-structure-boundaries.md`](./04-folder-structure-boundaries.md)，根據最終技術棧規劃資料夾與架構邊界。
