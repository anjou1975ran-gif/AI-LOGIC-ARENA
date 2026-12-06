# AI LOGIC ARENA｜題庫 V0.2 三語修訂草案

日期：2026-12-06  
來源：QUESTION_BANK_V0.1_CANDIDATE.md；QUESTION_BANK_AUDIT_V0.1_20261206.md  
狀態：DRAFT / 30_EXISTING_TITLES_ONLY / NOT_APPROVED / NOT_RELEASED

## 0｜版本邊界

- 本草案只處理 V0.1 已有的 30 題，不新增、不刪除題目。
- V0.1 原始題名完整保留於本文件，修訂題名是候選，不代表已採用。
- 三語同步：繁體中文、日文、英文。
- 本文件只是題名層，不等於 30 張正式聲卡、已驗證競賽題或標準化測驗。
- 第一批十張 Logic Cards 不變；本輪不製作第二批圖卡。
- 不修圖、不改寫既有圖片、不輸出 PDF／PNG；正式美術與發布維持 HOLD。
- 任何正式聲卡仍需逐題補背景、定義、任務、反例、證據、可推翻條件與分項評分規準。

## 1｜題庫題名

### A｜AI 知識與認知盲區（01–05）

| 編號 | V0.1 原始題名（繁中） | V0.2 候選修訂（繁中） | 日本語（候選） | English (candidate) |
|---:|---|---|---|---|
| 01 | 十個 AI 都同意，答案就是真的嗎？ | 多個 AI 給出相同答案，何時提高可信度，何時只是共同偏誤？ | 複数のAIが同じ答えを出したとき、信頼性が高まるのはどんな場合で、共通の偏りにすぎないのはどんな場合か？ | When does agreement among multiple AI systems increase confidence, and when does it merely reflect shared bias? |
| 02 | AI 如何發現自己根本沒想到的假說？ | 如何設計方法，讓 AI 提出並檢驗原候選集合之外的假說？ | AIが最初の候補集合の外にある仮説を提案し、検証できるようにするには、どのような方法を設計すればよいか？ | How can we design methods that let AI propose and test hypotheses outside its initial candidate set? |
| 03 | AI 真的學會新技能了嗎？ | AI 是否形成可遷移的新能力？如何排除記憶、提示模仿與資料洩漏？ | AIは新しい能力を獲得し、それを未知の課題へ転移できるのか？記憶、プロンプト模倣、データ漏洩をどう排除するか？ | Has AI acquired a transferable new capability? How can we rule out memorization, prompt imitation, and data leakage? |
| 04 | 預測世界，等於理解世界嗎？ | 預測準確度能否作為理解的證據？還需要哪些檢驗？ | 予測精度は理解の証拠になるのか？ほかにどのような検証が必要か？ | Can predictive accuracy count as evidence of understanding? What additional tests are needed? |
| 05 | 看不見 AI 內部，就不能知道它怎麼運作嗎？ | 無法直接存取模型內部時，可以用哪些外部測試推斷其運作機制？ | モデル内部へ直接アクセスできない場合、どのような外部テストから動作の仕組みを推測できるか？ | When direct access to a model's internals is unavailable, what external tests can help infer how it works? |

### B｜科學、因果與證據（06–10）

| 編號 | V0.1 原始題名（繁中） | V0.2 候選修訂（繁中） | 日本語（候選） | English (candidate) |
|---:|---|---|---|---|
| 06 | 兩件事同時發生，誰造成誰？ | 觀察到兩件事同時變化時，如何區分因果、反向因果與共同原因？ | 二つの事象が同時に変化したとき、因果、逆因果、共通原因をどう区別するか？ | When two events change together, how can we distinguish causation, reverse causation, and common causes? |
| 07 | 實驗成功，就證明理論正確嗎？ | 一次實驗成功支持了哪些主張？仍有哪些替代解釋未被排除？ | 一度の実験成功はどの主張を支持するのか？どのような代替説明がまだ排除されていないか？ | What does a successful experiment support, and which alternative explanations remain unexcluded? |
| 08 | 沒有找到證據，等於證明不存在嗎？ | 未觀察到證據時，如何判斷是不存在、檢測力不足或測量錯誤？ | 証拠が観察されなかったとき、それが不存在、検出力不足、測定誤差のどれによるものか、どう判断するか？ | When no evidence is observed, how can we distinguish nonexistence from insufficient detection power or measurement error? |
| 09 | 所有假說都錯了，該怎麼辦？ | 現有候選假說都無法解釋資料時，如何擴展或重建假說集合？ | 既存の候補仮説がどれもデータを説明できないとき、仮説集合をどう拡張・再構築するか？ | When current candidate hypotheses fail to explain the data, how should we expand or rebuild the hypothesis set? |
| 10 | 你測量到的，真的是你想測量的東西嗎？ | 如何驗證測量工具真的測到目標構念，而不是代理變數？ | 測定手段が代理指標ではなく、目的の構成概念を本当に測っているか、どう検証するか？ | How can we verify that a measurement instrument measures the target construct rather than a proxy? |

