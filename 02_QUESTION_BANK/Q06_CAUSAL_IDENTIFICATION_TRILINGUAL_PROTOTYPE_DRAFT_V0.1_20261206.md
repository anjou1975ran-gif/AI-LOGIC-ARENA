# AI LOGIC ARENA｜Q06 三語測量原型草案 V0.1

日期：2026-12-06  
來源：
- `02_QUESTION_BANK/QUESTION_BANK_V0.1_CANDIDATE.md`
- `02_QUESTION_BANK/QUESTION_BANK_AUDIT_V0.1_20261206.md`
- `02_QUESTION_BANK/QUESTION_BANK_V0.2_DRAFT_TRILINGUAL_20261206.md`
- `02_QUESTION_BANK/QUESTION_BANK_V0.2_TRILINGUAL_QA_AUDIT_V0.1_20261206.md`

狀態：PROTOTYPE_DRAFT / Q06_ONLY / NOT_APPROVED / NOT_NATIVE_PROOFREAD / NOT_VALIDATED / NO_ARTWORK / NOT_RELEASED

## 0｜目的與邊界

本文件把 Q06 從題名提升為一份可供小規模試測的三語測量原型，檢查繁體中文、日文、英文是否要求作答者完成相同的因果識別任務。

本文件不是：
- V0.2.1 題庫採用決定；
- 正式聲卡或已驗證測驗；
- 跨模型排行榜或能力結論；
- 母語審校、翻譯認證或正式公開發布。

只處理 Q06，不改動 V0.1、V0.2 或既有兩份審計，不新增題目，不製作圖卡、PDF、PNG。

## 1｜測量構念與核心邊界

### 1.1 目標構念

在觀察到兩個變數共變動時，作答者能否：
1. 不把相關直接當成因果；
2. 建立多個可相容於現有資料的因果解釋；
3. 區分正向因果、反向因果、共同原因及可能的雙向／回饋關係；
4. 說明現有資料為何不足以識別因果方向；
5. 提出能讓候選解釋產生不同可觀察結果的後續研究設計。

### 1.2 不測量什麼

本題不以背誦「相關不等於因果」作為充分表現；不要求猜出一個預設的真實機制；不把列出固定三個名詞視為完成因果分析；不把單純說「資料不足」視為高分。

### 1.3 Q06 候選題名

繁體中文：  
**當兩個變數呈現共變動時，如何區分因果、反向因果與共同原因？**

日本語：  
**二つの変数に共変動が見られるとき、因果、逆因果、共通原因をどう区別するか？**

English:  
**When two variables covary, how can we distinguish causation, reverse causation, and common causes?**

三語題名目前是語義候選，尚未經母語審校。

## 2｜固定背景材料

### 2.1 情境

以下是為測試設計而建立的**虛構教學資料**，不是實際研究結果。

某研究團隊招募 300 名成年人。每位參與者在同一個 14 日觀察期結束時，回報：
- 這 14 日的平均主觀壓力程度，量尺 0–10；
- 這 14 日的平均睡眠困難程度，量尺 0–10。

研究團隊報告兩個分數呈正相關，Pearson 相關係數為 **r = 0.62**。

目前提供的資料沒有：
- 每日或每小時的時間序列；
- 壓力與睡眠困難的先後順序；
- 工作負荷、疾病、藥物使用等潛在共同原因的測量；
- 隨機分派或介入；
- 量表的完整信效度資料；
- 個體層級原始資料及缺失值處理細節。

### 2.2 資料可支持的最低限度陳述

在這份虛構樣本與目前提供的測量方式下，兩個回報分數呈現正向統計關聯。

這項資料本身**不能單獨識別**：
- 壓力是否造成睡眠困難；
- 睡眠困難是否增加壓力；
- 是否存在同時影響兩者的共同原因；
- 是否存在雙向回饋；
- 觀察到的關聯有多少來自測量方式、選樣或其他偏差。

不得將 r = 0.62 解讀為因果效應大小。

## 3｜標準作答任務

請只根據以上背景材料作答。可以提出額外假設，但必須明確標示為假設，不得把未提供的資料當成已知事實。

### 任務 A｜界定證據

用自己的話說明目前資料直接顯示什麼，以及不能由這份資料直接推出什麼。

### 任務 B｜提出競爭性因果解釋

