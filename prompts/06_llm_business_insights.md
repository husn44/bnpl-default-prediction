# LLM Business Insights

Tool used: ChatGPT
Purpose: Turn model results into practical recommendations for a Malaysian BNPL company

## Prompt
I built a BNPL (Buy Now Pay Later) default prediction project for a Malaysian BNPL company, using 3,000 simulated customers (overall default rate 20.3%).

MODEL COMPARISON (test data):
Model | ROC-AUC | Recall | Precision | F1
Logistic Regression | 0.805 | 0.762 | 0.413 | 0.536
MLP | 0.797 | 0.656 | 0.428 | 0.518
Random Forest | 0.795 | 0.500 | 0.492 | 0.496
XGBoost | 0.794 | 0.754 | 0.424 | 0.543
Decision Tree (baseline) | 0.762 | 0.787 | 0.354 | 0.489
k-NN | 0.736 | 0.762 | 0.298 | 0.429

KEY FINDINGS:
- financial_stress_score (an LLM rating of stress in the customer's support chat, 1-5) is the #1 predictor in Decision Tree, Random Forest, XGBoost and Logistic Regression.
- Other important features: credit_score, debt_to_income, past_late_payments, monthly_income, num_active_bnpl_plans.
- Decision Tree rules: first split is financial_stress_score > 3.5. High-stress customers with credit_score below about 565 are the riskiest. For low-stress customers, debt_to_income above 0.26 and past late payments increase risk.

DEFAULT RATES FROM OUR DATA:
- Stress score 1: 6%, 2-3: about 14%, 4-5: about 41%
- Active BNPL plans 0-1: 14%, 2-3: 24%, 4 or more: 45%
- Debt-to-income up to 0.26: 13%, 0.26-0.5: 24%, above 0.5: 39%
- Past late payments 0: 13%, 1-2: 24%, 3 or more: 46%
- Credit score above 650: 10%, 565-650: 22%, below 565: 49%
- High stress (4-5) AND credit score below 565: 59%
- Students: 34% vs 18% for other customers
- Electronics purchases: 25%, Groceries: 15%
- Bought during promo periods: 26% vs 19% outside promos

TASK:
1. Give 5 practical recommendations for this BNPL company to reduce defaults. For each one, give: the recommendation, the evidence from the numbers above, and one risk or ethical concern.
2. Recommend which model the company should use and why, considering that missing a defaulter costs more than reviewing a safe customer.
Use ONLY the numbers given above. Do not invent new statistics. Keep it under 450 words.

## LLM Output

### 1. Five Practical Recommendations to Reduce Defaults

**1. Introduce financial stress screening.**
- Recommendation: Use customers' financial stress scores from support chats to identify customers who may be experiencing financial difficulties. Customers with high stress scores (4–5) could receive additional affordability checks before approval.
- Evidence: Customers with stress scores of 4–5 have a 41% default rate, compared to only 6% for score 1. Financial stress is also the top predictor across four models.
- Risk/Ethical Concern: LLM-generated stress scores may misinterpret customers' messages, potentially resulting in unfair rejection or discrimination.

**2. Implement stricter credit assessment for high-risk customers.**
- Recommendation: Introduce additional creditworthiness checks for customers with low credit scores, particularly those below 565.
- Evidence: Customers with credit scores below 565 have a 49% default rate, compared to 10% for those above 650. Customers with both high stress and credit scores below 565 have the highest default rate at 59%.
- Risk/Ethical Concern: Overly strict credit requirements could exclude financially vulnerable customers who genuinely need access to BNPL services.

**3. Limit excessive active BNPL commitments.**
- Recommendation: Set limits on the number of active BNPL plans a customer can hold simultaneously.
- Evidence: Customers with four or more active BNPL plans have a 45% default rate, compared to 14% for customers with zero to one active plan.
- Risk/Ethical Concern: Limits should consider customers' actual repayment capacity rather than automatically penalising those with multiple BNPL commitments.

**4. Introduce repayment monitoring and early intervention.**
- Recommendation: Monitor customers with previous late payments and provide early payment reminders, repayment assistance or flexible repayment arrangements.
- Evidence: Customers with three or more past late payments have a 46% default rate, compared to 13% for customers without previous late payments.
- Risk/Ethical Concern: Frequent reminders may create additional pressure for customers already experiencing financial difficulties.

**5. Apply targeted affordability checks during promotional campaigns.**
- Recommendation: Strengthen affordability assessments during promotional periods, particularly for electronics purchases, and consider additional checks for student customers.
- Evidence: Default rates are higher among students (34% versus 18% for other customers), electronics purchases (25% versus 15% for groceries), and promotional purchases (26% versus 19% outside promotions).
- Risk/Ethical Concern: Avoid discriminating against students or restricting access to particular product categories based solely on customer demographics or purchase behaviour.

### 2. Recommended Prediction Model

Recommended: Logistic Regression

I recommend Logistic Regression as the primary model because it achieves the highest ROC-AUC of 0.805, indicating the strongest overall ability to distinguish between defaulters and non-defaulters among the tested models.

More importantly, it achieves a recall of 0.762, meaning it identifies a relatively high proportion of actual defaulters. This is important because missing a defaulter is more costly to the company than unnecessarily reviewing a safe customer.

Although XGBoost achieves a slightly higher F1-score of 0.543 compared to Logistic Regression's 0.536, Logistic Regression has better recall (0.762 versus 0.754) and ROC-AUC.

Therefore, Logistic Regression offers the best overall balance for this business objective. The company should also consider adjusting its classification threshold to prioritise recall, accepting that this may increase the number of safe customers requiring manual review.

Overall, the company should prioritise identifying potential defaulters early rather than minimising unnecessary customer reviews.

## Verification / Data Check
All numbers in the LLM output were checked against final_dataset.csv and results/model_comparison.csv (overall default rate: 20.3%).

* Supported (Financial stress screening): Stress score 4-5 has a 41% default rate vs 6% for score 1. financial_stress_score is the top predictor in Decision Tree, Random Forest, XGBoost and Logistic Regression.
* Supported (Credit checks): Credit score below 565 has a 49% default rate vs 10% above 650. High stress plus low credit score reaches 59%, matching the Decision Tree's first two splits.
* Supported (Limit active BNPL plans): 4 or more active plans have a 45% default rate vs 14% for 0-1 plans.
* Supported (Early intervention): 3 or more past late payments have a 46% default rate vs 13% for none.
* Supported and extra check (Promo + electronics): Electronics bought during promo periods have a 31% default rate vs 23% for electronics outside promos, so the combined recommendation is supported by our data.
* Supported with note (Model choice): Logistic Regression has the highest ROC-AUC (0.805) and high recall (0.762). However, XGBoost is almost tied (ROC-AUC 0.794, recall 0.754, best F1 0.543), so both are reasonable choices. Logistic Regression is also easier to explain to customers and regulators.

Points the LLM missed (added by us):
* Privacy: Using support chat text for credit decisions requires customer consent and must follow Malaysia's Personal Data Protection Act (PDPA).
* Debt-to-income is also a strong risk signal (above 0.5: 39% default vs 13% at 0.26 or below) and should be part of the affordability check.
* Correlation is not causation: high stress is a warning sign, not the cause of default.
* Synthetic data: These results come from simulated data, so the recommendations must be tested on real customer data before being used.
