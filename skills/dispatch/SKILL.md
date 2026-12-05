---
name: dispatch
description: 使用時機：使用者輸入 /thesis:dispatch，要把目前論文工作的一部分分派給另一個 session 平行處理。
argument-hint: "[任務描述]"
disable-model-invocation: true
---

# thesis:dispatch：把子任務派給另一個 session

使用者在指令後面附的文字，當作任務描述。

開始前先讀兩份共用規格，特別是 architecture.md 的「平行工作」一節：
- 架構與規則：`${CLAUDE_PLUGIN_ROOT}/references/architecture.md`
- 派工單範本：`${CLAUDE_PLUGIN_ROOT}/references/templates.md` 的 brief.md

## 步驟 0：確認可以派工
- thesis/02_progress.md 不存在 → 停止，告訴使用者先用 /thesis:init 或 /thesis:recover 建立架構。
- 目前的 session 本身是子任務 session（正在依照 thesis/tasks/ 底下的派工單工作）→ 停止，告訴使用者子任務不再往下派工，請回主 session 執行。
- thesis/tasks/ 不存在就建立；02_progress.md 沒有「外包中的工作」段落就補上（放在「最新交接」之前）。

## 步驟 1：判斷要不要另開 session
任務範圍明確、不需要跟使用者討論、產出不大（例如整理幾篇文獻筆記、檢查引用格式）→ 告訴使用者這種任務用 `/subtask` 比較省事，結果會自動回到目前對話，問要不要改用。使用者選擇繼續派工才往下做。

## 步驟 2：釐清任務
依任務描述和目前對話，填出派工單的每一欄。以下任何一項不清楚，就用一則訊息一次問完：
- 產出是什麼、放在哪個路徑
- 除了任務資料夾以外，子任務還可以寫入哪些位置（預設只有任務資料夾）
- 怎樣算完成

## 步驟 3：檢查衝突
讀 02_progress.md 的「外包中的工作」和其他進行中任務的 brief.md。新任務「可以寫入的位置」如果跟進行中的任務重疊，或跟主 session 目前正在改的檔案重疊 → 告訴使用者哪裡重疊，調整範圍後再繼續。

## 步驟 4：寫派工單
建立 thesis/tasks/YYYYMMDD-（簡短英文名稱，小寫加連字號）/brief.md，依範本填寫。
- 「背景」一欄：子任務 session 看不到這段對話。把對話中和任務有關、但還沒寫進任何檔案的內容摘要寫進去；已經在檔案裡的用路徑引用。
- 「要先讀的檔案」：列出完成任務真正需要的檔案，不要整個 thesis/ 都列。
- 「完成後」一節和回報單格式照範本保留，不要刪。

## 步驟 5：登記到進度
在 02_progress.md 的「外包中的工作」新增一行：任務資料夾｜目標｜狀態：進行中｜派工時間。只改這一段，不動 progress 的其他內容。

## 步驟 6：給使用者開工指令
用 code block 給出可以直接貼上的開工指令：

```
讀 thesis/tasks/（任務資料夾）/brief.md，照著做。你是子任務 session：只寫派工單允許的位置，完成後依派工單最後的格式寫 result.md，不要執行 /thesis:handoff。
```

並用兩三行說明兩種開工方式：
- 在專案資料夾開一個新的 Claude Code session，貼上這行。脈絡最乾淨，子任務只看得到 CLAUDE.md 和派工單。
- 在這裡輸入 `/fork` 加上這行。子任務會帶著目前整段對話開始，主 session 可以繼續工作。

最後提醒：子任務完成後，回到主 session 執行 /thesis:merge。