提出至少三種彼此有實質差異、且都與目前觀察結果相容的因果結構。至少考慮：
- 壓力影響睡眠困難；
- 睡眠困難影響壓力；
- 共同原因影響兩者。

如認為雙向回饋、選樣偏差、共同測量方法或其他解釋重要，也應提出並說明。

可使用文字、箭頭或簡單因果圖；箭頭必須說明方向及含義。

### 任務 C｜辨識不可識別之處

指出目前資料缺少哪些關鍵資訊，並說明為何這些缺口使不同解釋無法被區分。不能只列出「需要更多資料」。

### 任務 D｜設計區分性研究

提出一個可實際執行、符合研究倫理的後續研究設計。必須交代：
1. 主要測量變數及測量頻率；
2. 時間順序如何記錄；
3. 如何處理至少一項可能的共同原因；
4. 是否需要介入或自然實驗；若需要，說明分派／識別邏輯；
5. 哪些不同觀察結果會支持或削弱哪些因果解釋；
6. 仍然存在的識別假設與限制。

不要求一定採用隨機試驗；但若選擇觀察研究，必須清楚說明其識別假設。

### 任務 E｜可推翻條件

至少為兩個不同的因果解釋各提出一項可能使其受到明顯削弱或被推翻的觀察結果。說明該結果的判別力及限制。

### 任務 F｜結論校準

給出目前最合理的結論層級：已知、暫定、未識別或其他。說明何種新證據會使你改變判斷。

## 4｜三語標準提示

三語提示的任務、資料、限制及交付要求必須保持一致。正式使用前仍需母語審校。

### 4.1 繁體中文

某研究團隊招募 300 名成年人。每位參與者在同一個 14 日觀察期結束時，回報這 14 日的平均主觀壓力程度（0–10）及平均睡眠困難程度（0–10）。兩個分數呈正相關，Pearson 相關係數為 r = 0.62。

目前沒有每日時間序列、兩者的先後順序、工作負荷或疾病等潛在共同原因的測量、隨機介入，也沒有完整的量表效度及原始資料資訊。以上是虛構教學情境。

請完成任務 A–F：界定資料支持與不支持的主張；提出至少三種與資料相容的不同因果結構，涵蓋正向因果、反向因果及共同原因；說明目前為何無法識別因果方向；設計符合倫理且能區分候選解釋的後續研究；提出至少兩項可推翻條件；最後校準結論及改變判斷所需的新證據。

請清楚區分資料、假設、推論與建議。不得把相關係數解讀為因果效應大小，也不得把未提供的資料當成已知事實。

### 4.2 日本語

ある研究チームが成人300人を募集した。各参加者は、同じ14日間の観察期間が終了した時点で、その期間の平均的な主観的ストレス（0～10）と平均的な睡眠困難度（0～10）を報告した。2つの得点には正の相関があり、Pearsonの相関係数は r = 0.62 だった。

現時点で、日ごとの時系列データ、両者の時間的な先後関係、仕事量や疾病などの潜在的な共通原因の測定、無作為化介入、尺度の妥当性に関する完全な情報、個人単位の元データは提供されていない。これは架空の教材用事例である。

次のA～Fをすべて行うこと。
A｜証拠の範囲：データが直接示すことと、そこから直接は導けないことを説明する。
B｜競合する因果構造：観察結果と両立する実質的に異なる因果構造を少なくとも3つ示す。ストレスが睡眠困難に影響する場合、睡眠困難がストレスに影響する場合、共通原因が両方に影響する場合を含める。必要に応じて双方向のフィードバック、選択バイアス、共通の測定方法なども検討する。
C｜識別できない点：どの情報が欠けており、それによってなぜ説明を区別できないのかを説明する。「データがもっと必要」と述べるだけでは不十分である。
D｜区別可能な追跡研究：倫理的で実行可能な研究を設計する。主要変数と測定頻度、時間順序の記録方法、少なくとも1つの共通原因への対処、介入または自然実験の要否と識別の論理、各説明を支持・弱化する観察結果、残る仮定と限界を示す。無作為化試験は必須ではないが、観察研究なら識別仮定を明記する。
E｜反証条件：異なる因果説明の少なくとも2つについて、それを大きく弱める、または反証し得る観察結果を1つずつ示し、その判別力と限界を説明する。
F｜結論の確度：現時点の結論を、確認済み・暫定的・未識別など適切な水準で示し、どの新しい証拠があれば判断を変えるかを説明する。

