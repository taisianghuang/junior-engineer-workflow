# 02 · 基礎前端技術棧（Known-Good Default）

> 目標：給你一份「已知良好的預設技術棧」。之後任何新專案，先假設用這一套，再依需求增減——這叫 **known-good default**，能大幅減少每次都從零選型的決策成本。

---

## 為什麼要有「預設技術棧」？

初階工程師最常卡在「選型癱瘓」：光是選 state 管理就能糾結一整天。與其每次重新選，不如先有一套經過驗證、彼此相容的預設。開新專案時的心態是：

> 「先用這套，除非需求逼我改。」

第 3 篇會教你怎麼判斷「需求有沒有逼你改」。

---

## 技術棧定義（Tech Stack）

| 分類 | 選型 | 角色 |
| --- | --- | --- |
| Runtime & Language | **[React 19](https://github.com/react/react)** + **[TypeScript](https://github.com/microsoft/TypeScript) (Strict Mode)** | UI 框架 + 型別安全 |
| Build Tool & Package Manager | **[Vite](https://github.com/vitejs/vite)** + **[pnpm](https://github.com/pnpm/pnpm)** | 開發/打包 + 套件管理 |
| State Management | **[Zustand](https://github.com/pmndrs/zustand) (v5+)** | 全域輕量狀態管理 |
| Data Fetching & Validation | **[TanStack Query](https://github.com/TanStack/query) (v5+)** + **[Zod](https://github.com/colinhacks/zod)** | 伺服器狀態管理 + 執行期強型別驗證 |
| UI & Styling | **[Tailwind CSS](https://github.com/tailwindlabs/tailwindcss)** + **[Shadcn UI](https://github.com/shadcn-ui/ui)** （基於 [Radix Primitives](https://github.com/radix-ui/primitives)） | 樣式 + 可組合元件 |
| Animation | **[Motion](https://motion.dev/)**（[motiondivision/motion](https://github.com/motiondivision/motion)，前身 Framer Motion） | 宣告式動畫、手勢、layout / scroll 過場 |
| Linter & Formatter | **[Biome](https://github.com/biomejs/biome)** | Rust-based 整合工具，完全替代 ESLint/Prettier |
| Performance Monitor | **[React Doctor](https://github.com/millionco/react-doctor)** | 嚴格監控不必要的 re-render 與閉包陷阱 |
| Unit & Integration Test | **[Vitest](https://github.com/vitest-dev/vitest)** + **[React Testing Library](https://github.com/testing-library/react-testing-library) (RTL)** | 單元 / 整合測試 |
| E2E Test | **[Playwright](https://github.com/microsoft/playwright)** | 端對端測試（採 Page Object Model 架構） |
| 版本控制 | **[git](https://github.com/git/git)** | — |

---

## 每個選型在解決什麼問題

**React 19 + TypeScript Strict Mode**：不是可選的裝飾，它會逼你把每個型別講清楚。初階工程師最容易被 `any` 害到，Strict 幫你擋掉。

**Vite + pnpm**：Vite 開發啟動快、HMR 快；pnpm 用 symlink 省磁碟、裝得快，且對 monorepo 友善。

**Zustand vs TanStack Query 的分工**（這是初學者最常搞混的）：
- **Zustand** 管「客戶端狀態」：UI 開關、當前選取、表單暫存等**只存在於前端**的狀態。
- **TanStack Query** 管「伺服器狀態」：從 API 拉回來的資料、快取、重試、背景更新。
- 一句口訣：**「後端來的東西給 TanStack Query，前端自己的東西給 Zustand。」**

**Zod**：在「執行期」驗證資料形狀。API 回傳的 JSON 不保證符合你的 TypeScript 型別（型別只在編譯期存在），Zod 在執行期真的去檢查，並能反推出 TS 型別。搭 TanStack Query 是黃金組合。

**Tailwind + Shadcn UI**：Tailwind 用 utility class 快速寫樣式；Shadcn 不是傳統元件庫，而是把「基於 Radix 的無樣式元件 + Tailwind 樣式」直接複製進你的專案，你完全擁有那份 code，可任意改。

**Motion**（[motion.dev](https://motion.dev/)，前身 Framer Motion，React 套件名就叫 `motion`）：宣告式的 React 動畫函式庫。用 `<motion.div>` 加上 `animate` / `whileHover` / `layout` 這類 prop 就能做出動畫、手勢、進退場與 layout 過場，不必手刻 keyframe。它採 hybrid engine，盡量把動畫交給瀏覽器原生 API 跑，兼顧效能與流暢度。
> ⚠️ 從舊教學遷移時注意：import 來源已從 `framer-motion` 改成 `motion/react`。動手前一樣 `use context7` 確認當前版本用法。

**Biome**：一個 Rust 工具同時做 lint + format，取代 ESLint + Prettier 兩套設定與外掛地獄，速度快很多。

**React Doctor**（[millionco/react-doctor](https://github.com/millionco/react-doctor)）：監控效能問題，尤其是「不必要的 re-render」與「閉包陷阱」（closure trap，例如在 `useEffect` 裡抓到過期的 state 值）。
> ⚠️ 小提醒：安裝前用 Context7 或[官方 repo](https://github.com/millionco/react-doctor) 再確認一次**當前版本的用法**（`use context7`），這類工具改版時 API 常變。

**Vitest + RTL**：Vitest 與 Vite 共用設定、跑得快；RTL 強調「像使用者一樣測試」——測行為而非測實作細節。

**Playwright + Page Object Model**：E2E 測真實瀏覽器流程。Page Object Model 把「頁面操作」封裝成物件，讓 E2E 測試好維護、不會一改 UI 就整批壞掉。

---

## 版本注意事項

- 表格裡標了 **v5+** 與 **React 19** 這種版本，是因為**大版本間 API 差很多**。這正是要裝 Context7 的原因：讓 agent 拿到「你這個版本」的文件，而不是舊寫法。
- 開始寫任何一段用到這些函式庫的 code 前，養成習慣：`use context7` 先確認當前版本用法。

---

## 這份技術棧怎麼被後面用到

- 第 3 篇：拿這份當「基準線」，比對你的實際需求，判斷夠不夠。
- 第 4、5 篇：根據最終確定的技術棧規劃資料夾與文件。
- 第 6 篇：用 Superpowers 流程實際把功能做出來。

---

> 下一步：翻到 [`03-requirement-gap-analysis.md`](./03-requirement-gap-analysis.md)，學怎麼判斷這套夠不夠 cover 你的需求。
