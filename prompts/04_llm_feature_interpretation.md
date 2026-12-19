# LLM Feature Interpretation

## Prompt
I am building a BNPL (Buy Now Pay Later) default prediction model in Malaysia using Random Forest and XGBoost. Below are the Top 10 most important features and their importance scores from both tuned models:

**Random Forest Top 10:**
1. financial_stress_score: 0.1390
2. credit_score: 0.1166
3. debt_to_income: 0.1005
4. monthly_income: 0.0672
5. sentiment_score: 0.0503
6. existing_monthly_debt: 0.0491
7. past_late_payments: 0.0445
8. app_logins_per_week: 0.0442
9. instalment_amount: 0.0434
10. purchase_amount: 0.0428

**XGBoost Top 10:**
1. financial_stress_score: 0.3225
2. merchant_category_Electronics: 0.0590
3. past_late_payments: 0.0350
4. credit_score: 0.0347
5. monthly_income: 0.0333
6. app_logins_per_week: 0.0288
7. debt_to_income: 0.0283
8. bnpl_provider_Boost PayFlex: 0.0233
9. merchant_category_Groceries: 0.0232
10. is_promo_period: 0.0232

In simple business terms, explain why each key group of features predicts BNPL default, and highlight what the difference between Random Forest and XGBoost tells a lending team.

## LLM Output
In business terms, your models show that BNPL default risk is driven by three main dimensions:

1. **Psychological & Cash-Flow Distress (AI/LLM Features)**
  - **`financial_stress_score` (#1 in both models):** Measures how stressed or financially stretched a customer sounds in text/feedback. High stress directly reflects difficulty making ends meet, making it the strongest early-warning signal of missed payments.
  - **`sentiment_score` (#5 in Random Forest):** Negative sentiment can signal frustration, financial anxiety, or dissatisfaction with repayment terms, all of which correlate with higher delinquency risk.

2. **Repayment Capacity & Credit History (Core Financials)**
- **`credit_score`, `past_late_payments`:** Past repayment behavior is one of the most reliable indicators of future behavior such as customers who missed payments before are far more likely to miss BNPL instalments.
  - **`debt_to_income`, `monthly_income`, `existing_monthly_debt`, `instalment_amount`, `purchase_amount`:** Together, these capture affordability. High monthly obligations relative to income leave very little buffer for unexpected expenses.

3. **Behavioral Engagement & Purchase Context**
- **`app_logins_per_week`:** Frequent logins can indicate anxious account checking when a customer is juggling due dates and trying to avoid late fees.
  - **`merchant_category_Electronics` vs. `merchant_category_Groceries`:** Electronics are typically higher-ticket discretionary purchases (often bought impulsively), whereas using BNPL for groceries can signal cash-flow strain for everyday essentials where both carry distinct default risks.
  - **`is_promo_period` & `bnpl_provider_Boost PayFlex`:** Promotional periods encourage higher impulse spending from borderline buyers, while provider-specific differences reflect varying customer profiles and credit-limit policies across BNPL platforms.

**Takeaway for the Lending Team:**
While **Random Forest** spreads importance across continuous affordability metrics (income, debt, instalment size), **XGBoost** heavily concentrates on `financial_stress_score` alongside situational purchase triggers (what they bought, when, and on which platform). Combining these views lets risk teams flag both structurally over-leveraged borrowers and risky point-of-sale purchases.

## Verification / Data Check
* **Cross-model agreement & EDA check:** `financial_stress_score` is consistently the #1 predictor across Random Forest (`0.1390`), XGBoost (`0.3225`), and Logistic Regression (`lr_coefficients.png`), which aligns with the EDA finding that it has the strongest correlation with default (`+0.35`).
* **SHAP direction & AI-feature check:** In `report/figures/xgb_shap_summary.png`, high `financial_stress_score`, `debt_to_income`, and `past_late_payments` push default risk **up**, while high `credit_score` and `monthly_income` push risk **down**. All three AI/LLM features appear in the SHAP Top 15 (`financial_stress_score` rank 1, `sentiment_score` rank 13, `impulse_score` rank 14), though `sentiment_score` and `impulse_score` have relatively small effects.
* **Gain vs. SHAP caveat:** `merchant_category_Electronics`, `bnpl_provider_Boost PayFlex`, `merchant_category_Groceries`, and `is_promo_period` appear in XGBoost's Gain Top 10 but **not** in the SHAP Top 15, indicating that Gain may overrate these categorical splits relative to their actual contribution to predictions.
* **Fact-checking the LLM's business claims against actual default rates (overall: 20.3%):**
  * **Supported (Electronics):** Default rate is **25.0%** (above average), supporting the LLM's claim about higher-ticket discretionary purchases carrying elevated risk.
  * **Supported (Promo periods):** Default rate is **25.9%** during promo periods vs. **18.5%** outside promos, supporting the LLM's point about promotional impulse spending.
  * **Incorrect (Corrected, Groceries):** The LLM claimed using BNPL for groceries signals "cash-flow strain" and higher risk. In reality, Groceries has the **lowest default rate (14.6% vs. 20.3% overall)**, so that claim is **not supported** by the data.
  * **Unsupported (Boost PayFlex):** Boost PayFlex's default rate is **21.1%**, which is right around the overall average (20.3%), so the LLM's claim about distinct "credit-limit policies" driving higher risk is **not supported** by our dataset.
