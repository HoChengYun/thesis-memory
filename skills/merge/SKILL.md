---
name: merge
description: 使用時機：使用者輸入 /thesis:merge，要把其他 session 完成的論文子任務成果合併回目前的主 session。
argument-hint: "[任務資料夾名稱（選填）]"
disable-model-invocation: true
---

# thesis:merge：收回子任務成果

使用者在指令後面附的文字，當作要合併的任務資料夾名稱。

開始前先讀兩份共用規格，特別是 architecture.md 的「平行工作」一節：
- 架構與規則：`${CLAUDE_PLUGIN_ROOT}/references/architecture.md`
- 範本：`${CLAUDE_PLUGIN_ROOT}/references/templates.md`

## 步驟 0：確認可以合併
- thesis/02_progress.md 不存在 → 停止，告訴使用者先用 /thesis:init 或 /thesis:recover 建立架構。
- 目前的 session 是子任務 session → 停止，告訴使用者請回主 session 執行。

## 步驟 1：選定任務
- 使用者指定了任務資料夾 → 用那個。
- 沒有指定 → 列出 02_progress.md「外包中的工作」裡尚未合併的任務，以及 thesis/tasks/ 底下有 result.md、但「合併紀錄」還是空的任務，請使用者選一個。

## 步驟 2：找到回報單
- thesis/tasks/（任務）/result.md 存在 → 繼續步驟 3。
- 不存在，而專案是 git repo → 子任務可能在自己的 git worktree 工作。用 `git worktree list` 和 `git branch` 找出相關的分支，確認分支上有這個任務的 result.md。找到的話，告訴使用者分支名稱和 `git diff --stat` 列出的改動檔案，經使用者同意後才合併那個分支。
- 都找不到 → 告訴使用者任務可能還沒完成，或回報單不在預期位置，然後停止。

## 步驟 3：檢查範圍
對照 brief.md 的「可以寫入的位置」，確認子任務沒有改到範圍外的檔案：
- git repo：用 git diff 或 git log 檢查子任務的改動。
- 不是 git repo：比對共用檔案的最後修改時間和派工時間，派工後被改過的共用檔案列出來。

範圍外的改動列給使用者，由使用者決定保留或還原。

## 步驟 4：逐條確認
把回報單整理成三類給使用者，等使用者回答後才寫入任何共用檔案：
1. 產出：每個檔案的路徑與一句話摘要，以及完成條件是否達成。
2. 建議的決策：逐條列出，請使用者對每一條回答「採用」、「修改後採用」或「不採用」。
3. 待確認問題：請使用者回答，或決定留待之後處理。

## 步驟 5：寫回共用檔案
依使用者的回答：
- 採用或修改後採用的決策 → 追加到 03_decisions.md，來源寫「子任務 （任務資料夾）」。
- 使用者明確否決、並說明理由的建議 → 以「決定不採用（建議內容）」追加到 03_decisions.md，避免之後重提。
- 指導教授相關內容 → 追加到 04_advisor_feedback.md，保留原話。
- 新術語 → 加到 05_glossary.md。
- 留在任務資料夾、但應該放進架構裡的產出（例如文獻筆記）→ 移到對應位置，例如 thesis/literature/。
- 影響研究問題、範圍或貢獻的內容 → 不直接改 01_research_core.md，提出來問使用者。
- 02_progress.md：把這個任務從「外包中的工作」移除，並在「目前狀態」反映合併後的進展。只改這兩段。
- result.md 的「合併紀錄」：寫上合併時間、採用和不採用了哪些建議、產出移到了哪裡。
- brief.md 的「狀態」改為「已合併」。

## 步驟 6：回報（5 行內）
合併了什麼、寫進了哪些檔案、還有哪些待確認問題，以及「外包中的工作」裡還剩幾個任務。
