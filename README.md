# Thesis Memory：論文長期協作的記憶系統

讓 Claude 在每個 session 之間記得你的論文進度、做過的決定和指導教授的意見。專為 [Claude Code](https://code.claude.com) 設計。

> A Claude Code plugin that gives long-running thesis work a persistent memory: a fixed file structure, session handoffs, and a dispatch/merge workflow for parallel sessions. Templates and prompts are written in Traditional Chinese.

## 安裝

在終端機執行：

```bash
claude plugin marketplace add HoChengYun/thesis-memory
claude plugin install thesis@thesis-memory
```

在終端機裝好後，同一台電腦上的 Claude Code 桌面版和 VS Code 也會一起生效。

或在 Claude Code 的 session 裡依序輸入：

```
/plugin marketplace add HoChengYun/thesis-memory
/plugin install thesis@thesis-memory
```

第二行會打開 plugin 的詳細資訊，選擇安裝範圍（建議選「Install for you」）後就會安裝。

### 用 Claude 桌面版或 claude.ai 安裝

1. 打開 **Customize（自訂）> Plugins（外掛程式）**。
2. 選 **Add > Add marketplace**，輸入 `HoChengYun/thesis-memory`。
3. 在列表中找到 Thesis Memory，按 **Add**。

這樣會存到你的帳號，Claude Code 下次啟動時也會自動同步。想自動收到新版本，可以在這個 marketplace 開啟 **Sync automatically**。

裝好後輸入 `/thesis`，看到 `/thesis:init` 等指令就代表可以用了。

### 更新

```bash
claude plugin update thesis@thesis-memory
```

也可以在 `/plugin` 面板替這個 marketplace 開啟自動更新。

## 指令

| 指令 | 什麼時候用 |
|---|---|
| `/thesis:init` | 空白的新專案，要建立記憶架構。會先問你幾個背景問題。 |
| `/thesis:recover` | 已經在進行的專案，要整理進記憶架構。先交盤點報告、等你確認後才搬檔。 |
| `/thesis:handoff` | 每次 session 結束前交接進度。可以在後面加上下次要做什麼。 |
| `/thesis:dispatch` | 把一部分工作派給另一個 session 平行處理。會寫好派工單，並給你一行開工指令。 |
| `/thesis:merge` | 子任務做完後，在主 session 收回成果。建議的決策會逐條問你。 |

所有指令都只會在你輸入時執行，Claude 不會自己觸發。

## 建立的架構

```
CLAUDE.md                入口檔，每個 session 自動載入（會匯入 02_progress.md）
thesis/
├── 01_research_core.md  研究核心
├── 02_progress.md       目前進度（每次交接覆寫）
├── 03_decisions.md      決策紀錄
├── 04_advisor_feedback.md 指導教授意見
├── 05_glossary.md       術語表
├── 06_style_guide.md    寫作與格式
├── literature/          文獻地圖與閱讀筆記
├── methods/             研究方法
├── drafts/              草稿
├── sessions/            交接文件
├── tasks/               派給其他 session 的子任務（派工單＋回報單）
└── _archive/            舊檔備份
```

## 每次的流程

1. 開 session：進度會隨 CLAUDE.md 自動載入，直接開始工作。
2. 結束前：`/thesis:handoff 下次要做什麼`。
3. 用 `/clear` 或開新 session，回到第 1 步。

## 平行工作

範圍明確、不需要討論的小工作（例如整理幾篇文獻筆記），直接用 Claude Code 內建的 `/subtask`，結果會自動回到目前對話。

需要討論或比較長的工作：

1. 主 session：`/thesis:dispatch 任務描述`，拿到一行開工指令。
2. 開新的 session 貼上那行，或在主 session 輸入 `/fork` 加上那行。
3. 子任務 session 做完會寫回報單（result.md），不會跑 handoff。
4. 回到主 session：`/thesis:merge`。

規則：只有主 session 能改共用檔案（CLAUDE.md、01–06、文獻地圖）。子任務只寫自己的任務資料夾和派工單允許的位置；它想做的決定會寫成「建議」，等你在 merge 時確認。

## 要修改架構時

架構和範本只放在 `references/architecture.md` 和 `references/templates.md`，所有指令都讀這兩份。改這兩份就好。

## 建議設定

Claude Code 預設 30 天後刪除對話紀錄。論文是長期工作，可以在 `~/.claude/settings.json` 加上：

```json
{ "cleanupPeriodDays": 365 }
```

## 授權

[MIT](LICENSE)
