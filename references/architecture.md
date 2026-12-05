# 論文記憶架構規格

這份規格由 thesis plugin 的所有指令共用。要改架構，只改這份和 templates.md。

## 資料夾結構

```
專案根目錄/
├── CLAUDE.md                  入口檔，每個 session 自動載入
└── thesis/
    ├── 01_research_core.md    研究核心（穩定，很少改）
    ├── 02_progress.md         目前進度（每次交接整份覆寫，40 行內）
    ├── 03_decisions.md        決策紀錄（只追加）
    ├── 04_advisor_feedback.md 指導教授意見（只追加）
    ├── 05_glossary.md         術語表
    ├── 06_style_guide.md      寫作與格式規定
    ├── literature/
    │   ├── _synthesis.md      文獻地圖
    │   └── 作者年份_關鍵字.md   一篇一檔的閱讀筆記
    ├── methods/               研究設計、工具、分析流程
    ├── drafts/                各章草稿
    ├── sessions/              交接文件 YYYY-MM-DD-HHMM.md
    ├── tasks/                 分派給其他 session 的子任務
    │   └── YYYYMMDD-名稱/
    │       ├── brief.md       派工單（主 session 寫）
    │       └── result.md      回報單（子任務 session 寫）
    └── _archive/              被取代的舊檔備份
```

## 記憶分工：每種資訊只放一個地方

| 位置 | 放什麼 | 怎麼更新 |
|---|---|---|
| CLAUDE.md | 背景、檔案地圖、協作規則 | 很少改，200 行內 |
| auto memory（MEMORY.md） | 只放使用者對協作方式的偏好與糾正 | Claude 自動寫 |
| thesis/02_progress.md | 現在做到哪、下次第一步 | 每次交接整份覆寫 |
| thesis/03_decisions.md、04_advisor_feedback.md | 決定與理由、指導教授意見 | 只往下追加 |
| thesis/sessions/ | 每次 session 的交接文件 | 每次新增一檔 |
| thesis/tasks/ | 子任務的派工單與回報單 | 每個子任務一個資料夾 |
| thesis/ 其他檔案 | 研究內容 | 依需要更新 |

## 平行工作：主 session 與子任務 session

- **主 session**：使用者平常工作的 session。只有主 session 能寫共用檔案。
- **子任務 session**：依照 thesis/tasks/ 底下某份派工單（brief.md）工作的 session，由 /thesis:dispatch 產生的開工指令啟動。
- **共用檔案**：CLAUDE.md、thesis/01–06 各檔、thesis/literature/_synthesis.md。
- 子任務 session 只能寫自己的任務資料夾，以及派工單「可以寫入的位置」列出的地方；不寫決策紀錄，有需要決定的事寫成回報單裡的「建議的決策」；不執行 /thesis:handoff，完成時改寫 result.md。
- 子任務成果由主 session 用 /thesis:merge 收回，建議的決策經使用者逐條確認後才寫進 03_decisions.md。
- 02_progress.md 的「外包中的工作」記錄所有尚未合併的子任務，讓交接到下一個 session 時不會遺漏。
- 專案是 git repo 時，背景 session 和 /fork 出去的副本可能在自己的 git worktree 裡改檔案，成果要合併分支才會回到主資料夾；/thesis:merge 會處理這種情況。

## CLAUDE.md 的匯入規則

- CLAUDE.md 用 `@thesis/02_progress.md` 匯入進度，讓每個 session 開始時自動載入。
- 這一行在 CLAUDE.md 裡必須是一般文字，不能放在 code block 或反引號裡，否則不會匯入。
- 只有 02_progress.md 用 @ 匯入。其他檔案只寫路徑、不加 @，因為匯入的檔案每次都會整份載入、佔用 context。
- CLAUDE.md 控制在 200 行內。

## 共通規則

- 不可以編造內容或文獻。不知道的寫「TODO：」，無法確認的引用標「待查證」。
- 研究參與者的可識別個資一律用代號；API key、密碼等敏感資訊不寫進任何檔案。
- 研究內容、進度、決策不寫進 auto memory。
