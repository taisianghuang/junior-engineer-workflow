# 從零建專案：初階工程師的 Agent 協作工作流程

一套教「用有紀律的 AI Agent 自己開一個專案」的工作流程教學。核心工具：**Superpowers**（工程方法論 skill）+ **Context7**（即時查最新文件的 MCP）。

📖 **線上閱讀**：`https://taisianghuang.github.io/junior-engineer-workflow/`
（推上去並開啟 GitHub Pages 後就會生效；若你的帳號/repo 名不同，請自行替換上面網址）

---

## 內容

| # | 章節 |
| --- | --- |
| 00 | 目錄與總覽 |
| 01 | 安裝 Superpowers Skill 與 Context7 MCP（選配 awesome-design-md 設計 skill） |
| 02 | 基礎前端技術棧（Known-Good Default，含 Motion 動畫） |
| 03 | 需求 vs 架構的缺口分析 |
| 04 | 規劃資料夾結構與架構邊界 |
| 05 | 用漸進式揭露規劃 AGENT.md 與 docs/architecture |
| 06 | Superpowers 完整開發流程：Spec → PR |

---

## 本地預覽

這個網站用 [docsify](https://docsify.js.org) 製作，**沒有建置步驟**。任選一種方式：

```bash
# 方式一：用 docsify-cli（會自動開瀏覽器、支援熱更新）
npm i -g docsify-cli
docsify serve .

# 方式二：任何靜態伺服器
npx serve .
# 或
python3 -m http.server 3000
```

然後打開 `http://localhost:3000`。

> ⚠️ 不要直接用 `file://` 開 `index.html`——docsify 需要透過 HTTP 載入 markdown。

---

## 部署到 GitHub Pages

1. 把這個資料夾推到 GitHub（見下方指令）。
2. 進到 repo 的 **Settings → Pages**。
3. **Source** 選 **Deploy from a branch**。
4. **Branch** 選 `main`、資料夾選 `/ (root)`，按 **Save**。
5. 等 1~2 分鐘，網站會出現在 `https://<你的帳號>.github.io/<repo 名>/`。

> 本 repo 已內含 `.nojekyll` 空檔，確保 GitHub Pages 不會忽略 `_sidebar.md`、`_coverpage.md` 這類底線開頭的檔案。

---

## 首次推送指令

```bash
# 在這個資料夾裡（已含 .git 與初始 commit）
git remote add origin https://github.com/<你的帳號>/junior-engineer-workflow.git
git branch -M main
git push -u origin main
```

若你是全新資料夾、還沒 git init：

```bash
git init
git add .
git commit -m "docs: junior engineer agent workflow tutorial"
git branch -M main
git remote add origin https://github.com/<你的帳號>/junior-engineer-workflow.git
git push -u origin main
```
