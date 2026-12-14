# Which new SBA 504 loans should a credit committee look at first?

**ISOM 835, Predictive Analytics & Machine Learning (Suffolk University)** | Final project | Sharde Edwards (solo)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sharidata/sba-504-loan-risk_Final/blob/main/Sharde_Edwards_notebook.ipynb)

> Replace `sharidata/sba-504-loan-risk_Final` in the badge above with this repository's path so the Colab link works.

## Summary
SBA 504 loans finance buildings and equipment for small businesses. A bank puts in at least 50%, a Certified Development Company (CDC) up to 40% through an SBA-guaranteed loan, and the owner at least 10%. A small share of these loans (about 1 in 185 across FY2010 to FY2021) is eventually **charged off**, meaning the lender writes it off as a loss.

A CDC credit committee can give a closer look (more owner equity, tighter terms, closer monitoring) to about **5% of new loans**. This project builds a risk ranking, available at approval, that helps choose which 5%.

**Headline result (honest version).** On later, unseen years (FY2017 to FY2021), the riskiest 5% of loans contains **10% of charge-offs** (5 of 50; 95% interval 4% to 18%) versus about 5% for random picking. That is roughly double random, but with only 50 test charge-offs the evidence is modest. The raw probabilities run about 4.3 times too high because the charge-off rate fell from 0.8% to 0.17%, so the model is used to **rank**, not to price. Whether the review list pays depends on review cost: under my stated assumptions (a review avoids 10% to 50% of a caught loss) the **break-even cost is $158 to $788 per loan reviewed**.

## Objectives
1. Frame a real decision with a real owner (the Chief Credit Officer of a CDC).
2. Build a leak-proof pipeline and a validation scheme that matches production (train on earlier years, test on later years).
3. Beat the obvious baselines, or say clearly when the evidence is too thin to claim it.
4. Turn scores into a decision (a 5% review list) with a dollar value and stated assumptions.
5. Build the trust story: calibration, SHAP explanations, error rates by slice, and a model card.

## Dataset
- **Source:** SBA 7(a) and 504 FOIA loan data from [data.sba.gov](https://data.sba.gov), the 504 file for FY2010 to present (as of 2026-09-30). File name used here: `FOIA_504_FY2010_Present_asof_260930.csv` (about 60 MB, not stored in this repo).
- **Unit:** one funded loan at approval. **Target:** charged off within 5 years of `ApprovalDate`, defined from dates.
- **Used:** 73,079 funded loans approved FY2010 to FY2021 that had a full 5 years to default. Train FY2010 to 2016 (43,338 loans, 346 charge-offs); test FY2017 to 2021 (29,741 loans, 50 charge-offs).
- **Leakage removed:** `ChargeOffDate`, `LoanStatus`, `GrossChargeOffAmount`, `PaidInFullDate`, `FirstDisbursementDate`, and `BusinessAge` (its coding changes between FY2017 and FY2018, so it acts as a time proxy).

## Method in brief
- Baselines: flag nobody, random ranking, and each industry's past charge-off rate.
- Models: logistic regression and gradient boosting in scikit-learn pipelines (clipping, imputing, scaling, one-hot encoding fitted on training data only).
- Tuning: random search inside time-ordered expanding-window cross-validation with a one-year gap.
- Metrics: PR-AUC and the share of charge-offs caught in the riskiest 5%, with bootstrap confidence intervals (500 resamples).
- Trust: sigmoid calibration on time-ordered folds, SHAP explanations for three loans, feature-removal checks, sliced error rates (period, size, industry), and a model card.

## Tools
Python, pandas, NumPy, SciPy, scikit-learn, SHAP, Matplotlib, Jupyter.

## Repository contents
| Path | What it is |
|---|---|
| `Sharde_Edwards_notebook.ipynb` | Full analysis, runs top to bottom with outputs saved |
| `Sharde_Edwards_memo.pdf` | Two-page decision memo to the Chief Credit Officer |
| `model_card.md` | Intended use, performance, failure modes, fairness note |
| `visualizations/` | Figures: model comparison, calibration, SHAP (global and three cases), slices, break-even |
| `requirements.txt` | Python packages |

## How to run
**In Colab:** click the badge above, run all cells, and upload `FOIA_504_FY2010_Present_asof_260930.csv` when prompted.

**Locally:**
```bash
pip install -r requirements.txt jupyter
# download the 504 FOIA csv from data.sba.gov and place it next to the notebook
jupyter notebook Sharde_Edwards_notebook.ipynb
```
The tuning cells take a few minutes. Figures are written to `visualizations/` and the model card to `model_card.md`.

## Limitations
- Only 50 test charge-offs, so every result has a wide interval.
- The 5-year labels for the last training years were not fully known at validation time (disclosed look-ahead).
- Loans approved in 2020 to 2021 were affected by COVID relief and may not be typical.
- The data has no demographic fields, so disparate impact could not be tested. State and industry could act as proxies; the list should only trigger human review, never automatic denial.
- The dollar value rests on assumptions about review cost and avoidable loss that I could not measure.

## AI-tool disclosure
Drafted with help from Claude (Anthropic). I checked the split, leak list, tuning splitter, metrics, and dollar assumptions myself.
