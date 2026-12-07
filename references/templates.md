# 檔案範本

建立檔案時依照以下範本。使用者提供的內容填進對應位置，沒有的寫「TODO：」。哪些檔案在建立架構時產生、哪些只是格式，見 architecture.md 的「建立架構時要建立的東西」。

## CLAUDE.md

```markdown
# 論文協作

## 我
- 學位／系所／年級：
- 指導教授：
- 預計口試：

## 論文一句話
（暫定題目或一句話描述）

## 目前進度
@thesis/02_progress.md

## 檔案地圖（需要時再讀）
- 研究問題與範圍 → thesis/01_research_core.md
- 過去的決定（提建議前先看）→ thesis/03_decisions.md
- 指導教授意見 → thesis/04_advisor_feedback.md
- 術語 → thesis/05_glossary.md
- 寫作格式 → thesis/06_style_guide.md
- 文獻 → 先讀 thesis/literature/_synthesis.md，再看個別筆記
- 研究方法 → thesis/methods/；草稿 → thesis/drafts/
- 過去的交接 → thesis/sessions/

## 記憶分工
- 研究內容、進度、決策一律寫進 thesis/，不寫進 auto memory。
- auto memory 只記我對協作方式的偏好和糾正。
- session 結束時我會執行 /thesis:handoff。

## 協作規則
- 不可以編造文獻。引用只能來自我提供的資料，無法確認的標「待查證」。
- 用繁體中文，術語第一次出現時附上英文。
- 建議跟 03_decisions.md 裡已否決的選項衝突時，先指出來。
- 挑戰我的論點，不要只是附和。
```

寫進 CLAUDE.md 時去掉外層的 code block，`@thesis/02_progress.md` 要是一般文字。

## thesis/01_research_core.md

```markdown
# 研究核心
## 研究背景與動機
## 研究問題
## 研究目的／假設
## 研究方法概要
（方法類型與理由；細節放 thesis/methods/）
## 研究範圍與限制
## 預期貢獻
```

## thesis/02_progress.md

整份覆寫，40 行內。

```markdown
# 目前進度（更新：YYYY-MM-DD HH:MM）
## 目前狀態
（3–5 行）
## 下次第一步
（具體到可以直接動手）
## 進行中的工作
（檔案路徑＋停在哪一步）
## 卡住／待確認
## 最新交接
thesis/sessions/（檔名）
```

## thesis/03_decisions.md

```markdown
# 決策紀錄
只往下追加，不修改舊條目。推翻舊決定時新增一條，並註明推翻的是哪一條。

## YYYY-MM-DD｜（決定）
- 理由：
- 放棄的選項：
- 來源：（自己／指導教授 meeting／文獻／…）
```

## thesis/04_advisor_feedback.md

```markdown
# 指導教授意見
只往下追加。

## YYYY-MM-DD｜（meeting／email／口頭）
- 原話：
- 我的回應或處理方式：
- 狀態：待處理／已處理
```

## thesis/05_glossary.md

```markdown
# 術語表
| 中文 | English | 本研究的定義 | 來源 |
|---|---|---|---|
```

## thesis/06_style_guide.md

```markdown
# 寫作與格式
## 引用格式
## 學校格式規定（附檔案路徑）
## 用詞與語氣
## 章節結構
```

## thesis/literature/_synthesis.md

```markdown
# 文獻地圖
## 研究脈絡與學派
## 各派主要論點與代表文獻
## 研究缺口
## 本研究的定位
```

## thesis/literature/作者年份_關鍵字.md（文獻筆記，有文獻時才建立）

```markdown
# 作者（年份）標題
- 書目資訊：
- 查證狀態：已核對原文／待查證
- 研究問題：
- 方法：
- 主要發現：
- 與本研究的關係：
- 可引用段落與頁碼：
```

## thesis/sessions/YYYY-MM-DD-HHMM.md（交接文件，交接時才建立）

```markdown
# 交接：YYYY-MM-DD HH:MM
> 本文件在撰寫當下正確，之後檔案可能被手動修改過，動手前先確認相關檔案的現況。

## 這次做了什麼
## 為什麼這樣做
## 試過但放棄的方向
## 下一個 session 的焦點
## 建議使用的 skills
（沒有就寫「無」）
## 相關檔案
（用路徑引用研究核心、決策、指導教授意見、草稿、文獻筆記，不重複其中內容）
```
