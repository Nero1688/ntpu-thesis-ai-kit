# 串接路線：多支技能的順序與每一步交出的檔案

用法：使用者的需求跨兩個以上階段時，挑最接近的一條路線，只列真正需要的步驟（已經做完的跳過）。一次只啟動一棒，做完再依 SKILL.md 第三節交棒。標「你自己判斷」的步驟，AI 只提供選項與依據，決定由使用者做，必要時先跟指導教授確認。標「本包沒收」的步驟照 SKILL.md 第五節處理。

檔案位置以 project-template 的資料夾為準：01_文獻、02_筆記與矩陣、03_資料、04_分析、05_論文稿、06_口試。

常用短路線（取長路線的一段）：選題到研究架構，取路線一步驟 1 到 4（質化取路線二步驟 1 到 3）；問卷回收到寫完結果，取路線一步驟 5 的回收放行與步驟 6；稿子寫完到口試，取路線五。

## 路線一：eMBA 問卷型碩論，從選題到口試

| 步驟 | 技能 | 交出的檔案 | 你自己判斷 |
|---|---|---|---|
| 1 | research-method-selector | 方法建議書（確認走問卷），存 02_筆記與矩陣 | 選定題目與方法；跟指導教授確認 |
| 2 | literature-matrix-builder | 文獻矩陣 Excel 與 library.json，存 02_筆記與矩陣 | 綜整欄要自己讀完再填；撤稿與查無 DOI 的文獻要不要留 |
| 3 | bilingual-paper-reader（核心英文文獻才用） | 匯出的 Markdown 讀書筆記，回填矩陣 | 哪幾篇值得逐段精讀；全譯或只譯重點章節 |
| 4 | research-framework-figure | 研究架構圖 SVG 與 PPTX，存 04_分析 | 假說關係與控制變數由你定，技能只畫圖 |
| 5 | survey-research-architect | 問卷藍圖、樣本數、發放甘特表、CMV 對照表；回收後的放行報告 | 量表選用；淘汰標準要在看資料前訂好；是否需送倫理審查 |
| 5a | 量表要翻譯改編時：本包沒收（ob-hrm-scale-adaptor） | 四要素提示的回覆，存 02_筆記與矩陣 | 翻譯版本的取捨 |
| 6 | r-spss-syntax-architect | .R 或 .sps 語法檔與對帳清單，存 04_分析 | 由你在自己電腦執行語法，只貼真實輸出回來解讀 |
| 7 | academic-journal-polisher | 審查意見與潤飾後文本 | 每處改動是否偏離原意；「需作者補內容」的部分自己寫 |
| 8 | citation-verifier | 引用稽核報告 | 標「需工具驗證」的文獻自己用 DOI 回原文核對 |
| 9 | thesis-consistency-audit | 一致性稽核報告，存 05_論文稿 | 「需重跑分析」的項目自己回原始資料處理 |
| 10 | academic-deck-animator | 口試簡報 PPTX，存 06_口試 | 簡報大綱要先自己定稿（內容規劃的 academic-pptx 本包沒收） |
| 11 | defense-qa-coach | 預測題庫、擬答骨架、模擬講評，存 06_口試 | 擬答只能引用論文裡真的有的數字 |

## 路線二：質化個案型碩論（訪談為主）

| 步驟 | 技能 | 交出的檔案 | 你自己判斷 |
|---|---|---|---|
| 1 | research-method-selector | 方法建議書（確認質化取徑：主題分析、紮根或個案研究） | 選定取徑；跟指導教授確認 |
| 2 | literature-matrix-builder | 文獻矩陣 Excel，存 02_筆記與矩陣 | 綜整欄自己填 |
| 3 | interview-method-designer | 研究設計書、訪談大綱、知情同意書模板、執行檢核表 | 受訪對象與選樣矩陣；試訪後修訂大綱；是否送倫理審查 |
| 4 | 逐字稿主題編碼：本包沒收（qualitative-thematic-coder） | 編碼簿草稿（用四要素提示請 AI 協助） | 逐字稿先去識別化才能貼；代碼與主題由你決定，引文一字不改 |
| 5 | research-framework-figure（選用） | 第一章研究流程圖 SVG 與 PPTX | 流程圖要放哪些步驟 |
| 6 | academic-journal-polisher | 審查意見與潤飾後文本 | 改動是否偏離受訪者原意與你的詮釋 |
| 7 | citation-verifier | 引用稽核報告 | 疑似文獻自己回原文核對 |
| 8 | academic-deck-animator | 口試簡報 PPTX | 大綱先定稿 |
| 9 | defense-qa-coach | 預測題庫（質化常被問抽樣與飽和）、擬答骨架 | 飽和證據要用自己的訪談紀錄 |

