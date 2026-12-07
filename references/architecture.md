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
    └── _archive/              被取代的舊檔備份
```

## 建立架構時要建立的東西

- 檔案：CLAUDE.md、thesis/01_research_core.md 到 06_style_guide.md、thesis/literature/_synthesis.md，各依 templates.md 的範本。
- 空資料夾：thesis/methods/、drafts/、sessions/、_archive/。每個空資料夾放一個空的 `.gitkeep`，git 才會保留資料夾。
- templates.md 裡的「文獻筆記」和「交接文件」只是格式，不在建立架構時產生。有文獻時才建立筆記，檔名換成實際內容（例如 `Chen2023_burnout.md`）；交接文件在交接時才建立。不要建立名為「作者年份_關鍵字.md」或「YYYY-MM-DD-HHMM.md」的檔案。

## 記憶分工：每種資訊只放一個地方

| 位置 | 放什麼 | 怎麼更新 |
|---|---|---|
| CLAUDE.md | 背景、檔案地圖、協作規則 | 很少改，200 行內 |
| auto memory（MEMORY.md） | 只放使用者對協作方式的偏好與糾正 | Claude 自動寫 |
| thesis/02_progress.md | 現在做到哪、下次第一步 | 每次交接整份覆寫 |
| thesis/03_decisions.md、04_advisor_feedback.md | 決定與理由、指導教授意見 | 只往下追加 |
| thesis/sessions/ | 每次 session 的交接文件 | 每次新增一檔 |
| thesis/ 其他檔案 | 研究內容 | 依需要更新 |

## CLAUDE.md 的匯入規則

- CLAUDE.md 用 `@thesis/02_progress.md` 匯入進度，讓每個 session 開始時自動載入。
- 這一行在 CLAUDE.md 裡必須是一般文字，不能放在 code block 或反引號裡，否則不會匯入。
- 只有 02_progress.md 用 @ 匯入。其他檔案只寫路徑、不加 @，因為匯入的檔案每次都會整份載入、佔用 context。
- CLAUDE.md 控制在 200 行內。

## 共通規則

- 不可以編造內容或文獻。不知道的寫「TODO：」，無法確認的引用標「待查證」。
- 研究參與者的可識別個資一律用代號；API key、密碼等敏感資訊不寫進任何檔案。
- 研究內容、進度、決策不寫進 auto memory。
- 需要日期或時間（檔名、進度更新時間、決策日期）時，先用指令取得本機時間，不要猜：macOS／Linux 用 `date "+%Y-%m-%d %H:%M"`，Windows PowerShell 用 `Get-Date -Format "yyyy-MM-dd HH:mm"`。
