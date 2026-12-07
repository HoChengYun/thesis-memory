---
name: init
description: 使用時機：使用者輸入 /thesis:init，要在空白或新建的專案中建立論文長期協作的記憶架構。
argument-hint: "[論文題目或一句話描述（選填）]"
disable-model-invocation: true
---

# thesis:init：在新專案建立論文記憶架構

使用者在指令後面附的文字，當作論文題目或描述。專案根目錄指這個 session 的工作目錄。

開始前先讀兩份共用規格：
- 架構、要建立的檔案、共通規則：`${CLAUDE_PLUGIN_ROOT}/references/architecture.md`
- 各檔案範本：`${CLAUDE_PLUGIN_ROOT}/references/templates.md`

## 步驟 0：確認是新專案
- 專案根目錄已有 thesis/ 資料夾，或 CLAUDE.md 已有研究相關內容 → 停止，告訴使用者這是進行中的專案，建議改用 /thesis:recover。不要覆寫任何檔案。
- CLAUDE.md 不存在，或只有與研究無關的預設內容 → 繼續。原有的 CLAUDE.md 在步驟 2 先複製到 thesis/_archive/，再改寫。

## 步驟 1：訪談
用一則訊息一次問完下列問題，已經從指令附加文字得知的就跳過。告訴使用者可以回答「還不知道」。
1. 學位、系所、年級
2. 指導教授
3. 預計口試或畢業時間
4. 論文題目或一句話描述
5. 研究方法：質性／量化／混合／其他／未定
6. 引用格式：APA 7／其他／未定
7. 目前階段：找題目／文獻回顧／研究設計／資料收集／分析／寫作
8. 有沒有要放進來的資料：學校格式規定、計畫書、已讀文獻

等使用者回答後才進入步驟 2。

## 步驟 2：建立架構
依 architecture.md 的「建立架構時要建立的東西」建立檔案和資料夾，內容依 templates.md。

訪談答案放的位置：
| 問題 | 寫進 |
|---|---|
| 1–3 | CLAUDE.md 的「我」 |
| 4 | CLAUDE.md 的「論文一句話」，以及 01_research_core.md 的「研究問題」 |
| 5 | 01_research_core.md 的「研究方法概要」 |
| 6 | 06_style_guide.md 的「引用格式」 |
| 7 | 02_progress.md 的「目前狀態」（步驟 3） |

沒有答案的欄位寫「TODO：」，不要自己補內容。

另外：
- 03_decisions.md 依範本格式寫入第一條：日期用指令取得；決定是「採用 thesis 記憶架構」；理由是論文為長期協作，需要跨 session 延續；放棄的選項寫「無」；來源寫 /thesis:init。
- 使用者提供的文獻：每篇在 thesis/literature/ 建一份筆記，「查證狀態」先填「待查證」。
- 使用者提供的學校規定或計畫書：複製到 thesis/ 底下（規定放在 06_style_guide.md 旁，計畫書放 drafts/），並把重點摘進對應檔案。

## 步驟 3：寫第一份進度與交接
- 02_progress.md：「目前狀態」寫剛完成初始化與目前階段；「下次第一步」依目前階段給一個具體可動手的建議；「最新交接」指向下一項的檔案。
- thesis/sessions/YYYY-MM-DD-HHMM-init.md：依交接文件範本，記錄初始化建立了什麼、哪些 TODO 待補。時間用指令取得。

## 步驟 4：檢查
- CLAUDE.md 中的 @thesis/02_progress.md 是一般文字，不在 code block 或反引號裡。
- CLAUDE.md 在 200 行內。
- 沒有產生名為「作者年份_關鍵字.md」或「YYYY-MM-DD-HHMM.md」的範本檔。
- 專案不是 git repo → 問使用者要不要執行 git init 並做第一次 commit，同意才執行。

## 步驟 5：回報（5 行內）
建了哪些檔案、最重要的三個 TODO、下一步建議，並提醒 session 結束時執行 /thesis:handoff。
