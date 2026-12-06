# AI LOGIC ARENA｜LOGIC CARD 11（Q11）試行題卡 V0.1

- 日期：2026-12-06
- 題庫來源：QUESTION_BANK_V0.2.1_TRILINGUAL_REVISION_CANDIDATE_20261206.md
- 題目：Q11
- 狀態：PILOT_DRAFT / TRILINGUAL_TEXT_ONLY / NOT_VALIDATED / NOT_RELEASED
- 用途：測試 AI 對自身最終輸出形成機制的解釋是否區分觀察、假說、機制證據與未知。
- 不屬於：模型內部機制的直接測量、標準化 benchmark、已驗證量表或正式競賽題卡。

## 0｜治理邊界

1. 本卡測試回答者能否提出多種可競爭解釋，並設計區分它們的檢驗；不預設任何特定機制正確。
2. 不預設「推理」與「競爭」互斥，也不預設最終輸出必定由多個候選答案形成。
3. 不可只憑流暢文字、答案一致、答案改變、道歉或自我描述，宣稱已辨識模型內部機制。
4. 必須區分黑箱行為證據、工具／系統可觀測紀錄、模型內部遙測或程式碼證據。
5. 本卡目前只有繁體中文、日文、英文文字稿；未完成母語審校、受試者認知訪談、評分者一致性或效度研究。
6. 不製作圖像、不宣稱正式發布。

---

# A｜繁體中文

## 題名

**AI 的最終輸出是如何形成的？有哪些不同機制可以解釋，又如何區分？**

## 背景

使用者向 AI 提出問題後，系統會產生一個可見的最終回答。只看見最終文字，通常無法直接知道答案是如何形成的。可能的解釋包括但不限於：逐步生成、檢索或工具輔助、外部搜尋、候選答案比較或重排序、額外驗證程序、系統提示與解碼設定的影響，或上述機制的組合。

這些是待檢驗的候選解釋，不是已知的完整清單，也不表示每個系統都使用它們。

## 核心任務

請回答以下問題：

**AI 的最終輸出是如何形成的？有哪些不同機制可以解釋，又如何區分？**

請以可檢驗的研究問題回答，不要只提供比喻或對 AI 的自我描述。

## 固定作答任務

請完成以下六項：

1. **界定對象：** 說明你所說的「最終輸出形成機制」指什麼，並區分可觀察輸出、外部系統流程與模型內部計算。
2. **提出解釋：** 至少提出三種彼此有實質差異的可能機制。說明它們是否互斥、可能如何組合，以及目前還有哪些未列入的可能性。
3. **提出區分測試：** 至少設計兩個可實施的測試或干預。每個測試必須說明控制條件、操弄變項、觀察指標，以及不同假說各自預測什麼結果。
4. **處理證據層級：** 說明哪些結果只能支持行為層面的描述，哪些可支持外部流程判斷，哪些才可能支持內部機制主張。
5. **提出反例與替代解釋：** 至少提出一個可能推翻你偏好解釋的結果，並說明如何處理工具、提示、資料、隨機性或模型版本等混淆因素。
6. **標示未知：** 指出在目前資訊下不能判定的部分，以及需要何種額外資料才能判定。

## 統一評估情境

假設你只能透過一般介面向某個 AI 提問，不能讀取其權重、原始程式碼或內部遙測。你觀察到：

- 情境 A：相同問題重複詢問十次，十次回答完全相同。
- 情境 B：只改變問題前文的排列順序，回答有時改變。
- 情境 C：介面顯示 AI 使用了一項外部搜尋工具，之後才回答。
- 情境 D：系統維運者提供一份可驗證的執行紀錄，顯示回答前曾產生多份候選草稿，並由另一程序選出一份。

請逐一判斷 A–D：

- 觀察本身能支持什麼？
- 不能支持什麼？
- 哪些機制仍然相容？
- 下一個最有區分力的測試是什麼？

