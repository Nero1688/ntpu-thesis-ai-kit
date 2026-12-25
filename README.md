# 北大企管論文 AI 工具包（ntpu-thesis-ai-kit）

一套裝進 Claude Code 或 Codex 的論文技能包：13 支論文技能，加 1 支帶路的導覽技能 thesis-kit-guide。從選題、建文獻、讀文獻、研究方法與分析，到完成論文與口試，你用平常說話的方式講卡在哪裡，它告訴你該用哪一支。AI 不代寫論文，文獻與數字仍要你自己回原文核對。

**適合誰**：正在寫論文的國立臺北大學企業管理學系 eMBA 碩士生與博士生。不需要會寫程式。

**事前準備**：已安裝 Claude Code 或 Codex（見下方「需要什麼」）。

## 三步裝好

1. **下載**：在本頁按綠色的「Code」按鈕，再按「Download ZIP」，解壓縮（資料夾名稱可能多出 -main，不影響使用）。
2. **安裝**（Windows）：打開解壓縮後、看得到 `install` 與 `skills` 的那一層資料夾，在空白處按右鍵選「在終端機中開啟」，貼上第一行試跑（只列出會做什麼，不改任何檔案），確認無誤再貼第二行。

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\install\install_windows.ps1 -DryRun
   powershell -ExecutionPolicy Bypass -File .\install\install_windows.ps1
   ```

   macOS 沒有安裝腳本，請照 [手動安裝說明](install/手動安裝說明.md) 貼上指令。
3. **重開**：完全關閉並重新開啟 Claude Code 或 Codex。

## 裝完先打哪一句

```text
請用 thesis-kit-guide 帶我開始
```

也可以直接說狀況，例如「我文獻太亂」「口試前想被問一輪」。

---

安裝腳本會把技能複製到 `%USERPROFILE%\.claude\skills`（Claude Code）與 `%USERPROFILE%\.agents\skills`（Codex）。如果已有同名技能，舊版會移到旁邊的 `skills-backup` 資料夾（名稱加上日期），不會直接覆蓋；要換回舊版，先把 `skills` 裡的新版資料夾移走，再把備份搬回 `skills`，並把名稱後面的 `.bak-日期`（可能還帶 `-2` 之類的序號）整段刪掉。用 v1.4（含）以前的腳本重複安裝過的人，`skills` 資料夾裡可能留有名稱含 `.bak-` 的資料夾，請搬出去或刪除，避免同名技能重複。腳本不改系統設定、不下載任何東西。

版本：v1.5（2026-12-25）

本包為 115 年 12 月 4 日（2026-12-04）國立臺北大學企業管理學系 eMBA 課程製作，課後可繼續使用。

課堂提示卡：[課堂資料/課堂提示卡.md](課堂資料/課堂提示卡.md)（可直接複製；另有 [PDF 版](課堂資料/課堂提示卡.pdf)）。第一部分是課堂投影片上要複製的指令與提示，第二部分是寫論文與投稿最常用的十個指令，第三部分是七個完整任務指令（設定記憶與多台電腦同步、論文查證與排版、專題擴寫、簡報、交接、補技能與資安掃描、做自己的技能）。

## 需要什麼

- 用 Claude Code：需要 Claude 的付費方案（Pro、Max、Ultra、Team 或 Enterprise）或 Anthropic Console 帳號，免費方案不含 Claude Code。安裝方式見官方頁面 https://code.claude.com/docs/en/setup 。
- 用 Codex：需要可使用 Codex 的 ChatGPT 帳號，方案與額度以官方說明為準。技能資料夾格式相同，安裝腳本會同時處理兩邊。
- Windows 使用內建的 PowerShell 5.1 即可，不需要系統管理員權限。
- Python 3 與少數套件（只有部分技能的腳本需要，依各技能 SKILL.md 與 scripts 內說明整理如下）：

| 技能 | 需要的套件（pip install） | 用在哪裡 |
|---|---|---|
| literature-matrix-builder | requests、openpyxl、pypdf | 查 CrossRef、產生 Excel 矩陣、從 PDF 抽 DOI |
| bilingual-paper-reader | pypdf | 讀英文 PDF |
| research-framework-figure | python-pptx（匯出 SVG 不需要） | 匯出可編輯的 PPTX 架構圖、清點圖中元素 |
| survey-research-architect | statsmodels（連帶 scipy、numpy、pandas） | 樣本數與檢定力計算 |
| journal-submission-scout | requests | 查期刊指標（上網） |
| thesis-consistency-audit | python-docx | 對論文 .docx 做機械對帳與雙盲匿名稽核 |
| academic-deck-animator | 原生 PPTX 引擎要 python-pptx；HTML 引擎只用標準庫，不需套件 | 產出含動畫的口試與研討會簡報 |

  沒有 Python 也能用的部分：research-method-selector、citation-verifier、academic-journal-polisher、defense-qa-coach、interview-method-designer 與 thesis-kit-guide 沒有腳本，直接對話即可；其餘技能的對話與檢查流程照常可用，只有上表的腳本功能要等 Python 備好。r-spss-syntax-architect 產出的是 R 或 SPSS 語法，要跑它們需另有 R 或 SPSS。Claude Code 可在你同意後代為安裝 Python 套件（這項做法尚未在全新的 Windows 帳號上驗證）；課前沒裝好，也可以在課堂上看講者示範。

## 14 支技能一覽（13 支論文技能加 1 支導覽）

不用背技能名稱，直接跟它說你卡在哪裡，例如「我文獻太亂」「口試前想被電一下」，thesis-kit-guide 會判斷該用哪一支、照什麼順序，每支做完再告訴你下一棒。

| 技能 | 一句話用途 | 論文階段 |
|---|---|---|
| thesis-kit-guide | 大腦：聽懂你的需求，自動指到對的技能並排出順序 | 任何階段 |
| research-method-selector | 判斷題目適合量化、質化、實驗或混合，排出技能呼叫順序 | 1 選題與方法 |
| literature-matrix-builder | 把 PDF 建成文獻資料夾與比較矩陣，建檔時查撤稿 | 2 建文獻與查證 |
| citation-verifier | 內文與參考文獻雙向對帳、APA 7 診斷、標出疑似假文獻 | 2 建文獻與查證 |
| bilingual-paper-reader | 英文論文逐段中英對照精讀，標出論點與限制 | 3 讀文獻 |
| research-framework-figure | 把假說畫成研究架構圖（中介、調節等） | 4 研究方法與分析 |
| survey-research-architect | 問卷設計、抽樣與樣本數、共同方法變異 | 4 研究方法與分析 |
| interview-method-designer | 訪談大綱、抽樣、知情同意，適合個案與質化 | 4 研究方法與分析 |
| r-spss-syntax-architect | 把假說轉成 R 或 SPSS 語法，附資料檢查與註解 | 4 研究方法與分析 |
| academic-journal-polisher | 中文論文潤飾，對齊臺灣學術文風、去除 AI 腔 | 5 完成論文與口試 |
| thesis-consistency-audit | 全文數字、表格、樣本數、引用的一致性稽核 | 5 完成論文與口試 |
| defense-qa-coach | 預測口試提問、擬答框架、模擬答辯 | 5 完成論文與口試 |
| academic-deck-animator | 口試與研討會簡報，可產出含動畫的原生 PPTX 或 HTML 簡報 | 5 完成論文與口試 |
| journal-submission-scout | 選刊與掠奪性期刊篩查 | 5 完成論文與口試 |

## 論文專案範本

`project-template/` 內有 CLAUDE.md 與 AGENTS.md（內容相同，Claude Code 讀前者，Codex 讀後者）、AI使用紀錄.md、六個資料夾（`01_文獻` 到 `06_口試`）與 .gitignore。開新論文時整個複製過去，先把 CLAUDE.md 中〔 〕的地方填好，AI 助理就會讀到論文守則。

## 第一次使用的三句提示

1. 「請用 thesis-kit-guide 帶我開始，我是 eMBA 碩士生，題目還沒定。」
2. 「請用 research-method-selector 幫我判斷這個題目適合量化還是質化：[貼上一句話題目]」
3. 「請用 citation-verifier 檢查我的內文引用與參考文獻清單是否對得上。」

## 倫理聲明

- **你負責**：論文是你的，AI 是教練與編輯，內容對錯由你承擔。
- **你查證**：AI 給的文獻、數字、規定，一律自己回原文與原始資料核對；查不到就是查不到。
- **你揭露**：用了 AI 就依系所與期刊的規定揭露，並記到 AI使用紀錄.md。
- AI 不代寫論文。
- 不要把訪談逐字稿、問卷原始資料、受訪者或公司內部資料、他人未公開的稿件貼給 AI；要用先去識別化。
- 技能內容中的規範與格式是撰寫當時的整理，會更新，以系所公告、學校規定與期刊官方指引為準。

## 被提到但本包沒收的技能

本包 13 支論文技能的說明文字中，有些地方會提到本包沒收的技能。遇到時，AI 會提到這些名稱，但本包不能呼叫它們。經腳本掃描，共 20 個名稱：

academic-pptx、academic-slides、management-figure、q1-journal-reviewer、qualitative-thematic-coder、causal-inference-architect、ob-hrm-scale-adaptor、research-orchestrator、experiment-design-architect、tej-data-scout、tej-data-wrangler、tej-variable-mapper、q1-journal-polisher、text-analytics-architect、global-opendata-scout、public-disclosure-scout、response-letter-craftsman、reproducibility-architect、qual-exam-coach、phd-researcher。

這些技能的完整版在公開庫 https://github.com/Nero1688/claude-academic-skills ，可另外安裝；其中 phd-researcher 含非商業授權的模組，使用前請讀公開庫的 NOTICE.md。

另有 check-citations（上網對 CrossRef 等資料庫查文獻真偽）不在公開庫內，需到它自己的上游專案取得並確認授權。本包的 citation-verifier 只能標出「疑似」，不能確認真偽，所以文獻一律要自己用 DOI 回原文核對。

## 來源與授權

- 13 支論文技能（research-method-selector、literature-matrix-builder、citation-verifier、bilingual-paper-reader、research-framework-figure、survey-research-architect、r-spss-syntax-architect、academic-journal-polisher、thesis-consistency-audit、defense-qa-coach、academic-deck-animator、interview-method-designer、journal-submission-scout）原樣取自 https://github.com/Nero1688/claude-academic-skills （v0.18.0），本包未修改其內容。
- thesis-kit-guide 與 project-template 為本包新寫。
- 授權：本包以 MIT 授權釋出（見 `LICENSE`），例外是 thesis-consistency-audit，它改作自他人專案，採 CC BY-NC-SA 4.0（姓名標示、非商業、相同方式分享），請見該技能資料夾內的 ATTRIBUTION.md 與 `NOTICE.md`。各技能的來源與授權對照見 `NOTICE.md`。
- 作者：林義棠
