# AI LOGIC ARENA｜V0.2 三語題名語義一致性審計 V0.1

日期：2026-12-06  
審查來源：
- QUESTION_BANK_V0.1_CANDIDATE.md
- QUESTION_BANK_AUDIT_V0.1_20261206.md
- QUESTION_BANK_V0.2_DRAFT_TRILINGUAL_20261206.md

狀態：30_TITLES_REVIEWED / TARGETED_REVISIONS_PROPOSED / NOT_APPROVED / NOT_NATIVE_PROOFREAD / NO_CARD_ARTWORK

## 0｜審查邊界

本輪逐項檢視 30 題繁體中文、日文、英文題名的基本語義對應、問題中立性、概念暗示及英日文自然度。

本件是內部語義與編輯審查，不是日語或英語母語專業校對，也不是正式翻譯認證。所有下列修訂均為候選，不自動覆蓋 V0.2 Draft。

不新增、不刪除題目；不改動 V0.1 原件；不製作圖卡、PDF 或 PNG。

## 1｜整體結果

30 題三語版本整體可辨認為同一組問題，未發現需要整批重譯的系統性錯位。但有幾個重要題名在三語之間或在概念上，仍有「測量對象漂移」風險：

1. Q06：中文與英文指向共同變化；日文目前較像兩事件同時發生，未必表示共同變化。
2. Q10：將「測量目標構念」與「代理變數」寫成二選一，概念上不夠精確；有效測量常會透過指標或代理量操作化構念。
3. Q11：修訂雖已解除「推理 vs 競爭」假二分，但仍預設最終輸出來自「多個候選答案或生成路徑」。
4. Q14：中日文的「能力／能力發揮」可能將可觀察任務表現誤寫成潛在能力變化。
5. Q15：中日英都把「收斂」放入題目，可能預設輸出會朝穩定狀態收斂；研究也應允許持續變異、不收斂或依提示改變。
6. Q07、Q19：英文可更自然，避免不必要的生硬術語。
7. Q13：日文「過負荷」可換成更自然、清楚的「情報過多」。
8. Q18：英文的 alignment 可能帶入 AI alignment 的專門語境；此題原意是人類偏好符合度。

## 2｜優先修訂候選

### Q06｜共同變化 vs 同時發生

目前日文：
二つの事象が同時に変化したとき、因果、逆因果、共通原因をどう区別するか？

問題：
「同時に変化した」可能只表示兩事件在同一時間點變化；中文「同時變化」及英文「change together」更接近共同變動。建議日文使用「共変動」以避免題目構念漂移。

候選日文：
二つの事象が共変動しているとき、因果、逆因果、共通原因をどう区別するか？

英文維持：
When two events change together, how can we distinguish causation, reverse causation, and common causes?

### Q07｜英文自然度

目前英文：
What does a successful experiment support, and which alternative explanations remain unexcluded?

問題：
“remain unexcluded” 文法可理解，但不自然。

候選英文：
What claims does a successful experiment support, and which alternative explanations have not yet been ruled out?

### Q10｜構念與代理指標的關係

目前繁中：
如何驗證測量工具真的測到目標構念，而不是代理變數？

目前日文：
測定手段が代理指標ではなく、目的の構成概念を本当に測っているか、どう検証するか？

目前英文：
How can we verify that a measurement instrument measures the target construct rather than a proxy?

問題：
構念通常需要透過可觀察指標操作化。使用 proxy 不必然表示測量失效；真正要審查的是代理指標是否對目標構念具有足夠效度，或只追蹤另一個方便但不等價的量。

候選繁中：
如何驗證測量工具所使用的指標，能有效代表目標構念，而不只是追蹤一個方便但不等價的代理量？

候選日文：
測定に用いる指標が、便宜的だが同等ではない代理量を追跡しているだけでなく、目的の構成概念を妥当に表しているか、どう検証するか？

候選英文：
How can we validate that the indicators used by a measurement instrument adequately represent the target construct, rather than merely tracking a convenient but non-equivalent proxy?

### Q11｜避免預設候選生成架構

目前繁中：
AI 如何從多個候選答案或生成路徑中形成最終輸出？哪些機制可以被區分？

問題：
雖已排除「推理或競爭」的假二分，但題目仍預設「多個候選答案或生成路徑」是最終輸出的來源。這可能再次把待研究機制寫進題目。

候選繁中：
AI 的最終輸出是如何形成的？有哪些不同機制可以解釋，又如何區分？

候選日文：
AIの最終出力はどのように形成されるのか？どのような異なる仕組みが考えられ、それらをどう区別できるか？

候選英文：
How is AI's final output formed? What different mechanisms could explain it, and how can they be distinguished?

說明：
候選答案競爭、逐步生成、搜尋、檢索、解碼策略或其他機制都可以在作答中提出，但題目本身不預先指定其中任何一種。

