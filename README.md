<p align="center">
  <img src="assets/banner.png" alt="Thesis Memory：Claude Code plugin" width="480">
</p>

# Thesis Memory：論文長期協作的記憶系統

讓 Claude 在每個 session 之間記得你的論文進度、做過的決定和指導教授的意見。專為 [Claude Code](https://code.claude.com) 設計。

> A Claude Code plugin that gives long-running thesis work a persistent memory: a fixed file structure, a migration path for existing projects, and session handoffs. Templates and prompts are written in Traditional Chinese.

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

### 確認安裝成功

在 Claude Code 輸入 `/thesis`，看到 `/thesis:init`、`/thesis:recover`、`/thesis:handoff` 就代表可以用了。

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
└── _archive/            舊檔備份
```

## 每次的流程

1. 開 session：進度會隨 CLAUDE.md 自動載入，直接開始工作。
2. 結束前：`/thesis:handoff 下次要做什麼`。
3. 用 `/clear` 或開新 session，回到第 1 步。

## 要修改架構時

架構和範本只放在 `references/architecture.md` 和 `references/templates.md`，所有指令都讀這兩份。改這兩份就好。

## 建議設定

Claude Code 預設 30 天後刪除對話紀錄。論文是長期工作，可以在 `~/.claude/settings.json` 加上：

```json
{ "cleanupPeriodDays": 365 }
```

## 版本紀錄

- **0.3.1**：拿掉檢查檔案變動和取得時間的具體做法，交給 Claude 自行判斷。
- **0.3.0**：移除 `/thesis:dispatch` 和 `/thesis:merge`。handoff 只記錄使用者明確同意的決定。recover 補上「只檢查缺漏」的流程。
- **0.2.0**：第一個公開版本。

## 授權

[MIT](LICENSE)
