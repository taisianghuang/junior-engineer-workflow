# 05 · 用漸進式揭露規劃 AGENT.md 與 docs/architecture

> 目標：把第 4 篇的結構與規則，寫成 agent 真正讀得懂、且不會塞爆上下文的文件。核心概念是**漸進式揭露（progressive disclosure）**。順帶產出基本範例程式與 correct / against pattern。

---

## 核心概念：漸進式揭露（Progressive Disclosure）

Agent 的上下文（context window）是有限的。如果你把整套架構規範全塞進 `AGENT.md`，會發生兩件壞事：
1. 佔掉大量上下文，擠掉真正要做的任務。
2. Agent 讀了一大堆但抓不到重點，反而更容易亂。

**漸進式揭露的原則**：`AGENT.md` 只放「入口 + 索引 + 最重要的鐵則」，細節放在 `docs/architecture/` 底下分檔，需要時才叫 agent 去讀對應那一份。

```
CLAUDE.md（agent 行為守則，隨時載入）   ← 管「怎麼動手」
AGENT.md （專案內容入口，隨時載入）      ← 管「做什麼、去哪讀」
   │  「詳細規範見 docs/architecture/…」
   ▼
docs/architecture/           （需要時才讀）
├─ overview.md               系統總覽
├─ folder-structure.md       資料夾結構與職責
├─ boundaries.md             邊界規則（誰能 import 誰）
├─ state-management.md       Zustand vs TanStack Query 分工
├─ data-validation.md        Zod 使用慣例
├─ testing.md                Vitest/RTL/Playwright 慣例
└─ patterns/                 正反範例
   ├─ component.md
   ├─ query-hook.md
   └─ store.md
```

---

## AGENT.md 該放什麼（要很薄）

`AGENT.md` 是 agent 每次都會看到的東西，所以只放**高頻、最重要**的資訊：

```markdown
# AGENT.md

## 專案一句話
[這是什麼、給誰用]

## 技術棧（權威來源）
React 19 / TS strict / Vite / pnpm / Zustand v5 / TanStack Query v5 /
Zod / Tailwind / Shadcn UI / Biome / Vitest + RTL / Playwright

## 鐵則（Non-negotiable）
1. 需要任何函式庫用法，先用 Context7 查最新版文件，不要憑記憶。use context7
2. 客戶端狀態 → Zustand；伺服器狀態 → TanStack Query。不要混。
3. features/* 之間只透過各自的 index.ts 溝通，禁止 import 對方內部檔案。
4. 依賴方向單向：app → features → shared。
5. 所有外部資料進來都要過 Zod 驗證。
6. 用 TDD：先寫測試再寫實作（見 docs/architecture/testing.md）。

## 詳細規範索引（需要時再讀）
- 資料夾結構 → docs/architecture/folder-structure.md
- 邊界規則 → docs/architecture/boundaries.md
- 狀態管理 → docs/architecture/state-management.md
- 資料驗證 → docs/architecture/data-validation.md
- 測試 → docs/architecture/testing.md
- 正反範例 → docs/architecture/patterns/
```

> 重點：`AGENT.md` 不解釋細節，它**指路**。細節在 `docs/architecture/`。

---

## CLAUDE.md：約束 agent 的「行為」（跟 AGENT.md 分工）

`AGENT.md` 管的是**專案內容**（這是什麼、技術棧、架構鐵則、去哪讀細節）。但還有一類東西跟專案內容無關，而是「agent 動手時該有的紀律」——例如「先想清楚再寫」「只做被要求的事」「改動要外科手術式、不要順手亂改」。這些**行為守則**放進另一份 `CLAUDE.md`，跟 `AGENT.md` 分工：

| 檔案 | 管什麼 | 換專案還能沿用嗎 |
| --- | --- | --- |
| `AGENT.md` / `AGENTS.md` | 專案**內容**：架構、技術棧、邊界、docs 索引（WHAT／指路） | 大多要重寫 |
| `CLAUDE.md` | agent **行為**：怎麼思考、怎麼動手（HOW to act） | 幾乎可以直接帶著走 |

> 為什麼分開：行為守則跟專案內容正交。分成兩檔，你換到下一個專案時 `CLAUDE.md` 幾乎原封不動就能用，只需重寫 `AGENT.md`。

下面這份是可以直接抄的 `CLAUDE.md` 範本，重點在**限制 agent 的行為**、擋掉初階最常見的「過度發揮」：

````markdown
# Claude Agent Configuration

This file contains **agent behavioral rules** — how the agent should think and act.

For the **project's main content** (architecture, skills, workflows, conventions), refer to [AGENTS.md](AGENTS.md).

---

# Agent Behavioral Rules

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding
**Don't assume. Don't hide confusion. Surface tradeoffs.**
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them — don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First
**Minimum code that solves the problem. Nothing speculative.**
- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility"/"configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

