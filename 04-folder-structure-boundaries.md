# 04 · 規劃資料夾結構與架構邊界

> 目標：根據第 3 篇確定的最終技術棧，教你怎麼下 prompt 讓 agent 查 Context7 / 官網，規劃出一個**有清楚邊界**的資料夾結構——而不是所有東西都塞進 `components/` 的一坨爛泥。

---

## 為什麼「邊界」比「資料夾好不好看」重要

初階工程師常把資料夾結構當成「檔案分類」的問題。其實真正重要的是**邊界（boundary）**：誰可以 import 誰、誰不能 import 誰。沒有邊界的專案會長成義大利麵——改一個地方，五個不相干的地方壞掉。

好的邊界要能回答三個問題：
1. **一個新功能該放哪？**（可預測）
2. **這段 code 允許 import 什麼？**（依賴方向明確）
3. **哪些是共用、哪些是某功能私有？**（封裝清楚）

---

## 常見的兩種結構

### A. Feature-based（功能導向，推薦給多數應用）

按「功能 / 領域」切，每個功能自帶它的元件、狀態、API、型別。

```
src/
├─ app/                # 應用組裝層：路由、Provider、全域佈局
├─ features/           # ★ 核心：每個功能一個資料夾
│  ├─ auth/
│  │  ├─ components/   # 只屬於 auth 的元件
│  │  ├─ api/          # auth 相關的 TanStack Query hooks
│  │  ├─ stores/       # auth 的 Zustand store
│  │  ├─ schemas/      # auth 的 Zod schema
│  │  └─ index.ts      # ★ 對外唯一出口（public API）
│  └─ dashboard/
│     └─ ...
├─ shared/             # 跨功能共用（元件、utils、型別）
│  ├─ ui/              # Shadcn UI 元件放這
│  ├─ lib/             # 純函式工具
│  └─ types/
└─ main.tsx
```

### B. Layered（分層導向，適合較小或偏 CRUD 的專案）

按「技術角色」切：所有元件一層、所有 hook 一層、所有 API 一層。小專案好上手，但功能一多就容易散。

```
src/
├─ components/
├─ hooks/
├─ api/
├─ stores/
├─ schemas/
└─ pages/
```

> 給初階工程師的建議：**功能超過 3 個就選 Feature-based**。它一開始看起來檔案較多，但長大後最不容易爛。

---

## 邊界規則（這才是重點）

不管選哪種結構，把下面規則寫死，並讓 agent 遵守：

1. **`features/*` 之間不能互相直接 import 內部檔案**。
   要用另一個功能的東西，只能透過它的 `index.ts` public API。
2. **依賴方向是單向的**：`app` → `features` → `shared`。
   `shared` 不能 import `features`；`features` 不能 import `app`。
3. **`shared/ui` 放共用元件（含 Shadcn）**，`features/*/components` 放功能私有元件。
4. **狀態放對地方**：客戶端狀態進該功能的 `stores/`（Zustand）；伺服器狀態進 `api/`（TanStack Query），不要混。

這些規則之後可以用工具強制（例如 Biome 的 import 規則、或 ESLint 的 boundaries plugin）——但先從「寫進文件、讓 agent 守」開始。

---

## 讓 agent 規劃結構的 prompt

不要直接叫 agent「幫我建資料夾」。要先讓它**查文件、理解你的技術棧慣例**，再規劃。範本：

```text
請幫我規劃這個專案的資料夾結構。

最終技術棧：[貼上第 3 篇確定的技術棧]
功能清單：[貼上 brainstorming 的功能列表]
偏好：Feature-based 結構、依賴方向單向、功能間只透過 public API 溝通。

步驟：
1. 先用 Context7 查我技術棧裡各主要函式庫（React 19、TanStack Query v5、
   Zustand v5、Shadcn 等）「官方推薦的專案結構慣例」。use context7
2. 綜合這些慣例 + 我的偏好，產出一份完整資料夾樹（含註解說明每層職責）。
3. 明確列出「邊界規則」：誰能 import 誰、誰不能。
4. 針對每個功能，說明它的 index.ts 應該對外暴露什麼。

先只產出結構與規則，還不要寫實際 code。
```

> 為什麼要它先查 Context7？因為「官方推薦結構」會隨版本演進（例如 TanStack 家族有自己的慣例）。讓 agent 拿最新慣例，而不是三年前的教學。

---

## 驗收 agent 產出的結構

拿到結構後，用這幾題自檢（agent 沒答清楚就叫它補）：

- [ ] 「一個全新功能該放哪？」有沒有唯一、明確的答案？
- [ ] 依賴方向是單向的嗎？有沒有循環 import 的風險？
- [ ] 每個功能的 `index.ts`（public API）有沒有定義清楚？
- [ ] Shadcn / 共用元件 vs 功能私有元件，分得開嗎？
- [ ] Zustand（客戶端）與 TanStack Query（伺服器）狀態，位置分得開嗎？

---

## 這一步的產出

1. 一棵**完整的資料夾樹**（含每層職責註解）。
2. 一份**邊界規則清單**。

這兩樣會在第 5 篇被寫進 `docs/architecture/`，並補上範例程式。

---

> 下一步：翻到 [`05-agent-md-progressive-disclosure.md`](./05-agent-md-progressive-disclosure.md)，用漸進式揭露把結構變成 agent 讀得懂的文件。
