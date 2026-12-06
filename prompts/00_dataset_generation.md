# AI Usage: Dataset Generation

Tool used: Claude (Anthropic)
Purpose: Design and generate the synthetic BNPL dataset (numerical patterns)

## Prompts used (summary)
1. "Suggest how a BNPL default prediction dataset should look: columns, data types and realistic ranges for Malaysia."
2. "Write generate_data.py using numpy and pandas to simulate 3,000 BNPL customers with realistic distributions and correlations (e.g. higher debt-to-income and more late payments lead to higher default probability). Target default rate about 20%."
3. "Split the script into steps so each step can be committed separately."

## What the AI produced
- Dataset design: 24 columns (demographics, financial health, BNPL transaction, payment history, target)
- src/generate_data.py: simulates the data using
  - log-normal income by employment type
  - hidden traits (financial discipline, impulsiveness) that link features together
  - a hidden risk score, turned into default probability with a sigmoid function
  - noise, so the patterns are realistic and not perfect
  - about 2-3% missing values on purpose, for preprocessing practice
- Helper columns _stress_hint and _impulse_hint, for Member B's LLM text generation

## What we checked ourselves
- Ran the script in Colab: 3,000 rows, 24 columns, default rate about 20%
- Checked that value ranges are realistic (income RM600 to RM25,000, credit score 300 to 850)
