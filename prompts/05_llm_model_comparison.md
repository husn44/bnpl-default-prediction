# LLM summary of model comparison

## Prompt
I am working on a data mining project that predicts Buy Now Pay Later (BNPL) default for Malaysian customers. About 20% of customers default. We trained 6 models on the same 80/20 split; the Decision Tree is the baseline. Here is the comparison table on the test data (600 customers, 122 defaulters):

| model                   | accuracy | precision | recall | f1    | roc_auc |
| ----------------------- | -------- | --------- | ------ | ----- | ------- |
| LogisticRegression      | 0.732    | 0.413     | 0.762  | 0.536 | 0.805   |
| MLP                     | 0.752    | 0.428     | 0.656  | 0.518 | 0.797   |
| RandomForest            | 0.793    | 0.492     | 0.500  | 0.496 | 0.795   |
| XGBoost                 | 0.742    | 0.424     | 0.754  | 0.543 | 0.794   |
| DecisionTree (baseline) | 0.665    | 0.354     | 0.787  | 0.489 | 0.762   |
| KNN                     | 0.587    | 0.298     | 0.762  | 0.429 | 0.736   |

Which model is best for predicting BNPL default, and why? Consider the trade-off between Recall (catching defaulters) and Precision (avoiding false alarms) from a BNPL company's point of view. How much better is the best model than the Decision Tree baseline? Keep the answer under 250 words.

## Answer 1: ChatGPT
**Logistic Regression is the best model for predicting BNPL default**, as it provides the strongest balance between Recall, Precision and overall predictive performance.

From a BNPL company's perspective, Recall is particularly important because failing to identify customers who will default could result in financial losses. Logistic Regression achieves the highest ROC-AUC of **0.805** and a Recall of **0.762**, meaning it correctly identifies approximately 76.2% of actual defaulters. Its Precision of **0.413** indicates that 41.3% of customers predicted to default actually default. Although this results in some false alarms, it allows the company to detect more potential defaulters and take preventive measures.

Compared to the Decision Tree baseline, Logistic Regression shows:

- **Accuracy:** Improved from 66.5% to 73.2% (+6.7 percentage points).
- **Precision:** Improved from 35.4% to 41.3% (+5.9 percentage points).
- **Recall:** Decreased slightly from 78.7% to 76.2% (-2.5 percentage points).
- **F1-score:** Improved from 0.489 to 0.536 (+0.047).
- **ROC-AUC:** Improved from 0.762 to 0.805 (+0.043).

Overall, Logistic Regression performs better than the baseline across most evaluation metrics while maintaining a relatively high Recall. Although the Decision Tree catches slightly more defaulters, Logistic Regression offers a better balance by reducing false alarms without sacrificing much detection capability. Therefore, it is the most suitable model for BNPL default prediction.

## Answer 2: Claude
**XGBoost is the best choice**, with Logistic Regression a very close second.

**Why XGBoost**

In BNPL, a missed defaulter is a direct loss: the company has already paid the merchant. A false alarm costs less, usually a declined sale or an extra check. So recall matters most. But if precision is too low, too many good customers get rejected.

XGBoost has the **highest F1 (0.543)**, which means it balances the two best:

- It catches about **92 of the 122 defaulters** (recall 0.754).
- It has about **125 false alarms**, compared with about 175 for the Decision Tree.

Random Forest has the highest accuracy (0.793), but it misses half the defaulters (recall 0.500). Accuracy looks good here only because 80% of customers don't default. KNN and the Decision Tree have high recall but flag far too many good customers.

Logistic Regression is nearly tied. It has the highest ROC-AUC (0.805), it catches one more defaulter than XGBoost, and it is easier to explain to regulators. If interpretability matters most, it is a fair pick.

**Improvement over the Decision Tree baseline**

| Metric | DT | XGBoost | Change |
|---|---|---|---|
| F1 | 0.489 | 0.543 | +0.054 (+11%) |
| Precision | 0.354 | 0.424 | +0.070 (+20%) |
| ROC-AUC | 0.762 | 0.794 | +0.032 (+4%) |
| Accuracy | 0.665 | 0.742 | +7.7 points |
| Recall | 0.787 | 0.754 | −0.033 |

In short, XGBoost misses about 4 more defaulters than the Decision Tree. In return, it wrongly flags about 50 fewer good customers. For a BNPL company, that is a good trade.

## Checking
- All numbers in both answers were checked against results/model_comparison.csv and the confusion matrices. They are correct.
- The two LLMs disagreed on the best model: Claude chose XGBoost (highest F1, 0.543), ChatGPT chose Logistic Regression (highest ROC-AUC, 0.805). Both are supported by the data, because the two models are almost tied: LR catches 93 of 122 defaulters, XGBoost catches 92.
- ChatGPT's claim that LR has the "strongest balance between Recall and Precision" is slightly overstated, since XGBoost has a higher F1-score. ChatGPT also did not compare LR with the other models, only with the baseline.
- Claude's points about regulators and merchant payments are general domain knowledge, not results from our data. Compared with the Decision Tree, XGBoost misses only about 4 more defaulters but produces about 50 fewer false alarms.
- Final decision: we report Logistic Regression as the best model by ROC-AUC (the metric used for tuning), with XGBoost as an equally strong alternative.