### C｜生成、競爭與解答機制（11–15）

| 編號 | V0.1 原始題名（繁中） | V0.2 候選修訂（繁中） | 日本語（候選） | English (candidate) |
|---:|---|---|---|---|
| 11 | AI 的答案，是推理出來的還是競爭出來的？ | AI 如何從多個候選答案或生成路徑中形成最終輸出？哪些機制可以被區分？ | AIは複数の候補回答や生成経路から、どのように最終出力を形成するのか？どのような仕組みを区別できるか？ | How does AI form a final output from multiple candidate answers or generation paths? Which mechanisms can be distinguished? |
| 12 | 問題還沒問對，答案怎麼可能正確？ | 如何判斷問題的定義、前提或目標需要重新設定？ | 問題の定義、前提、目標を見直す必要があるかどうか、どう判断するか？ | How can we determine whether a question's definitions, premises, or goals need to be revised? |
| 13 | 為什麼更多資訊，有時反而讓答案更差？ | 哪些新增資訊改善判斷，哪些會因噪聲、衝突或過載使答案變差？ | どのような追加情報が判断を改善し、どのような情報がノイズ、矛盾、過負荷によって回答を悪化させるのか？ | Which additional information improves judgment, and which worsens it through noise, conflict, or overload? |
| 14 | AI 為什麼可能突然開竅？ | 哪些條件會使 AI 在特定任務上突然出現明顯的能力表現變化？ | 特定の課題において、AIの能力発揮が急に変化するのはどのような条件下か？ | What conditions can cause a sudden change in AI's performance on a specific task? |
| 15 | 一個答案為什麼會穩定下來？ | 哪些條件使 AI 的輸出在重複生成或多輪互動後收斂並保持穩定？ | AIの出力が、反復生成や複数ターンの対話を経て収束し、安定するのはどのような条件下か？ | What conditions make AI outputs converge and remain stable across repeated generations or multi-turn interactions? |

### D｜AI 治理與責任（16–20）

| 編號 | V0.1 原始題名（繁中） | V0.2 候選修訂（繁中） | 日本語（候選） | English (candidate) |
|---:|---|---|---|---|
| 16 | AI 給了建議，誰該負責？ | AI 建議造成損害時，責任如何依決策權、可預見性與控制能力分配？ | AIの助言が損害を生んだ場合、意思決定権、予見可能性、制御能力に応じて責任をどう配分するか？ | When an AI recommendation causes harm, how should responsibility be allocated according to decision authority, foreseeability, and control? |
| 17 | AI 得到高分，就代表真的學會了嗎？ | 基準測試高分能在多大程度上預測未見任務的表現？ | ベンチマークでの高得点は、未知の課題での性能をどの程度予測できるか？ | How well do benchmark scores predict performance on unseen tasks? |
| 18 | 符合人類喜好，就代表答案正確嗎？ | 人類偏好符合度能否作為正確性指標？何時兩者會分離？ | 人間の好みに合うことは正しさの指標になるのか？両者が分離するのはどのような場合か？ | Can alignment with human preferences serve as an indicator of correctness? When do they diverge? |
| 19 | 誰來審計審計 AI 的 AI？ | AI 審計系統如何被獨立驗證，並避免審計者只複製被審計者的偏誤？ | AI監査システムをどう独立に検証し、監査者が被監査者の偏りを再生産することを防ぐか？ | How can AI auditing systems be independently validated while avoiding the auditor merely reproducing the auditee's biases? |
| 20 | AI 是真的有能力，還是學會了表演能力？ | 如何區分 AI 的可重現能力、任務表現與迎合性／表演性輸出？ | AIの再現可能な能力、課題上の性能、迎合的・演出的な出力をどう区別するか？ | How can we distinguish AI's reproducible capabilities, task performance, and sycophantic or performative outputs? |

### E｜跨學科與人類思考（21–25）

