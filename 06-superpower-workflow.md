# 06 · Superpowers 完整開發流程：從 Spec 到 Pull Request

> 目標：把前面所有準備（技術棧、資料夾、文件、範例）串起來，用 Superpowers 的完整流程，真的把一個功能做出來並開 PR。這一篇是整個系列的收斂點。

---

## 全流程一張圖

```
需求
 │  /superpowers:brainstorm
 ▼
[1] Spec 規格          ← 逼你講清楚「要做什麼」
 │  /superpowers:write-plan
 ▼
[2] Plan 計畫          ← 拆成 2~5 分鐘一顆的小任務，每顆含檔案路徑、程式、驗證步驟
 │  using-git-worktrees
 ▼
[3] Worktree 隔離環境  ← 開新分支的獨立工作區，跑專案初始化、確認測試 baseline 乾淨
 │  /superpowers:execute-plan（subagent-driven）
 ▼
[4] Subagent 分派      ← 每顆任務派一個全新的 subagent 去做
 │  test-driven-development
 ▼
[5] TDD 實作           ← 先寫測試（紅）→ 寫實作（綠）→ 重構
 │  兩階段 review
 ▼
[6] Code Review        ← 第一階段查「符不符合 spec」，第二階段查「程式品質」
 │  verification-before-completion
 ▼
[7] Pull Request       ← 全部測試通過後，選擇 merge / 開 PR / 保留分支 / 丟棄
```

Superpowers 的 skill 多半會**自動觸發**，你不用死背指令；但了解每一步在幹嘛，你才知道它做得對不對。

> 💡 **最簡單的用法**：直接叫 `/superpowers:using-superpowers`，再把你想做的事**描述清楚**就好。它會自己判斷你現在落在上面哪個工作流階段（該 brainstorm？該 write-plan？該 execute？），幫你接上對應的 skill。你只要負責「把目標講清楚」，流程它會帶——記不住底下那串指令也沒關係。

---

## [1] Spec：釐清要做什麼

```text
/superpowers:brainstorm
```

- Superpowers 不會直接寫 code，而是用提問把需求逼出來。
- 它會**分段**把設計丟回來給你，每段短到你讀得完，逐段確認。
- 確認後存成設計 / spec 文件。

> 給初階工程師：這一步最反直覺也最重要。你會很想跳過直接寫 code，忍住。含糊的需求 = 之後大量返工。

---

## [2] Plan：拆成可執行的小任務

```text
/superpowers:write-plan
```

- 把 spec 拆成一連串**2~5 分鐘就能完成**的小任務。
- 每顆任務都很具體：**確切的檔案路徑、要寫的程式、驗證步驟**。
- 任務夠小，才能交給 subagent 穩定完成，也才好 review。

> 這裡會用到你第 5 篇寫的 `AGENT.md` 與 `docs/architecture/`——計畫會依你定的邊界與慣例來拆。

---

## [3] Worktree：開一個乾淨的隔離工作區

設計通過後，Superpowers 會用 **git worktree** 開一個獨立工作區：

- 在**新分支**上建立隔離的 workspace，不污染你的主分支。
- 跑專案初始化（安裝依賴等）。
- **確認測試 baseline 是乾淨的**（現有測試全綠），才開始動工。

為什麼用 worktree 而不是普通切分支？因為 worktree 讓你能**同時**有多個工作區並存（主分支繼續、實驗分支另開一個資料夾），互不干擾——這對「多個 subagent 平行做事」特別有用。

---

## [4] Subagent：把任務分派出去

```text
/superpowers:execute-plan
```

- Superpowers 對計畫裡的**每一顆任務，派一個全新的 subagent** 去執行。
- 每個 subagent 只帶「這顆任務需要的上下文」，focus、不被無關資訊干擾。
- 這就是為什麼第 5 篇要做漸進式揭露：subagent 能精準載入該讀的 `docs/architecture/` 那一份。

> 心智模型：主 agent 是「工頭」，subagent 是「一次只做一件事的專職工人」。

---

## [5] TDD：先測試，再實作

每顆任務內部走 **test-driven-development**：

1. **紅（Red）**：先寫一個會失敗的測試，描述「這段程式該有的行為」。
2. **綠（Green）**：寫剛好讓測試通過的實作，不多寫。
3. **重構（Refactor）**：在測試保護下整理程式。

用到你技術棧裡的 Vitest + RTL（單元/整合）、Playwright（E2E）。

> 為什麼 agent 特別需要 TDD？因為測試是 agent 的「護欄」。有紅綠燈，agent 才知道自己有沒有真的做對，而不是自我感覺良好地說「完成了」。

---

## [6] Code Review：兩階段把關

任務完成後，Superpowers 做**兩階段 review**：

1. **第一階段——符不符合 spec**：做出來的東西是不是計畫要的那個？有沒有做多、做少、做歪？
2. **第二階段——程式品質**：命名、邊界、可讀性、有沒有違反你 `AGENT.md` 的鐵則。

配合你技術棧裡的 Biome（lint/format）與 React Doctor（re-render / 閉包陷阱）一起把關。

做 code review 時，值得**明確點名**要看哪些面向，避免 review 流於「看起來沒問題」：

- **安全性**：輸入驗證、機密外洩、注入風險。
- **效能瓶頸**：不必要的 re-render、N+1 查詢、沒必要的重算或大物件複製。
- **架構邊界**：有沒有違反 `AGENT.md` 定的依賴方向（`app → features → shared`）與 `features/*` 之間只走 `index.ts` 的規則。
- **程式碼一致性**：命名、風格、慣例是否跟既有程式一致。

你可以用 Superpowers 的 review 流程，或直接用 Claude Code 內建指令：

```text
/code-review high --commit
```

`high` 是 review 力度（涵蓋更廣、可能含較不確定的發現）；`--commit` 針對當前 commit 的變更做審查。把上面四個面向寫進你的要求，review 會更聚焦。

---

## [7] Pull Request：收尾

所有任務完成、Superpowers 用 **verification-before-completion** 確認**全部測試通過**後，會給你幾個選擇：

- **Merge** 這個分支回去
- **開一個 GitHub Pull Request**
- **保留分支**之後再處理
- **全部丟棄**（實驗失敗就乾淨收掉）

選完，worktree 會被清理掉。

> 給初階工程師：開 PR 不是流程的裝飾。PR 是「把你的變更攤開給人（或未來的你）檢視」的儀式，也是團隊協作的最小單位。養成每個功能一條分支、一個 PR 的習慣。

---

## 把整個系列收斂起來

回頭看你走過的路：

1. 裝了 **Superpowers**（紀律）+ **Context7**（新鮮知識）。
2. 有一套 **known-good 技術棧** 當預設。
3. 學會**比對需求與架構的缺口**，有缺口才查文件補。
4. 規劃了**有邊界的資料夾結構**。
5. 用**漸進式揭露**寫了 `AGENT.md` 與 `docs/architecture`，還有正反範例。
6. 用 **spec → plan → worktree → subagent → TDD → review → PR** 把功能做出來。

這一整套的目的只有一個：**讓 agent 放大你的工程紀律，而不是放大你的混亂。**

---

> 🎉 你已經走完整個系列。回到 [`00-index.md`](./00-index.md) 可以再快速複習全貌。
