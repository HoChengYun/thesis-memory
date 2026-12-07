---
name: recover
description: 使用時機：使用者輸入 /thesis:recover，要把已經在進行的論文專案（已有 CLAUDE.md、MEMORY.md、筆記或草稿）整理成 thesis 記憶架構。
disable-model-invocation: true
---

# thesis:recover：把進行中的專案整理成論文記憶架構

分成三個階段。第一階段只讀不寫，結束時一定要停下來等使用者確認。

開始前先讀兩份共用規格：
- 架構、要建立的檔案、共通規則：`${CLAUDE_PLUGIN_ROOT}/references/architecture.md`
- 各檔案範本：`${CLAUDE_PLUGIN_ROOT}/references/templates.md`

## 步驟 0：確認適用
- 專案裡沒有任何研究相關內容 → 停止，建議改用 /thesis:init。
- 專案已經有這套架構（thesis/02_progress.md 存在，而且 CLAUDE.md 有 @thesis/02_progress.md）→ 告訴使用者，問要「只檢查缺漏」還是「重新整理」。
  - 只檢查缺漏：對照 architecture.md 和 templates.md，列出缺少的檔案、資料夾和段落，以及超過長度上限的 CLAUDE.md 或 02_progress.md。列完停下來，使用者同意後只補缺的部分，不搬動既有內容。到此結束，不進入下面的階段。
  - 重新整理：照下面三個階段進行。

## 第一階段：盤點（只讀，不改任何檔案）

讀下列來源，存在的才讀。使用者說他看到哪些檔案只是線索，不代表只有那些，每一類都要自己去找。

**A. 專案資料夾內（直接讀）**
- 所有檔案，包括各層子資料夾裡的 CLAUDE.md（略過 .git、node_modules 這類資料夾的內容）。PDF、資料檔、圖片等大型檔案只記錄路徑和用途，不必讀完內容。
- CLAUDE.md、CLAUDE.local.md、AGENTS.md、.claude/rules/
- 其他 AI 工具的指示檔：GEMINI.md、.cursor/rules/、.cursorrules、.github/copilot-instructions.md
- .claude/commands/、.claude/skills/、.claude/agents/：之前建立的自訂指令與子代理，裡面常寫著工作流程和慣例
- .claude/agent-memory/：子代理自己的記憶，每個子代理一個 MEMORY.md
- git 紀錄：專案是 git repo 的話，看 git log。commit 訊息常記錄了做了什麼、什麼時候改了方向。

**B. 家目錄裡的 Claude Code 資料（直接讀，只取和這個專案有關的）**
- 自動記憶：~/.claude/projects/（專案資料夾）/memory/。專案資料夾的名稱由專案路徑轉換而來，可以列出 ~/.claude/projects/ 找到對應的那一個。MEMORY.md 是索引，同資料夾的其他 .md 是個別記憶，也要讀。
- 全域指示：~/.claude/CLAUDE.md、~/.claude/rules/。這些套用到所有專案，不搬動、不修改；裡面有論文相關內容的話，列進對照表並標「建議移到專案，由使用者決定」。
- 全域子代理記憶：~/.claude/agent-memory/
- plan mode 的計畫檔：~/.claude/plans/，找跟這個專案有關的。
- 舊的交接文件：專案裡的交接類檔案，以及系統暫存資料夾（$TMPDIR 或 /tmp；Windows 為 %TEMP%）裡和這個專案有關的交接文件。
- Claude 的暫存草稿：/tmp/claude-（uid）/（專案）/（session）/scratchpad/（macOS 為 /private/tmp/claude-（uid）/…；Windows 為 %TEMP%\claude\…\scratchpad\）。

