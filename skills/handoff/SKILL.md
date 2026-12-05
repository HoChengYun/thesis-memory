---
name: handoff
description: 使用時機：使用者輸入 /thesis:handoff，要在論文 session 結束前把進度交接給下一個 session。
argument-hint: "[下一個 session 要做什麼（選填）]"
disable-model-invocation: true
---

# thesis:handoff：論文 session 交接

使用者在指令後面附的文字，當作下一個 session 的焦點。

各檔案的格式依 `${CLAUDE_PLUGIN_ROOT}/references/templates.md`，共通規則依 `${CLAUDE_PLUGIN_ROOT}/references/architecture.md`。

## 步驟 0：確認架構存在、確認身分
- thesis/02_progress.md 不存在 → 停止，告訴使用者這個專案還沒有記憶架構：空白專案用 /thesis:init，進行中的專案用 /thesis:recover。
- 目前的 session 是子任務 session（正在依照 thesis/tasks/ 底下的派工單工作）→ 不更新任何共用檔案。改成依派工單最後附的格式，在該任務資料夾寫 result.md，然後提醒使用者回主 session 執行 /thesis:merge，到此結束。

## 第一部分：更新長期檔案
1. 回顧這次對話，整理出：完成了什麼、做到一半的工作（檔案路徑＋停在哪一步）、新的決定、指導教授的意見、還沒解決的問題。
2. 新決定 → 追加到 thesis/03_decisions.md。舊條目不改；推翻舊決定時新增一條，並註明推翻的是哪一條。
3. 指導教授意見 → 追加到 thesis/04_advisor_feedback.md，保留原話。
4. 新確認的術語 → 加到 thesis/05_glossary.md。
5. 討論過的新文獻還沒有筆記 → 列在 02_progress.md 的「卡住／待確認」。
6. 這次討論改變了研究問題、範圍或貢獻 → 不要直接改 01_research_core.md，在最後回報中提出，問使用者要不要更新。

## 第二部分：寫交接文件
7. 依交接文件範本建立 thesis/sessions/YYYY-MM-DD-HHMM.md（用現在的時間）。
   - 「下一個 session 的焦點」：使用者有附加說明就以說明為準，沒有就依進度判斷。
   - 「相關檔案」：用路徑引用，不重複其他檔案已有的內容。
8. 依範本整份覆寫 thesis/02_progress.md，不要往下累加，控制在 40 行內。「最新交接」填剛建立的交接檔路徑。
   - 「外包中的工作」：保留所有尚未合併的子任務。逐一檢查 thesis/tasks/ 底下的任務，已經有 result.md 但還沒合併的，狀態改成「已完成待合併」。
   - 有「已完成待合併」的任務時，在「下次第一步」提醒先執行 /thesis:merge。

## 步驟 9：回報（5 行內）
改了哪些檔案，以及需要使用者確認的地方：標「推測」或「待確認」的內容、研究核心是否要更新。