說明：thesis-consistency-audit 是為量化論文設計（其 SKILL.md 第 3 行），質化論文的引用對帳用 citation-verifier 即可。

## 路線三：博士生投稿前檢查

| 步驟 | 技能 | 交出的檔案 | 你自己判斷 |
|---|---|---|---|
| 1 | thesis-consistency-audit | 一致性稽核報告與主張帳本 | 主張狀態是 supported、partial 還是 gap，以證據為準 |
| 2 | citation-verifier | 引用稽核報告 | 疑似文獻用 DOI 回原文核對（上網查真偽的 check-citations 本包沒收） |
| 3 | academic-journal-polisher（中文稿） | 審查意見與潤飾後文本 | 英文稿的潤飾本包沒收（q1-journal-polisher） |
| 4 | 模擬審稿：本包沒收（q1-journal-reviewer） | 四要素提示的回覆 | 哪些弱點要補分析、哪些寫成限制 |
| 5 | journal-submission-scout | 衝刺、主力、保底三層候選期刊與掠奪性篩查結果；投稿信草稿 | ABS、TSSCI 分級與系所著作認列要自己查；掠奪性與否由你判定 |
| 6 | thesis-consistency-audit（雙盲期刊才做） | 匿名化後的 docx（先只稽核，確認後才清除） | 註解與追蹤修訂要不要刪；正文自我引用與致謝要自己檢查 |
| 7 | 收到審查意見後：本包沒收（response-letter-craftsman） | 四要素提示的回覆 | 每條意見接受、部分接受或婉拒 |

## 路線四：文獻回顧章（第二章）

| 步驟 | 技能 | 交出的檔案 | 你自己判斷 |
|---|---|---|---|
| 1 | literature-matrix-builder | 文獻庫（01_pdf、02_notes、03_output）、矩陣 Excel 與待補清單 | 收錄標準；撤稿文獻剔除 |
| 2 | bilingual-paper-reader | 關鍵文獻的讀書筆記，回填矩陣綜整欄 | 哪幾篇是核心 |
| 3 | 使用者自己寫第二章 | 05_論文稿 的第二章初稿 | 論述架構與每段主張由你決定；AI 只回答問題、列大綱，不代寫 |
| 4 | academic-journal-polisher | 審查意見與潤飾後文本 | 改動是否偏離原意 |
| 5 | citation-verifier | 引用稽核報告 | 疑似文獻回原文核對 |

需要正式系統性回顧（PRISMA 方法、後設分析）時，方法部分本包沒收（phd-researcher）；PRISMA 流程圖可由 research-framework-figure 畫。

## 路線五：口試前一週

| 步驟 | 技能 | 交出的檔案 | 你自己判斷 |
|---|---|---|---|
| 1 | thesis-consistency-audit（量化論文才做；質化論文跳過） | 一致性稽核報告 | 先修 Fatal，來不及修的準備口頭說明 |
| 1a | citation-verifier（量化、質化都做） | 引用稽核報告 | 疑似文獻自己回原文核對 |
| 2 | research-framework-figure（選用） | 口試版架構圖 | 口試版省略了什麼，要在圖註交代 |
| 3 | academic-deck-animator | 口試簡報 PPTX，可另出拆頁 PDF | 大綱要先定稿；動畫只用在需要逐步講解的地方 |
| 4 | defense-qa-coach | 模式 A 題庫、模式 B 擬答骨架、模式 C 模擬講評 | 擬答只引用論文裡真的有的數字；口試規則以系辦公告為準 |

## 路線六：量化次級資料型論文（財報、上市櫃公司資料）

| 步驟 | 技能 | 交出的檔案 | 你自己判斷 |
|---|---|---|---|
| 1 | research-method-selector | 方法建議書（確認檔案資料與因果識別需求） | 資料可得性要自己確認 |
| 2 | 找資料、對欄位、清理：本包沒收（tej-data-scout、tej-variable-mapper、tej-data-wrangler） | 乾淨的面板資料，存 03_資料 | 縮尾門檻與樣本篩選條件 |
| 3 | research-framework-figure | 研究架構圖；樣本刪減圖（attrition） | 每一步排除的數字要對得上原始篩選紀錄 |
| 4 | r-spss-syntax-architect | 語法檔、對帳清單 | 自己執行；要宣稱因果時識別策略本包沒收（causal-inference-architect） |
| 5 | 結果圖：本包沒收（management-figure） | 四要素提示的回覆 | 圖要畫哪些係數 |
| 6 | thesis-consistency-audit | 一致性稽核報告 | 需重跑的項目回原始資料處理 |
| 7 | 依身分接路線三（投稿）或路線五（口試） | | |