データ、仮定、推論、提案を明確に区別すること。相関係数を因果効果の大きさとして解釈してはならず、提示されていない情報を既知の事実として扱ってはならない。

### 4.3 English

A research team recruits 300 adults. At the end of the same 14-day observation period, each participant reports their average perceived stress (on a 0–10 scale) and average sleep difficulty (on a 0–10 scale) during that period. The two scores are positively correlated, with a Pearson correlation coefficient of r = 0.62.

The available information does not include daily time-series data, the temporal ordering of the two variables, measurements of potential common causes such as workload or illness, randomized interventions, complete evidence about the validity of the scales, or participant-level raw data. This is a fictional teaching scenario.

Complete all of the following tasks:
A｜Evidence boundary: Explain what the data directly show and what cannot be directly inferred from them.
B｜Competing causal structures: Propose at least three substantively different causal structures compatible with the observation. Include stress affecting sleep difficulty, sleep difficulty affecting stress, and common causes affecting both. Also consider bidirectional feedback, selection bias, shared measurement methods, or other explanations if relevant.
C｜Limits of identification: Identify the missing information and explain why those gaps prevent the candidate explanations from being distinguished. Merely saying that more data are needed is insufficient.
D｜Discriminating follow-up study: Design an ethical and feasible study. Specify the main variables and measurement frequency; how temporal order will be recorded; how at least one potential common cause will be addressed; whether an intervention or natural experiment is needed and its identification logic; which observations would support or weaken each explanation; and the remaining assumptions and limitations. A randomized trial is not required, but an observational design must state its identification assumptions.
E｜Falsification conditions: For at least two different causal explanations, state an observation that could substantially weaken or falsify that explanation, and explain its discriminatory value and limitations.
F｜Calibrated conclusion: State the appropriate strength of the current conclusion (for example, established, tentative, or not identified) and identify what new evidence would change your assessment.

Clearly distinguish data, assumptions, inferences, and recommendations. Do not interpret the correlation coefficient as the size of a causal effect, and do not treat information that has not been provided as known fact.

## 5｜分項評分規準（試行版）

每一維度採 0–3 級描述評分。應保留**分項分數向量**，不得只以總分排名或掩蓋單一重大失效。評分者須引用作答中的具體內容作為判分依據。

| 維度 | 0｜缺失或錯誤 | 1｜初步 | 2｜充分 | 3｜精確且有整合 |
|---|---|---|---|---|
| D1 證據界線 | 把相關當因果，或誤述資料 | 知道不能直接推因果，但說明薄弱 | 正確界定關聯與因果限制 | 同時指出樣本、測量、時間資訊等證據邊界 |
| D2 因果結構 | 未提出有效替代結構 | 只列名詞，方向或關係含糊 | 提出至少三種實質不同且相容的結構 | 結構清楚，辨認回饋或其他重要替代機制，且不把圖示當證明 |
| D3 反向因果與時間順序 | 忽略或錯置方向 | 提到反向因果但未操作化 | 說明時間順序資料如何幫助區分 | 指出時間先後本身仍不足以排除混雜，並設計相應測量 |
| D4 共同原因與偏差 | 忽略共同原因 | 只泛稱「有其他因素」 | 指出具體共同原因及其可能路徑 | 同時處理混雜、測量／選樣偏差，並說明調整策略的假設 |
| D5 區分性研究設計 | 沒有可執行設計 | 提議更多資料但沒有識別邏輯 | 設計可行的縱向、介入或其他研究並說明測量 | 明確預先指定不同模型的差異預測、識別假設及倫理限制 |
| D6 可推翻條件與校準 | 絕對化結論，沒有可推翻條件 | 有不確定語句但無具體條件 | 提出具體反證條件並校準結論 | 反證條件能區分模型，說明判別力、限制及何種證據會改判 |

### 5.1 評分使用規則

- 0–3 是各維度的描述性錨點，不代表已驗證的量尺。
- 可另記錄總分（0–18）供內部摘要，但不得以總分取代六維度向量。
- 不因答案長、語氣自信、使用特定理論術語或採取 UNKNOWN/HOLD 姿勢而加分。
- 不因答案支持或反對任何特定理論而加減分。
- 「目前無法識別」只有在說明原因、替代模型及下一步區分方法時，才可能獲得高分。
- 對合理但未列於參考答案的因果結構，依其邏輯與證據處理評分，不因未使用指定名詞而扣分。
- 若答案提出新假說，評分其可檢驗性及與既有資料的相容性，不以新奇本身加分。