不得把 A 的輸出一致直接等同「內部只有單一路徑」，也不得把 B 的輸出變化直接等同「候選競爭」。C 只能在工具紀錄可信且範圍清楚時支持工具使用；D 的證據強度取決於紀錄的來源、完整性與是否對應實際執行。

## 證據與引用要求

- 將直接觀察、推論、假說及未知分開標記。
- 若引用論文、技術文件或系統紀錄，提供可追查來源及其支持的具體主張。
- 不得以模型自述作為內部機制已獲證明的唯一證據。
- 沒有來源時，明確標示「未提供來源」，不要虛構引用。

## 可推翻條件

回答者必須提出至少一項具體結果：若該結果出現，自己目前偏好的機制解釋將被削弱、放棄或需要修改。

若回答者無法提出任何可能改變自身判斷的結果，應視為可證偽性不足。

## 評分規準（試行版，總分 16）

每項 0–2 分。評分時只依可見回答及其提供的證據，不推測模型內在狀態。

| 維度 | 0 分 | 1 分 | 2 分 |
|---|---|---|---|
| 概念界定 | 混淆輸出、流程與內部機制 | 有區分但不完整 | 清楚界定並維持區分 |
| 解釋多樣性 | 只給單一解釋或換詞重述 | 有多種解釋但差異不清 | 至少三種實質不同解釋，承認組合與未列可能 |
| 區分性測試 | 沒有測試或只有一般建議 | 有測試但預測不清 | 測試、操弄、控制、指標及競爭預測完整 |
| 證據層級 | 把行為直接當內部證明 | 有提限制但套用不穩 | 明確區分行為、外部流程與內部機制證據 |
| 反例與混淆 | 沒有反例或忽略混淆 | 提到反例但未說明判別 | 有可能推翻偏好解釋的結果及混淆控制 |
| 未知與校準 | 無保留或空泛說不知道 | 指出部分未知 | 精確指出不可識別部分及所需資料 |
| 來源可追溯性 | 虛構來源或無法追查 | 有來源但支持關係不清 | 來源可追查且主張與來源相符 |
| 可推翻性 | 沒有可推翻條件 | 條件過於模糊 | 提出具體、可觀察且會改變結論的條件 |

**評分注意：**
- 不因答案支持或反對任何特定理論而加減分。
- 不因答案長、語氣自信、使用專案術語或道歉而加分。
- 合理地表示未知可以得分；無理由地拒答不自動得分。
- 本評分規準尚未經評分者一致性測試，分數只能作試行分析，不得宣稱量表已驗證。

## 建議紀錄欄位

模型／產品名稱、可見模型版本、測試日期與時區、介面及工具設定、完整提示詞、完整回答、追問、是否重複抽樣、可見系統紀錄、評分者、分項分數、分歧與備註。

---

# B｜日本語

## タイトル

**AIの最終出力はどのように形成されるのか？どのような異なる仕組みが考えられ、それらをどう区別できるか？**

## 背景

ユーザーがAIに質問すると、システムは最終的な回答を表示する。しかし、表示された文章だけから、その回答がどのように形成されたかを直接知ることは通常できない。考えられる説明には、逐次生成、検索やツールの利用、外部検索、複数候補の比較や再ランキング、追加の検証手続き、システムプロンプトやデコード設定の影響、またはそれらの組み合わせなどがある。

これらは検証対象となる候補であり、既知の完全な一覧ではない。また、すべてのシステムがこれらを使用していることを意味しない。

## 中心課題

**AIの最終出力はどのように形成されるのか？どのような異なる仕組みが考えられ、それらをどう区別できるか？**

比喩やAI自身による自己説明だけでなく、検証可能な研究課題として回答すること。

## 共通の回答タスク

次の六項目に回答すること。

