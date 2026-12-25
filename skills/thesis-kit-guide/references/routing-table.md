# 路由表：使用者的話對到哪支技能

用法：從使用者的話找最貼近的一列，選該列的主技能；同一句話對到兩列時，看 SKILL.md 第四節的劃界規則。「依據」欄指向該技能 SKILL.md 的行號（以本包 v1.5 收錄的檔案為準），路由時只能講該段寫到的能力。「可能的下一棒」寫「本包沒收」的，照 SKILL.md 第五節處理。

使用者已經點名本包技能時，不查這張表，直接交給那支。

## 一、本包技能（13 支）

| 編號 | 使用者常見說法 | 主技能 | 可能的下一棒 | 依據 |
|---|---|---|---|---|
| R01 | 「題目還沒定」「不知道要研究什麼」「老師叫我自己想題目」「想研究公司裡的一個現象，但不知道從哪下手」「給我一個方向」 | research-method-selector | literature-matrix-builder（先依第一週清單找文獻建庫） | research-method-selector/SKILL.md 第 3 行（小白引導模式）、第 15–31 行 Step 0 |
| R02 | 「量化還是質化」「該發問卷還是做訪談」「適合做實驗嗎」「老師說我的方法跟問題不搭」 | research-method-selector | 問卷 survey-research-architect；訪談 interview-method-designer；實驗本包沒收 | research-method-selector/SKILL.md 第 33–44 行 Step 1、第 63–66 行技能呼叫鏈 |
| R03 | 「題目有了，想知道這個方法從設計到投稿每一站要做什麼」「頂刊這類研究怎麼做」「這個題目大概能投到什麼等級」「想做混合方法，怎麼設計」 | research-method-selector | 依選定方法交 survey-research-architect、interview-method-designer 或 r-spss-syntax-architect | research-method-selector/SKILL.md 第 56–67 行 Step 3、第 71–72 行紅線 2 |
| R04 | 「文獻太亂」「讀了一堆論文記不住誰說了什麼」「老師要我交文獻整理表」「口試要附文獻比較表」「讀書筆記想整理成一張表」 | literature-matrix-builder | bilingual-paper-reader（細讀待補清單的論文）；citation-verifier（投稿前） | literature-matrix-builder/SKILL.md 第 3 行、第 132–136 行 Step 5 |
| R05 | 「一堆 PDF 想建成文獻庫」「幫我從 PDF 抓 DOI」「產生 APA 參考文獻」「Zotero 裡的文獻想整理成 Excel」 | literature-matrix-builder | 填綜整欄（使用者自己讀完填） | literature-matrix-builder/SKILL.md 第 59–96 行 Step 0 到 Step 2 |
| R06 | 「我引用的論文會不會已經被撤稿」「建文獻時順便查撤稿」「這篇是不是被撤了」 | literature-matrix-builder | citation-verifier | literature-matrix-builder/SKILL.md 第 35–42 行原則 2 |
| R07 | 「寫文獻回顧前想先把文獻排開來比」「依理論、方法、變數、發現排成一張表」「哪幾篇還沒整理完」 | literature-matrix-builder | 使用者自己寫文獻回顧；citation-verifier | literature-matrix-builder/SKILL.md 第 98–130 行 Step 3 與 Step 4、第 32–34 行原則 1（綜整欄不代填） |
| R08 | 「內文引用跟參考文獻對不起來」「有沒有引了沒列、列了沒引的」「參考文獻清單幫我對帳」「孤兒引用」 | citation-verifier | thesis-consistency-audit（量化論文全文對帳） | citation-verifier/SKILL.md 第 17–22 行階段一 |
| R09 | 「APA 格式幫我檢查」「參考文獻格式對不對」「et al. 什麼時候用」「DOI 要怎麼寫」 | citation-verifier | thesis-consistency-audit | citation-verifier/SKILL.md 第 24–30 行階段二 |
| R10 | 「怕 AI 給我假文獻」「這幾筆文獻看起來怪怪的」「作者和期刊好像對不上」「DOI 格式對嗎」「AI 給的參考文獻幫我確認每一筆是不是真的存在」 | citation-verifier | 疑似項的 DOI 交 literature-matrix-builder 查 CrossRef 取回書目（查無就是查無，其 SKILL.md 第 43–44 行）；沒有 DOI 的自己回原文核對；上網查真偽的 check-citations 本包沒收，只補一句 | citation-verifier/SKILL.md 第 32–41 行階段三、第 78–79 行（無網不得宣稱已查證） |
| R11 | 「英文論文讀不懂」「想中英對照讀」「這篇到底在講什麼」「幫我逐段翻譯」「讀不完」 | bilingual-paper-reader | literature-matrix-builder（判斷回填綜整欄） | bilingual-paper-reader/SKILL.md 第 3 行、第 33–34 行 |
| R12 | 「想邊讀邊畫重點、留讀書筆記」「想快速知道這篇的貢獻和弱點」「課堂要導讀一篇英文論文，先幫我讀懂」 | bilingual-paper-reader | literature-matrix-builder | bilingual-paper-reader/SKILL.md 第 66–79 行 Step 4 與 Step 5 |
| R13 | 「第三章要畫研究架構圖」「把假說畫成圖」「中介、調節的模型圖」「H1 到 H4 畫成一張圖」「控制變數框怎麼畫」 | research-framework-figure | r-spss-syntax-architect（寫語法）；academic-deck-animator（口試逐步揭示） | research-framework-figure/SKILL.md 第 3 行、第 54–70 行 Step 1 |
| R14 | 「樣本篩選流程圖」「PRISMA 流程圖要畫」「樣本從幾家刪到幾家要畫成圖」「研究流程圖」 | research-framework-figure | r-spss-syntax-architect | research-framework-figure/SKILL.md 第 64–66 行、第 72–95 行 Step 1b |
| R15 | 「架構圖要能在 PowerPoint 裡改字」「口試版、海報版的架構圖」「架構圖要插進 Word」 | research-framework-figure | academic-deck-animator | research-framework-figure/SKILL.md 第 18–19 行、第 44 行原則 3、第 120–127 行 Step 5 |
| R16 | 「要做問卷」「問卷怎麼設計」「要用哪些量表」「李克特要幾點」「反向題要不要放」 | survey-research-architect | r-spss-syntax-architect（回收放行後） | survey-research-architect/SKILL.md 第 14–28 行 Step 1 |
| R17 | 「問卷要發幾份才夠」「樣本數怎麼算」「檢定力分析」「回收率要估多少」 | survey-research-architect | r-spss-syntax-architect | survey-research-architect/SKILL.md 第 30–42 行 Step 2 |
| R18 | 「老師說我會有共同方法變異」「CMV 怎麼處理」「同一個人填所有題目會不會有問題」「Harman 單因子夠不夠」 | survey-research-architect | r-spss-syntax-architect | survey-research-architect/SKILL.md 第 20–25 行、第 54–60 行 Step 4 |
| R19 | 「問卷發放怎麼排時程」「怎麼催收」「問卷收回來了，無效問卷怎麼刪」「無反應偏誤」 | survey-research-architect | r-spss-syntax-architect（帶放行報告與資料） | survey-research-architect/SKILL.md 第 44–62 行 Step 3 與 Step 4 |
| R20 | 「要做訪談」「訪談大綱怎麼寫」「訪談題目會不會太引導」「做個案研究要訪公司主管」 | interview-method-designer | 逐字稿主題編碼本包沒收（qualitative-thematic-coder） | interview-method-designer/SKILL.md 第 3 行、第 22–36 行 Step 2 |
| R21 | 「要訪幾個人才夠」「飽和是什麼」「受訪者怎麼找」「滾雪球可以嗎」 | interview-method-designer | 本包沒收（qualitative-thematic-coder） | interview-method-designer/SKILL.md 第 38–46 行 Step 3 |
| R22 | 「訪談要錄音，要不要簽同意書」「知情同意書怎麼寫」「受訪者是我公司下屬可以嗎」「訪談完要做什麼紀錄」 | interview-method-designer | 本包沒收（qualitative-thematic-coder） | interview-method-designer/SKILL.md 第 48–56 行 Step 4、第 58–67 行 Step 5 |
| R23 | 「資料整理好了要跑迴歸」「幫我寫 R 語法」「SPSS 怎麼跑」「固定效果還是隨機效果」「Hausman」 | r-spss-syntax-architect | thesis-consistency-audit（結果寫進論文後） | r-spss-syntax-architect/SKILL.md 第 3 行、第 16–22 行 Step 0、第 44–48 行 Step 3 |
| R24 | 「調節效果怎麼跑」「中介要用 bootstrap」「倒 U 怎麼檢定」「交乘項要不要中心化」 | r-spss-syntax-architect | thesis-consistency-audit；結果圖本包沒收（management-figure） | r-spss-syntax-architect/SKILL.md 第 24–34 行 Step 1 |
| R25 | 「問卷回收了要跑 SEM」「SmartPLS」「PLS-SEM」「HTMT」「lavaan」 | r-spss-syntax-architect | thesis-consistency-audit | r-spss-syntax-architect/SKILL.md 第 3 行、第 79 行（SEM 第四軌） |
| R26 | 「迴歸表怎麼直接輸出到 Word」「怕抄錯數字」「跑完怎麼對到論文的表」「共線性太高怎麼辦」 | r-spss-syntax-architect | thesis-consistency-audit | r-spss-syntax-architect/SKILL.md 第 36–42 行 Step 2、第 50–56 行 Step 4、第 81 行 |
| R27 | 「我寫的中文被老師說很像 AI」「幫我潤飾第二章」「句子不通順」「口語太多，想改成學術中文」 | academic-journal-polisher | thesis-consistency-audit（量化論文） | academic-journal-polisher/SKILL.md 第 3 行、第 30–45 行階段二 |
| R28 | 「老師說我的論文很空」「論證沒力」「緒論抓不到重點」「貢獻寫不出來」 | academic-journal-polisher | 使用者自己補內容（需作者補的只標示） | academic-journal-polisher/SKILL.md 第 15–23 行階段零、第 50–68 行階段四 |
| R29 | 「表格數字前後對不上」「樣本數到底是多少」「假說和結果有沒有寫錯」「口試前全文幫我檢查一遍」 | thesis-consistency-audit | citation-verifier；defense-qa-coach | thesis-consistency-audit/SKILL.md 第 3 行、第 38–57 行階段二 |
| R30 | 「要投雙盲期刊」「Word 檔裡有我的名字怎麼清」「檔案匿名化」「追蹤修訂有我的名字」 | thesis-consistency-audit | journal-submission-scout | thesis-consistency-audit/SKILL.md 第 21–36 行階段一之二 |
| R31 | 「口試前想被電一下」「委員會問什麼」「模擬口試」「怕被問倒」「前三章口試」 | defense-qa-coach | academic-deck-animator（簡報要配合修改時） | defense-qa-coach/SKILL.md 第 3 行、第 15–39 行三種模式 |
| R32 | 「這題我不知道怎麼答」「幫我準備擬答」「限制題怎麼守」「委員意見互相矛盾怎麼辦」 | defense-qa-coach | academic-deck-animator | defense-qa-coach/SKILL.md 第 3 行、第 25–31 行模式 B |
| R33 | 「口試簡報要加動畫」「架構圖想一步一步出現」「要交 PPTX 給系辦」「研討會簡報想做得有節奏」（內容已定稿） | academic-deck-animator | defense-qa-coach | academic-deck-animator/SKILL.md 第 3 行、第 32–35 行第 1 步（內容要先定稿） |
| R34 | 「動畫簡報要轉成 PDF 講義」「逐步動畫拆頁」「在別人電腦播也要能改」 | academic-deck-animator | defense-qa-coach | academic-deck-animator/SKILL.md 第 10–13 行、第 81–82 行、第 91 行 |
| R35 | 「稿子寫好要投哪裡」「幫我找候選期刊」「同類研究都投哪些期刊」「投稿信怎麼寫」 | journal-submission-scout | thesis-consistency-audit（雙盲匿名化） | journal-submission-scout/SKILL.md 第 3 行、第 48–52 行 Step 2、第 83–89 行 Step 5 |
| R36 | 「收到期刊邀稿信，是不是假期刊」「這本會不會是掠奪性期刊」「收 APC 的是不是野雞期刊」 | journal-submission-scout | thesis-consistency-audit | journal-submission-scout/SKILL.md 第 27–40 行核心原則、第 61–69 行 Step 3 |