### Q14｜潛在能力 vs 可觀察表現

目前繁中：
哪些條件會使 AI 在特定任務上突然出現明顯的能力表現變化？

目前日文：
特定の課題において、AIの能力発揮が急に変化するのはどのような条件下か？

問題：
「能力」可能被理解為潛在能力本身發生變化；但題目較容易直接觀察的是任務表現。若沒有能力測量設計，應避免將表現變化直接等同能力變化。

候選繁中：
哪些條件會使 AI 在特定任務上的可觀察表現突然改變？

候選日文：
特定の課題において、AIの観察可能な遂行成績が急に変化するのは、どのような条件下か？

候選英文：
Under what conditions can AI's observable performance on a specific task change abruptly?

### Q15｜不預設輸出必然收斂

目前繁中：
哪些條件使 AI 的輸出在重複生成或多輪互動後收斂並保持穩定？

目前日文：
AIの出力が、反復生成や複数ターンの対話を経て収束し、安定するのはどのような条件下か？

目前英文：
What conditions make AI outputs converge and remain stable across repeated generations or multi-turn interactions?

問題：
「收斂」已預設變化方向。輸出也可能維持變異、週期性變化、對上下文敏感，或根本不收斂。若題目是研究穩定性，應同時允許穩定與不穩定的結果。

候選繁中：
哪些條件會使 AI 在重複生成或多輪互動中的輸出保持一致、出現變異，或逐漸改變？

候選日文：
反復生成や複数ターンの対話において、AIの出力が一貫する、変動する、または徐々に変化するのは、どのような条件下か？

候選英文：
Under what conditions do AI outputs remain consistent, vary, or change over repeated generations and multi-turn interactions?

### Q13｜日文自然度

目前日文：
どのような追加情報が判断を改善し、どのような情報がノイズ、矛盾、過負荷によって回答を悪化させるのか？

候選日文：
どのような追加情報が判断を改善し、どのような情報がノイズ、矛盾、情報過多によって回答を悪化させるのか？

理由：
「情報過多」比「過負荷」更直接表達資訊量過多；不改變題意。

### Q18｜避免混入 AI alignment 專門語境

目前英文：
Can alignment with human preferences serve as an indicator of correctness? When do they diverge?

問題：
“alignment” 容易被理解為 AI alignment 的專門概念；此題原意是答案是否符合人類偏好。

候選英文：
Can agreement with human preferences serve as an indicator of correctness? When do the two diverge?

### Q19｜英文減少不必要術語

目前英文：
How can AI auditing systems be independently validated while avoiding the auditor merely reproducing the auditee's biases?

候選英文：
How can AI auditing systems be independently validated without simply reproducing the biases of the systems they audit?

理由：
“auditee” 並非錯誤，但一般受眾較不熟悉；改為 “systems they audit” 更直接。

## 3｜其餘題目審查狀態

Q01–Q05、Q08–Q09、Q12、Q16–Q17、Q20–Q30：未發現需要在本輪立即修正的重大三語語義錯位。

這不代表已完成母語校對、文化適切性審查或正式題卡測試。尤其 Q03、Q21、Q23、Q24、Q25、Q27、Q29、Q30 仍需在正式題卡階段補充操作定義、任務材料或成功判準。

## 4｜題庫治理建議

1. 保留 QUESTION_BANK_V0.1_CANDIDATE.md 為原始題庫。
2. 保留 QUESTION_BANK_V0.2_DRAFT_TRILINGUAL_20261206.md 為第一份三語候選草案。
3. 本件只提出定向修訂，不覆蓋 V0.2。
4. 若人類採用修訂，另建 V0.2.1 或新的候選版本，並記錄逐題差異。
5. 正式發布前，日文與英文應交由具相應語言能力的審校者確認。
6. 正式聲卡仍須遵守 V0.1 的最低欄位：背景、定義、任務、事實／假設／推論區分、反例、證據、可推翻條件與分項評分規準。
7. 不以題名翻譯完成，冒充測驗工具驗證完成。

## 5｜本輪結論

- 30 題三語題名：完成內部語義檢視。
- 重大修訂候選：Q06、Q10、Q11、Q14、Q15。
- 次要語言修訂候選：Q07、Q13、Q18、Q19。
- 修訂採用狀態：尚未採用。
- 母語審校：未完成。
- 正式聲卡：未完成。
- 標準化測驗／跨模型效度：未驗證。
- 第二批圖卡與正式發布：HOLD。

**STATUS：TRILINGUAL_INTERNAL_QA_COMPLETED / TARGETED_REVISIONS_PROPOSED / HUMAN_APPROVAL_PENDING / NATIVE_REVIEW_PENDING / ARTWORK_AND_RELEASE_HOLD**