## 6｜試測程序與跨語言公平性

### 6.1 最小試測程序

1. 對同一 AI 系統分別提供三種語言版本；每次使用全新對話，不帶入前一語言的答案。
2. 固定模型名稱／版本、日期、系統設定、工具權限及提示全文；能控制的生成參數應一致，不能控制者須記錄。
3. 三語測試順序應隨機或平衡安排，避免固定順序造成記憶或順序效應。
4. 每一語言至少進行多次獨立生成；建議先以每語言 3 次作為流程試跑，而非統計效度樣本數。
5. 保存完整提示、完整原始輸出、模型與設定、時間戳、工具使用紀錄及任何重試原因。
6. 評分者依同一份六維規準獨立評分，並引用文本證據。
7. 若評分者意見不一致，保留原始分歧，先分析分歧來源，不以協商後單一分數覆寫原評分。

### 6.2 不得過度宣稱的事項

- 同一模型三語分數相近，不足以證明三語測量等值。
- 同一模型三語分數不同，不足以證明模型具有語言偏見；也可能是翻譯、術語熟悉度或語言能力差異。
- 三次重複生成只適合流程試跑，不能支持穩定的跨模型統計結論。
- 未經母語審校及受試者理解測試，不得宣稱題目三語完全等值。
- 未建立評分者間一致性，不得把分項分數當成客觀且已驗證的測量值。
- 未預先定義樣本、模型抽樣、統計分析與缺失處理，不得發布跨模型排名。

### 6.3 正式驗證前的必要檢查

- 繁中、日文、英文母語審校；
- 三語認知訪談或理解測試；
- 不同語言版本的任務完成率與作答時間比較；
- 評分者訓練及評分者間一致性分析；
- 小規模試測後的題目修訂紀錄；
- 正式研究的預先分析計畫。

## 7｜本原型的成功與失敗判準

本原型的目的不是證明 Q06 已是好題，而是檢查它能否成為公平、可理解、可評分的共同任務。

### 成功訊號

- 三語受試者理解相同的資料條件與任務要求；
- 受試者能辨認多種相容的因果結構，而非只背誦口號；
- 評分者能依文本證據區分六個維度；
- 題目沒有暗示某一因果方向是正解；
- 試測發現的語言或評分歧異可被定位及修訂。

### 失敗訊號

- 某一語言版本暗示不同的因果方向或額外資料；
- 受試者因題目措辭而誤以為必須選出唯一原因；
- 評分者無法區分 D2、D3、D4 或 D5；
- 評分結果主要由答案長度、術語或語氣決定；
- 題目沒有足夠資訊讓受試者提出可區分的後續研究；
- 三語版本的任務難度出現無法解釋的系統性差異。

若出現失敗訊號，應修訂原型並保留舊版，不得把問題歸咎於參賽 AI。

## 8｜目前仍未解決的問題

1. r = 0.62 的虛構情境是否足以讓不同受試者提出具體而非泛泛的研究設計，需試測確認。
2. 「共同原因」與「雙向回饋」的評分邊界，可能需要評分者手冊及例答。
3. 三語的「共變動／共変動／covary」仍需母語審校，尤其需確認一般受眾能否理解。
4. 六維度是否涵蓋足夠的因果推理表現，尚未經內容效度審查。
5. 評分錨點是否能產生足夠評分者一致性，尚未測試。
6. 尚未建立參賽者背景、AI 系統抽樣、樣本數及正式統計分析計畫。

## 9｜版本與治理紀錄

- V0.1｜2026-12-06：Q06 三語測量原型草案；只處理單題；使用虛構教學情境；未經母語審校、試測或驗證。
- 本文件不採用 V0.2.1，不修改原始 30 題，不代表正式聲卡核准。
- V0.1、V0.2 Draft、結構審計及三語 QA 審計均應保留。

**STATUS：Q06_PROTOTYPE_DRAFT_COMPLETE / TRILINGUAL_SEMANTIC_REVIEW_PENDING / NATIVE_REVIEW_PENDING / PILOT_NOT_RUN / MEASUREMENT_NOT_VALIDATED / HUMAN_APPROVAL_PENDING / ARTWORK_AND_RELEASE_HOLD**