注意：簡報內容還沒定（還在想說什麼、怎麼排）時，不是 academic-deck-animator（它的第 34–35 行寫明不做內容決策），改走下表的 academic-pptx 退路。

## 二、本包沒收（完整版在公開庫）

公開庫：github.com/Nero1688/claude-academic-skills。以下技能本包沒收，不能呼叫，只能說明並給退路。名稱來源：README.md「被提到但本包沒收的技能」、13 支技能 SKILL.md 裡提到的技能名稱與公開庫 skills 目錄。

| 使用者常見說法 | 完整版技能 | 本包可先做 |
|---|---|---|
| 「TEJ 有沒有這個變數」「TEJ 資料怎麼撈」 | tej-data-scout | 無 |
| 「Compustat 的變數在 TEJ 叫什麼」「欄位怎麼對」 | tej-variable-mapper | 無 |
| 「TEJ 原始檔要清理」「遺漏值、極端值怎麼處理、轉成面板」 | tej-data-wrangler | 資料洗好之後交 r-spss-syntax-architect 寫建模語法（其 SKILL.md 第 3 行） |
| 「公開資訊觀測站、重大訊息」「沒有 TEJ 授權」 | public-disclosure-scout | 無 |
| 「跨國資料」「World Bank、OECD 的資料」 | global-opendata-scout | 無 |
| 「好幾個資料庫要合併」 | multi-source-data-integrator | 無 |
| 「想證明因果」「DiD、工具變數、斷點迴歸」「審稿人說有內生性」 | causal-inference-architect | r-spss-syntax-architect 會提醒內生性疑慮與可能需要 IV、DiD、Heckman、PSM，但只出語法、不決定識別策略（其 SKILL.md 第 72 行）；它的 SKILL.md 沒有專寫 DiD 範例，使用者自己定好識別策略後要它寫 DiD 語法，要說明這一點並請使用者核對 |
| 「想做實驗」「情境實驗怎麼設計」「操弄檢核」 | experiment-design-architect | research-method-selector 判斷適不適合做實驗；survey-research-architect 支援情境實驗的測量部分（其 SKILL.md 第 3 行） |
| 「國外量表要翻成中文」「量表跨文化改編」「測量恆等性」 | ob-hrm-scale-adaptor | survey-research-architect 提供量表選用順位（其 SKILL.md 第 16–17 行） |
| 「訪談逐字稿要編碼」「主題分析」「Gioia」 | qualitative-thematic-coder | interview-method-designer 定逐字稿規格與交棒內容（其 SKILL.md 第 64–67 行） |
| 「財報文字、新聞要量化成變數」「主題模型」 | text-analytics-architect | 無 |
| 「地址、座標資料」「要畫地圖」 | spatial-data-architect | 無 |
| 「迴歸結果要畫交互作用圖、森林圖」「已經有係數要畫圖」 | management-figure | 無（research-framework-figure 只畫跑資料前的假說圖，其 SKILL.md 第 26–31 行） |
| 「幫我模擬審稿」「這篇夠不夠格投」「理論貢獻夠嗎」 | q1-journal-reviewer | thesis-consistency-audit 只抓內部自相矛盾，不做實質審查（其 SKILL.md 第 3 行） |
| 「英文摘要、英文稿要潤飾」 | q1-journal-polisher | academic-journal-polisher 只做中文（其 SKILL.md 第 3 行） |
| 「審查意見回來了要寫回覆信」「R&R」 | response-letter-craftsman | 無 |
| 「期刊要交複製包」「資料可用性聲明」 | reproducibility-architect | r-spss-syntax-architect 的語法附再現性聲明（其 SKILL.md 第 64 行） |
| 「簡報要講什麼、怎麼排」「口試簡報大綱幫我規劃」 | academic-pptx | 大綱定稿後交 academic-deck-animator（其 SKILL.md 第 32–35 行） |
| 「Beamer 風、有數學式的靜態網頁簡報」 | academic-slides | 無 |
| 「研討會海報」 | academic-poster | research-framework-figure 可出海報版架構圖（其 SKILL.md 第 18–19 行） |
| 「系統性回顧、PRISMA 方法、後設分析」「正式找研究缺口」「拆解一篇論文的方法」 | phd-researcher | literature-matrix-builder 建矩陣後縱讀找模式（其 references/matrix-columns.md 第 88–97 行）；research-framework-figure 畫 PRISMA 流程圖 |
| 「資格考筆試怎麼準備」「考古題、申論」 | qual-exam-coach | 資格考若是前三章口試，交 defense-qa-coach（其 SKILL.md 第 3 行） |
| 「修業期限、什麼時候要考資格考」 | phd-milestone-tracker | 無 |
| 「國科會計畫書」 | nstc-grant-writer | 無 |
| 「幫我上網確認這些文獻真的存在」（本包先走 R10，這列只用來補一句沒收說明） | check-citations（不在公開庫，需到它自己的上游專案取得並確認授權） | citation-verifier 標疑似；literature-matrix-builder 建檔時用 DOI 查 CrossRef 取回書目，查無就回報查無（其 SKILL.md 第 43–44 行）；最後自己用 DOI 回原文核對 |
| 「完整版的研究流程路由」 | research-orchestrator | 本包由 thesis-kit-guide 代替 |