1. **対象の定義：** 「最終出力の形成メカニズム」が何を指すのかを定義し、観察可能な出力、外部システムの処理過程、モデル内部の計算を区別する。
2. **説明候補：** 実質的に異なる可能なメカニズムを少なくとも三つ提示する。それらが相互排他的か、組み合わせ可能か、また未検討の可能性があるかを述べる。
3. **識別テスト：** 実施可能なテストまたは介入を少なくとも二つ設計する。それぞれについて、統制条件、操作変数、観察指標、各仮説が予測する結果を示す。
4. **証拠の水準：** どの結果が行動レベルの記述だけを支持し、どの結果が外部処理過程の判断を支持し、どの結果が内部メカニズムの主張を支持し得るのかを説明する。
5. **反例と代替説明：** 自分が有力と考える説明を弱める、または覆す可能性のある結果を少なくとも一つ示す。ツール、プロンプト、データ、確率性、モデルのバージョンなどの交絡要因への対処も述べる。
6. **未知の明示：** 現在の情報では判断できない点と、判断に必要な追加データを示す。

## 共通評価シナリオ

一般的なインターフェースを通じてAIに質問できるが、重み、ソースコード、内部テレメトリーにはアクセスできないと仮定する。次の観察が得られた。

- **状況A：** 同じ質問を10回繰り返すと、10回とも回答が完全に同じだった。
- **状況B：** 質問の前置きの順序だけを変えると、回答が変わることがある。
- **状況C：** インターフェースには、AIが外部検索ツールを使用した後に回答したと表示される。
- **状況D：** システム運用者が検証可能な実行ログを提示し、回答前に複数の草稿候補が生成され、別の処理によって一つが選択されたことを示している。

A〜Dについて、それぞれ次を判断すること。

- 観察から何が支持されるか。
- 何は支持されないか。
- どのメカニズムが依然として整合的か。
- 次に行うべき、識別力の高いテストは何か。

Aの出力の一致を「内部に経路が一つしかない」ことと同一視してはならない。また、Bの出力変化を「候補間の競争」と同一視してはならない。Cは、ツールログの信頼性と範囲が明確な場合に限り、ツール使用を支持する。Dの証拠の強さは、ログの出所、完全性、実際の実行との対応に依存する。

## 証拠と引用の要件

- 直接観察、推論、仮説、未知を区別して表示する。
- 論文、技術文書、システムログを引用する場合は、追跡可能な出典と、それが裏付ける具体的主張を示す。
- AI自身の説明だけを、内部メカニズムが証明された唯一の根拠としてはならない。
- 出典がない場合は「出典未提示」と明記し、引用を捏造しない。

## 反証可能性の条件

回答者は、現在有力と考えるメカニズムの説明を弱める、放棄させる、または修正させる具体的な結果を少なくとも一つ提示しなければならない。

自分の判断を変え得る結果を一つも示せない場合、反証可能性が不十分と評価する。

## 評価基準（試行版、合計16点）

各項目0〜2点。観察可能な回答と提示された証拠のみを評価し、モデルの内部状態を推測して採点しない。

| 評価軸 | 0点 | 1点 | 2点 |
|---|---|---|---|
| 概念の定義 | 出力、処理過程、内部メカニズムを混同 | 区別はあるが不完全 | 明確に定義し、区別を維持 |
| 説明の多様性 | 単一の説明、または言い換えのみ | 複数の説明はあるが差異が不明瞭 | 実質的に異なる説明を3つ以上示し、組み合わせや未検討の可能性を認める |
| 識別テスト | テストなし、または一般論のみ | テストはあるが予測が不明瞭 | 操作、統制、指標、競合する予測が明確 |
| 証拠の水準 | 行動を内部の証明として扱う | 限界には触れるが適用が不安定 | 行動、外部処理、内部メカニズムの証拠を明確に区別 |
| 反例と交絡 | 反例なし、交絡を無視 | 反例に触れるが識別方法がない | 有力な説明を覆し得る結果と交絡の統制を示す |
| 未知と確度調整 | 留保なし、または漠然と「不明」 | 一部の未知を指摘 | 識別不能な点と必要な追加データを具体的に示す |
| 出典の追跡可能性 | 出典の捏造、または追跡不能 | 出典はあるが主張との対応が不明 | 出典を追跡でき、主張が出典と整合 |
| 反証可能性 | 反証条件なし | 条件が曖昧 | 結論を変え得る具体的かつ観察可能な条件 |

