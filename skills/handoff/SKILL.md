---
name: handoff
description: 使用時機：使用者輸入 /thesis:handoff，要在論文 session 結束前把進度交接給下一個 session。
argument-hint: "[下一個 session 要做什麼（選填）]"
disable-model-invocation: true
---

# thesis:handoff：論文 session 交接

使用者在指令後面附的文字，當作下一個 session 的焦點。

各檔案的格式依 `${CLAUDE_PLUGIN_ROOT}/references/templates.md`，共通規則（包括取得時間的方式）依 `${CLAUDE_PLUGIN_ROOT}/references/architecture.md`。

## 步驟 0：確認架構存在
thesis/02_progress.md 不存在 → 停止，告訴使用者這個專案還沒有記憶架構：空白專案用 /thesis:init，進行中的專案用 /thesis:recover。

## 第一部分：更新長期檔案
1. 整理這次 session 的內容：完成了什麼、做到一半的工作（檔案路徑＋停在哪一步）、新的決定、指導教授的意見、還沒解決的問題。除了回顧對話，也用 `git status` 和 `git diff --stat`（不是 git repo 就看檔案修改時間）確認這次實際改了哪些檔案；對話前段被壓縮過時，以檔案變動為準。
2. 新決定 → 追加到 thesis/03_decisions.md。只記錄使用者明確同意的決定；你提出、但使用者沒有明確同意的建議不算決定，放到最後回報請使用者確認。舊條目不改；推翻舊決定時新增一條，並註明推翻的是哪一條。
3. 指導教授意見 → 追加到 thesis/04_advisor_feedback.md，保留原話。
4. 新確認的術語 → 加到 thesis/05_glossary.md。
5. 討論過的新文獻還沒有筆記 → 列在 02_progress.md 的「卡住／待確認」。
6. 這次討論改變了研究問題、範圍或貢獻 → 不要直接改 01_research_core.md，在最後回報中提出，問使用者要不要更新。

## 第二部分：寫交接文件
7. 依交接文件範本建立 thesis/sessions/YYYY-MM-DD-HHMM.md，檔名和內文的時間都用指令取得的本機時間。
   - 「下一個 session 的焦點」：使用者有附加說明就以說明為準，沒有就依進度判斷。
   - 「相關檔案」：用路徑引用，不重複其他檔案已有的內容。
8. 依範本整份覆寫 thesis/02_progress.md，不要往下累加，控制在 40 行內。「最新交接」填剛建立的交接檔路徑。

## 第三部分：回報（5 行內）
9. 列出改了哪些檔案，以及需要使用者確認的地方：還沒被同意的建議、標「推測」或「待確認」的內容、研究核心是否要更新。