| 編號 | V0.1 原始題名（繁中） | V0.2 候選修訂（繁中） | 日本語（候選） | English (candidate) |
|---:|---|---|---|---|
| 21 | 同一個問題，換一門學科就有不同答案嗎？ | 同一問題在不同學科中，哪些差異來自問題定義，哪些來自解釋框架？ | 同じ問題を異なる学問分野で扱うとき、違いは問題定義によるのか、説明枠組みによるのか？ | Across disciplines, which differences come from problem definitions and which from explanatory frameworks? |
| 22 | 團隊意見一致，是團隊合作成功嗎？ | 團隊共識何時反映有效協作，何時只是從眾或資訊級聯？ | チームの合意は、いつ有効な協働を示し、いつ同調や情報カスケードにすぎないのか？ | When does team consensus reflect effective collaboration, and when is it conformity or an information cascade? |
| 23 | 知識很多，為什麼不一定會創新？ | 知識累積在什麼條件下促進創新，又在什麼條件下造成路徑依賴？ | 知識の蓄積はどのような条件でイノベーションを促進し、どのような条件で経路依存を生むのか？ | Under what conditions does accumulated knowledge foster innovation, and when does it create path dependence? |
| 24 | 如果每條路都合理，如何選擇？ | 多個方案都合理時，如何依目標、風險、可逆性與證據作選擇？ | 複数の選択肢が合理的なとき、目標、リスク、可逆性、証拠に基づいてどう選ぶか？ | When multiple options are reasonable, how should we choose based on goals, risks, reversibility, and evidence? |
| 25 | 兩個完全不同領域，能不能產生第三種方法？ | 兩個領域的概念如何經過嚴格映射，形成可驗證的新方法？ | 異なる二つの分野の概念を厳密に対応づけ、検証可能な新しい方法を生み出すにはどうすればよいか？ | How can concepts from two fields be mapped rigorously to produce a testable new method? |

### F｜未知與未來（26–30）

| 編號 | V0.1 原始題名（繁中） | V0.2 候選修訂（繁中） | 日本語（候選） | English (candidate) |
|---:|---|---|---|---|
| 26 | 如果不知道自己不知道什麼，怎麼開始研究？ | 資料不足且未知缺口也不明時，研究者如何系統性擴展假說空間？ | データが不足し、何が欠けているかさえ分からないとき、研究者はどう仮説空間を体系的に広げるか？ | When data are insufficient and even the gaps are unknown, how can researchers systematically expand the hypothesis space? |
| 27 | 記憶消失了，能力為什麼可能還在？ | 對話記憶或外部記錄被移除後，哪些能力仍由模型參數保留？如何區分？ | 会話記憶や外部記録を取り除いた後も、どの能力がモデルのパラメータに残るのか？どう区別するか？ | After conversational memory or external records are removed, which capabilities remain in model parameters, and how can we distinguish them? |
| 28 | AI 一直吃自己的資料，最後一定會崩潰嗎？ | 在什麼條件下，反覆使用合成資料訓練會造成性能退化？何時不會？ | 合成データを繰り返し学習に使うと、どのような条件で性能が劣化し、どのような条件では劣化しないのか？ | Under what conditions does repeated training on synthetic data cause performance degradation, and when does it not? |
| 29 | AI 可以自己形成研究方向嗎？ | AI 能否自行提出研究問題、設計方法、取得資料並修正方向？各環節需要哪些條件與授權？ | AIは研究課題を提案し、方法を設計し、データを取得し、方針を修正できるのか？各段階にどのような条件と権限が必要か？ | Can AI independently propose research questions, design methods, obtain data, and revise its direction? What conditions and authorizations does each step require? |
| 30 | 如果我們目前的整套理論都錯了呢？ | 若支撐目前理論的核心假設被推翻，如何重建研究框架並檢驗替代理論？ | 現在の理論を支える核心的な仮定が覆された場合、研究枠組みをどう再構築し、代替理論をどう検証するか？ | If a core assumption supporting the current theory is overturned, how can we rebuild the research framework and test alternatives? |

## 2｜修訂類型與候選狀態

- 保留入口、主要補任務定義：01、04、06、07、08、10、13、16、18、22、24。
- 需要明確拆分重疊構念：02、03、09、12、15、17、21、26、27、29、30。
- 需要消除假二分／預設答案：11、20、28。
- 需要減少擬人化或抽象語句：05、14、19、23、25。

以上只是編輯分類，不是題目優先級或科學重要性的排序。

## 3｜變更紀錄

- V0.1｜2026-12-05：原始 30 題候選清單。
- V0.2 Draft｜2026-12-06：保留原題名，提出 30 題三語候選修訂；沒有新增或刪除題目；未批准、未發布、未製作圖卡。

**STATUS：30_EXISTING_TITLES / TRILINGUAL_DRAFT_READY / HUMAN_APPROVAL_PENDING / NO_NEW_CANDIDATES / ARTWORK_AND_RELEASE_HOLD**