**C. 對話紀錄（先問使用者，同意才讀）**
- 過去的 session 紀錄：~/.claude/projects/（專案資料夾）/*.jsonl，以及各 session 底下的 subagents/ 資料夾
- 使用者輸入過的指令歷史：~/.claude/history.jsonl，只取專案路徑是這個專案的那幾行

這些檔案很大，先用關鍵字搜尋（例如：決定、改成、不要、教授、老師、meeting），找到相關段落再讀，不要整份讀。只擷取決策、指導教授意見和研究方向的改變。

**D. 電腦以外的地方（問使用者）**
在盤點報告的「待補問題」裡問：有沒有在其他地方討論或記錄過論文，例如 claude.ai 的對話或 Project、其他 AI 工具、Notion、Google Drive、Zotero 等文獻管理工具、紙本筆記。有的話，請使用者提供匯出檔或貼上重點。

注意：.jsonl 對話紀錄和 plans/ 預設 30 天後會被 Claude Code 自動刪除，暫存資料夾重開機也可能被清掉，所以這些來源可能不完整。在來源清單中註明找到的最早日期。

### 盤點報告
固定包含以下五部分：
1. 來源清單：每個來源的路徑、最後修改時間、一句話說明內容。也列出查過但沒有找到東西的位置。
2. 對照表：每一份內容 → 新架構中的位置。CLAUDE.md 和 MEMORY.md 要細到段落或條目。標「不保留」的寫原因。
3. 衝突清單：不同來源說法不一致之處，列出各方說法和時間，請使用者裁決。
4. 決策草稿：03_decisions.md 的條目，每條附上依據的來源路徑。沒有直接依據的標「推測，待確認」。
5. 待補問題：新架構中資訊不足的檔案，寫成問題。

報告完停下來。使用者確認對照表、裁決衝突、回答問題後，才進入第二階段。

## 第二階段：搬遷（使用者確認後才開始）
1. 專案是 git repo 且有未提交的變更 → 先問使用者要不要 commit，作為重整前的存檔點。
2. 備份：把會被改寫、取代或移動的檔案，複製到 thesis/_archive/YYYY-MM-DD/，保留原本的相對路徑。日期用指令取得。
3. 依 architecture.md 的「建立架構時要建立的東西」建立檔案和資料夾，內容依 templates.md。
4. 依確認過的對照表搬入內容。使用者和指導教授的原話保留原文；摘要時註明出處檔案。
5. 依範本改寫 CLAUDE.md。舊 CLAUDE.md 裡仍然適用的協作規則，併入「協作規則」段落。
6. 自動記憶：要搬走的條目，原文先備份到 thesis/_archive/YYYY-MM-DD/memory_backup.md，搬進 thesis/ 後從自動記憶刪除，並更新 MEMORY.md 索引；協作偏好保留。MEMORY.md 如果是專案裡的一般檔案，內容搬完後移到 thesis/_archive/YYYY-MM-DD/。
7. 專案裡的舊交接檔移到 thesis/sessions/，檔名改為 YYYY-MM-DD-HHMM-legacy.md。暫存資料夾、scratchpad、~/.claude/plans/ 和全域設定裡的檔案只複製或擷取，不刪除、不修改。從 B、C 類來源擷取的內容，搬進新架構時註明來源路徑。
8. 依範本寫 02_progress.md，反映目前真實狀態。
9. 依交接文件範本建立 thesis/sessions/YYYY-MM-DD-HHMM-recover.md，記錄這次重整做了什麼。
10. 03_decisions.md 依範本格式追加一條：決定是「改用 thesis 記憶架構」；理由是把分散的記憶集中、方便跨 session 延續；放棄的選項寫「維持原本的檔案配置」；來源寫 /thesis:recover。

缺資訊的地方寫「TODO：」佔位。

## 第三階段：驗證
- 逐項核對第一階段確認過的對照表，每一項都要在新位置找得到。找不到的列出來。
- CLAUDE.md 在 200 行內，@thesis/02_progress.md 是一般文字，不在 code block 或反引號裡。
- 沒有產生名為「作者年份_關鍵字.md」或「YYYY-MM-DD-HHMM.md」的範本檔。

## 回報
- 建立或修改了哪些檔案
- 驗證結果：有沒有遺漏
- 最重要的三個 TODO
- 提醒 session 結束時執行 /thesis:handoff
