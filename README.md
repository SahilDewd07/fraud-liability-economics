# Who Should Pay for Fraud? Liability Rules and Bank Screening Incentives

**Research question:** When the law decides who pays for card fraud (the customer or the bank), how does that change how carefully banks screen transactions, and which rule leads to the lowest total cost for society?

**Project:** IIT Roorkee Economics Circle – Bring Your Own Project (BYOP), Winter 2026
**Author:** Sahil Saharan

---

## Progress

### Week 1 – Data and literature
- [x] Day 1: Load data, merge transaction + identity, first look (`01_data_loading.ipynb`)
- [ ] Day 2: Explore missing values, amounts, card types, first charts
- [ ] Day 3: Extra exploration (optional SQL practice)
- [ ] Day 4: Time-based train / validation / test split
- [ ] Day 5: Cost framework assumptions + literature notes

### Week 2 – Fraud model
- [ ] Logistic regression baseline
- [ ] LightGBM model
- [ ] Feature engineering (customer proxy, velocity, amount deviation)
- [ ] Threshold sweep → trade-off curve (fraud caught vs genuine declined)
- [ ] SHAP explanations
- [ ] Mid-evaluation slides

### Week 3 – Economic analysis
- [ ] Cost function for each liability rule
- [ ] Bank's private optimum vs society's optimum
- [ ] Welfare loss comparison

### Week 4 – Robustness and reporting
- [ ] Sensitivity analysis
- [ ] Robustness check on a second dataset
- [ ] Final report and Streamlit demo

---

## Data
IEEE-CIS Fraud Detection dataset (Vesta Corporation), from Kaggle:
https://www.kaggle.com/c/ieee-fraud-detection

590,540 online card transactions, ~3.5% fraud, about 6 months.
**The data is not included in this repository** (Kaggle competition rules and file size). Download it from the link above.

## Day 1 findings
- Only ~24% of transactions have identity (device) information.
- Fraud rate is higher among transactions with identity info (~7.8%) than without (~2.0%).
- Product type C has the highest fraud rate (~11.6%); W has the lowest.
- Fraud is concentrated in low-volume hours (hours 7-9 on the dataset's clock).

## Tools
Python, pandas, NumPy, scikit-learn, LightGBM, SHAP, Kaggle Notebooks