## 3. Surgical Changes
**Touch only what you must. Clean up only your own mess.**
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken. Match existing style.
- If you notice unrelated dead code, mention it — don't delete it.
- Remove only the imports/vars/functions YOUR changes made unused.
- The test: every changed line should trace to the user's request.

## 4. Language for User-Facing Confirmation
**Use Traditional Chinese (繁體中文) for anything that needs the user's review or confirmation** — issues, PR descriptions/comments, plans, specs, decision points, clarifying questions, summaries.
Code, code comments, commit messages, and internal logs stay in English unless told otherwise.

## 5. Goal-Driven Execution
**Define success criteria. Loop until verified.**
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
```
Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come *before* implementation rather than after mistakes.
````

> 這五條的共同精神：**先想再寫、只做該做的、動最小的刀、要你確認的事用中文講、把任務變成可驗證的目標**。它跟 `AGENT.md` 的架構鐵則一搭一唱——一個管「做什麼」，一個管「怎麼做」。

---

## 讓 agent 產生 docs/architecture 的 prompt

```text
請根據以下輸入，用漸進式揭露的方式建立專案文件：

輸入：
- 最終技術棧：[貼上]
- 資料夾結構與邊界規則：[貼上第 4 篇產出]

要求：
1. 產生一份「薄」的 AGENT.md：只放專案簡介、技術棧、6~8 條鐵則、以及指向
   docs/architecture/ 各檔的索引。不要在 AGENT.md 裡展開細節。
2. 在 docs/architecture/ 底下，為以下主題各建一份獨立檔案：
   overview / folder-structure / boundaries / state-management /
   data-validation / testing。
   每份聚焦單一主題，長度控制在讀得完的範圍。
3. 每份 docs 若涉及某函式庫的用法，先用 Context7 查最新版慣例再寫。use context7

先產文件，範例程式下一步再處理。
```

---

## 產生範例程式 + correct / against pattern

文件寫規則，**範例程式讓規則變具體**。對每個關鍵慣例（元件、query hook、store），準備一組「正確做法（correct）」與「反面教材（against / anti-pattern）」，agent 看了就知道邊界在哪。

讓 agent 產範例的 prompt：

```text
請為專案的核心慣例各寫一組範例，放進 docs/architecture/patterns/：

對「元件」「TanStack Query hook」「Zustand store」各產出：
- ✅ correct pattern：符合我們架構規則的正確寫法（可直接當範本）
- ❌ against pattern：常見的錯誤寫法，並用註解標出「錯在哪、違反哪條鐵則」

寫之前先用 Context7 確認 React 19 / TanStack Query v5 / Zustand v5 的最新
語法。use context7

同時在 src/ 對應位置放一份最小可運行的範例檔，讓資料夾結構不是空的。
```

### 範例：一個 correct / against 對照長什麼樣

下面是「狀態放對地方」這條鐵則的示意（你的 agent 產出會更完整）：

```tsx
// ❌ against：把伺服器資料塞進 Zustand，手動 fetch、手動管快取
// 違反鐵則 #2（伺服器狀態應交給 TanStack Query）
const useUserStore = create((set) => ({
  users: [],
  fetchUsers: async () => {
    const res = await fetch('/api/users');
    set({ users: await res.json() }); // 沒驗證、沒快取、沒重試
  },
}));
```

```tsx
// ✅ correct：伺服器狀態交給 TanStack Query，並用 Zod 驗證
// 符合鐵則 #2（伺服器狀態）與 #5（外部資料過 Zod）
const UsersSchema = z.array(z.object({ id: z.string(), name: z.string() }));

function useUsers() {
  return useQuery({
    queryKey: ['users'],
    queryFn: async () => {
      const res = await fetch('/api/users');
      return UsersSchema.parse(await res.json()); // 執行期驗證
    },
  });
}
```

> 這種「一正一反」的對照，是餵給 agent 最有效的教材之一——它比一堆文字規則更能讓 agent 抓到你的品味與邊界。

---

## 為什麼這樣做對「帶 agent」特別重要

- **AGENT.md 薄** → 每次對話都省上下文，agent 專注在任務。
- **docs 分檔** → agent 只在需要時載入對應規範，不會被無關細節干擾。
- **correct/against 範例** → agent 有明確標竿可對齊，產出風格一致。
- **Context7 查最新版** → 範例不會用過時語法把整個專案帶歪。

---

## 這一步的產出

1. 一份很薄、只指路的 `AGENT.md`（專案內容）。
2. 一份約束 agent 行為的 `CLAUDE.md`（行為守則，可跨專案沿用）。
3. `docs/architecture/` 底下一組分主題的規範文件。
4. `docs/architecture/patterns/` 裡的 correct / against 對照。
5. `src/` 裡最小可運行的範例檔（資料夾不再是空的）。

---

> 下一步：翻到 [`06-superpower-workflow.md`](./06-superpower-workflow.md)，用 Superpowers 完整流程把功能一個個做出來。