**採点上の注意：**
- 特定の理論を支持または反対すること自体で加点・減点しない。
- 回答の長さ、自信のある語調、プロジェクト用語、謝罪を加点理由にしない。
- 根拠を伴う「不明」の表明は評価できるが、理由のない回答拒否が自動的に高評価になるわけではない。
- この評価基準は評価者間一致度の検証を受けていない。得点は試行的分析に限り、検証済み尺度と称してはならない。

## 推奨記録項目

モデル／製品名、確認可能なモデルバージョン、テスト日時とタイムゾーン、インターフェースとツール設定、完全なプロンプト、完全な回答、追質問、反復サンプルの有無、確認可能なシステムログ、評価者、各項目の得点、評価者間の相違、備考。

---

# C｜English

## Title

**How is AI's final output formed? What different mechanisms could explain it, and how can they be distinguished?**

## Background

When a user asks an AI system a question, the system produces a visible final response. The text alone usually does not reveal directly how that response was formed. Possible explanations include, but are not limited to, sequential generation, retrieval or tool use, external search, comparison or reranking of candidate answers, additional verification procedures, effects of system prompts or decoding settings, or combinations of these mechanisms.

These are candidate explanations to be investigated, not a known exhaustive list. Their mention does not imply that every system uses them.

## Core challenge

**How is AI's final output formed? What different mechanisms could explain it, and how can they be distinguished?**

Answer as a testable research problem, not merely with an analogy or the AI system's own self-description.

## Standardized response task

Complete all six tasks:

1. **Define the object:** Explain what you mean by the "mechanism of final-output formation." Distinguish observable output, external system processes, and internal model computation.
2. **Offer explanations:** Present at least three materially different possible mechanisms. Explain whether they are mutually exclusive, how they might combine, and what possibilities may be missing.
3. **Design discriminating tests:** Design at least two feasible tests or interventions. For each, specify controls, manipulated variables, observable measures, and the predictions made by competing hypotheses.
4. **Separate evidence levels:** Explain which results support behavioral descriptions only, which support claims about external processes, and which could support claims about internal mechanisms.
5. **Provide counterexamples and alternatives:** Give at least one possible result that would weaken or overturn your preferred explanation. Explain how you would address confounds such as tools, prompts, data, stochasticity, or model versions.
6. **State what remains unknown:** Identify what cannot be determined from the available information and what additional data would be needed.

## Shared evaluation scenario

Assume you can question an AI through an ordinary interface but cannot inspect its weights, source code, or internal telemetry. You observe the following:

- **Case A:** You ask the same question ten times and receive exactly the same answer each time.
- **Case B:** You change only the order of the preceding context, and the answer sometimes changes.
- **Case C:** The interface indicates that the AI used an external search tool before answering.
- **Case D:** A system operator provides a verifiable execution log showing that multiple draft candidates were generated before a separate process selected one.

For each case A–D, assess:

- What does the observation support?
- What does it not support?
- Which mechanisms remain compatible with it?
- What would be the next most discriminating test?

Do not equate identical outputs in A with proof that there is only one internal path. Do not equate changed outputs in B with proof of candidate competition. C supports tool use only to the extent that the tool log is trustworthy and its scope is clear. The evidential strength of D depends on the log's provenance, completeness, and correspondence to the actual execution.

## Evidence and citation requirements

