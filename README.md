# Who Should Pay for Fraud? Liability Rules and Bank Screening Incentives

**Research question:** When the law decides who pays for card fraud (the customer or the bank), how does that change how carefully banks screen transactions, and which rule leads to the lowest total cost for society?

**Project:** IIT Roorkee Economics Circle – Bring Your Own Project (BYOP), Winter 2026
**Author:** Sahil Saharan

---

## Progress

### Week 1 – Data and literature
- [x] Day 1: Load data, merge transaction + identity, first look (`01_data_loading.ipynb`)
- [x] Day 2: Explore missing values, amounts, card types, first charts
- [ ] Day 3: Extra exploration (optional SQL practice)
- [x] Day 4: Time-based train / validation / test split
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

## Day 2 findings – Exploration
- **Missing data:** only 22 of 436 columns are fully filled; 214 columns are more than 50% missing (mostly identity and V columns).
- **Amounts are highly skewed:** median $68.77, mean $135.03, max $31,937. Fraud amounts are more spread out than genuine ones, with more very small and more medium-to-large payments.
- **Count vs money:** payments under $25 have the highest fraud rate (6.2%) but cause only 1.6% of fraud dollars, likely "card testing" with small amounts. Payments of $200–1,000 are 14.7% of transactions but cause 53% of fraud dollars.
- **Time of day:** fraud rate peaks at 10.6% (hour 7 on the dataset clock) during the lowest-volume hours, likely night-time, vs 2.3% at the daytime low.
- **Stable over time:** average fraud rate is ~3.5% in all three planned periods (days 1–120, 121–150, 151–182), though the 7-day average moves between ~1.8% and ~5.1%.
- **Cards:** credit cards show 6.7% fraud vs 2.4% for debit.
- **Device and product:** mobile 10.2% vs desktop 6.5%; product C has 11.7% fraud vs 2.0% for product W.
- **Email:** gmail.com accounts for 48% of all frauds due to its size (rate 4.4%); outlook.com (9.5%) and mail.com (19.0%) are riskier per transaction. When a recipient email is present (23% of rows), fraud is ~8.2% vs 2.1% when missing.
- **Pattern to check next:** transactions with extra information (identity, device, recipient email) show 3–5× higher fraud rates, possibly because these fields are recorded mostly for riskier product types.


## Day 4 findings
- **Confounding check:** identity data depends almost entirely on product type. Product W (74% of transactions, 2.0% fraud) never has identity data; H, R, S have it 99.6% of the time. So the higher fraud rate "with identity" is mostly a product-type effect. Within product C a gap remains (12.3% vs 5.8%).
- **Time-based split:** days 1–120 train, 121–150 validation, 151–182 test; fraud rate ~3.5% in each (3.52% / 3.41% / 3.48%). The test set stays untouched until the final evaluation.
