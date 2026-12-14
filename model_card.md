
### Model card: SBA 504 charge-off risk ranker

**Intended use.** Rank newly approved SBA 504 loans by 5-year charge-off risk so a CDC credit committee can choose the riskiest ~5% to review first (added equity, tighter terms, closer review). It is a triage aid for human reviewers, **not** an approve/decline rule and not a pricing model.

**Data.** SBA 504 FOIA file (as of 2026-09-30). 73,079 disbursed loans approved FY2010-21, each with a full 5 years to default. Train FY2010-16 (43,338 loans, 346 charge-offs); test FY2017-21 (29,741 loans, 50 charge-offs). Features are known at approval (loan size and structure, term, industry, project state, processing method, business type, collateral and franchise flags, jobs supported). Outcome and post-approval fields were removed.

**Model.** Gradient boosting (tuned); learning_rate=0.195, max_depth=2, min_samples_leaf=333; tuned by random search (30 draws) inside a time-ordered expanding-window CV (validation always after training).

**Performance on the test years.** The riskiest 5% of loans contains 10% of charge-offs (95% CI 0.04 to 0.18; random picking: 5%); PR-AUC 0.0026 against a base rate of 0.0017. Raw probabilities are about 4.3x too high (base rate fell from 0.80% to 0.17%), so use the ranking, not the probability.

**By slice.** Overall recall at the 5% budget is 10%. Worst slice: **industry = Other Services** (recall 0%, 0 of 7); slices where none were caught: Other Services (0 of 7), Health Care (0 of 5). The review burden falls unevenly: the highest false-alarm rates are Accommodation & Food (15.7%) and Retail (13.4%), meaning good loans in those groups are flagged far more often than elsewhere. Slice counts are small, so differences are suggestive, not proven (see section 9).

**Known failure modes.** (1) The charge-off rate drifted from 0.8% to 0.17%; probabilities need re-calibrating on recent cohorts. (2) Only 50 test charge-offs, so every metric has a wide interval. (3) Categories with little history (small states, rare industries) can be over- or under-trusted. (4) Loans approved in 2020-21 were affected by COVID relief, so their outcomes may not represent normal conditions. (5) Training labels for the last training years were not fully known at validation time (disclosed look-ahead). (6) Applies only to loans that were eventually funded.

**Fairness note (credit).** The model uses no borrower names, demographics, or personal data, but **state and industry can act as proxies** for community or owner characteristics. The SBA file has no demographic fields, so **disparate impact could not be tested here**. A lender using a model like this would need that analysis under fair-lending rules before use, and the list should only trigger human review, never automatic denial.

**Owner.** Sharde Edwards (solo course project, ISOM 835). Not validated for production use.