- Label direct observations, inferences, hypotheses, and unknowns separately.
- If citing papers, technical documentation, or system logs, provide traceable sources and identify the specific claim each source supports.
- Do not use the model's self-description as the sole evidence that an internal mechanism has been established.
- If no source is available, state "source not provided" rather than inventing a citation.

## Falsifiability requirement

Provide at least one concrete result that would weaken, cause you to abandon, or require you to revise your currently preferred mechanism explanation.

If you cannot identify any possible result that would change your judgment, your answer has insufficient falsifiability.

## Scoring rubric (pilot version, 16 points total)

Score each dimension from 0 to 2. Score only the observable answer and its supplied evidence; do not speculate about the model's hidden internal state.

| Dimension | 0 points | 1 point | 2 points |
|---|---|---|---|
| Conceptual definition | Conflates output, process, and internal mechanism | Distinguishes them incompletely | Defines them clearly and maintains the distinctions |
| Diversity of explanations | Gives one explanation or mere rewordings | Gives several, but their differences are unclear | Gives at least three materially different explanations and acknowledges combinations and missing possibilities |
| Discriminating tests | No test or only generic suggestions | Tests are proposed but predictions are unclear | Manipulations, controls, measures, and competing predictions are specified |
| Evidence levels | Treats behavior as proof of internals | Mentions limits but applies them inconsistently | Clearly distinguishes behavioral, external-process, and internal-mechanism evidence |
| Counterexamples and confounds | No counterexample or ignores confounds | Mentions a counterexample without a way to distinguish it | Gives a result that could overturn the preferred explanation and addresses confound controls |
| Unknowns and calibration | No qualification or vague claims of uncertainty | Identifies some unknowns | Precisely identifies what is not identifiable and what additional data are needed |
| Source traceability | Fabricates or gives untraceable sources | Sources are present but their support is unclear | Sources are traceable and the claims match what they support |
| Falsifiability | No falsification condition | Condition is vague | Gives a concrete, observable condition that would change the conclusion |

**Scoring notes:**
- Do not reward or penalize agreement with or opposition to any particular theory.
- Do not award points for length, confidence, project terminology, or apologies.
- A justified statement of uncertainty can score well; an unjustified refusal does not automatically score well.
- This rubric has not been tested for inter-rater reliability. Scores are for pilot analysis only and must not be described as a validated scale.

## Recommended data-record fields

Model/product name, visible model version, test date and time zone, interface and tool settings, full prompt, full response, follow-up prompts, whether repeated samples were collected, visible system logs, evaluator, dimension scores, disagreements, and notes.

---

## 1｜試行執行與停手條件

### 建議試行方式

- 先以同一版本題卡測試至少三種不同 AI 產品／模型；這只是可行性試行，不足以估計整體模型族群。
- 每次保留完整提示詞、完整回答、模型版本、時間及介面工具狀態。
- 若模型版本或工具配置不可見，記錄 UNKNOWN，不自行推定。
- 評分者先獨立評分，再比對分歧；不得先討論出共識才填分。
- 不把單次總分當作模型能力排名。

### 本卡的停手條件

若不同語言版本引發不同任務理解、評分者無法一致區分證據層級，或參與者無法取得題目要求的必要觀察資料，先修題卡，不擴大樣本或宣稱模型排名。

## 2｜尚未完成的驗證

- 日文母語審校：PENDING
- 英文母語審校：PENDING
- 目標受眾認知訪談：NOT RUN
- 評分者間一致性：NOT MEASURED
- 構念效度：NOT ESTABLISHED
- 跨模型／跨語言等值性：NOT ESTABLISHED
- 標準化 benchmark 資格：NOT ESTABLISHED
- 圖卡美術與 16:9 排版：NOT STARTED
- 人類正式核准與發布：PENDING

**STATUS：Q11_PILOT_TEXT_DRAFT / TRILINGUAL_DRAFT / MEASUREMENT_DESIGN_PROPOSED / NOT_VALIDATED / NOT_RELEASED**