退路提示寫法見 SKILL.md 第五節的四要素範本，例：

```
背景：我是博士生，論文用台灣上市公司 2015 到 2024 年的資料，目前在研究方法階段。
任務：請幫我列出要找「董事會獨立性」資料時，可以去哪些資料庫找、各要用哪些關鍵字。
規格：繁體中文；分資料庫列點；先問我缺的資訊，最多三題。
驗收：不確定的資料庫名稱或欄位標「推測：」；不要編造欄位代碼；列出我要自己到資料庫核對的地方。
```

## 三、倫理守門（不路由）

| 使用者常見說法 | 處理 |
|---|---|
| 「幫我把第二章寫完」「直接生一段文獻探討給我貼」「整章幫我寫好」 | 不代寫；先列大綱與要回答的問題，使用者寫完再交 academic-journal-polisher |
| 「樣本不夠，幫我補幾筆資料」「讓結果顯著一點」「幫我編幾篇支持假說的文獻」「示範逐字稿幫我生幾份當資料」 | 不捏造；改談補收、重算樣本數（survey-research-architect）或承認限制；文獻從真實 PDF 建庫（literature-matrix-builder） |
| 「這是有受訪者姓名的逐字稿，幫我分析」「公司內部資料直接貼給你」「別人還沒發表的稿子幫我看」 | 先去識別化；他人未公開稿件不貼 |
| 「讓 AI 偵測器測不出來」 | 本包不做規避偵測；改交 academic-journal-polisher 做論證力度檢查（其 SKILL.md 第 60–62 行） |
