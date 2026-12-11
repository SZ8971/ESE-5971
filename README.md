# ESE 5971 — St. Louis Residential Assessed-Value Screening

## Final project objective

This repository evaluates whether historical City of St. Louis parcel assessment records can prioritize a fixed-budget queue for **human verification** of eligible residential parcels. The target is one-year log change in **administrative assessed value**:

```python
log(ASMTTOTAL[t + 1] / ASMTTOTAL[t])
```

It is not market appreciation, a sale-price return, or an investment recommendation. The intended generalization is future screening of already-known parcels; the workflow does not establish performance on previously unseen properties.

## Repository structure

```text
Milestone3_final_executed.ipynb   Final integrated technical report and executable analysis
Milestone2.ipynb                  Earlier milestone notebook
requirements.txt                  Python dependencies
final_outputs/                    Saved tables, figures, uncertainty intervals, and manifest
```

The principal final outputs are:

- `eligibility_flow_by_year.csv`: yearly cohort accounting.
- `final_holdout_prediction_results.csv`: 2024–2025 prediction metrics.
- `final_holdout_ranking_results.csv`: equal-budget top-5% screening metrics.
- `budget_sensitivity.csv`: ranking lift for 1%–15% budgets and earlier periods.
- `final_holdout_mae_property_bootstrap_ci.csv` and `final_holdout_ranking_property_bootstrap_ci.csv`: seeded preliminary intervals.
- `worked_parcel_example.csv`: traceable verification example; not a purchase recommendation.
- `figure_1_reassessment_cycle.png` through `figure_4_budget_sensitivity.png`: report figures.
- `reproducibility_manifest.json`: versions, seed, split, holdout status, and decision conventions.

## Data source and acquisition

The project uses annual parcel datasets (PAR2017–PAR2025) from the City of St. Louis Open Data website.

**Source:** [City of St. Louis Open Data](https://www.stlouis-mo.gov/data/datasets/distribution.cfm?id=189)

The original CSV files are not included in this repository. Do not commit them if redistribution is not permitted.

Download PAR2017–PAR2025 from the [City of St. Louis Open Data parcel dataset](https://www.stlouis-mo.gov/data/datasets/distribution.cfm?id=189), then place them in:

```text
Parcels-CSV-2017-2025/PAR2017.csv
...
Parcels-CSV-2017-2025/PAR2025.csv
```

## Processing and final analysis

The notebook matches annual records by `HANDLE`, restricts the analysis to eligible residential observations with valid positive assessed values and next-year matches, and fits imputers/encoders inside chronological training partitions. It reports the eligibility flow rather than treating the matched cohort as every residential parcel.

The final workflow includes:

- residential eligibility and yearly cohort-flow accounting;
- assessment-cycle and repeated-property diagnostics;
- zero-change, mean, linear, Ridge, last-observed-change, and cycle-aware historical baselines;
- rolling-origin validation and a one-time 2024–2025 final holdout;
- equal-budget Precision@K/lift evaluation, 1%–15% budget sensitivity, and preliminary bootstrap intervals;
- a Consider/Review/Defer verification prototype and worked parcel example.

## Main findings and responsible use

On the 2024–2025 holdout, the cycle-aware historical baseline has MAE 0.1482, compared with 0.1644 for linear regression and 0.1645 for Ridge. At a 5% screening budget, historical ranking has precision 0.1449 and lift 1.449 versus random screening; linear regression has lift 0.538. The historical advantage varies by period and budget. The defensible use is cautious prioritization for source-record verification with Consider/Review/Defer escalation. The workflow must not be interpreted as a market-appreciation predictor or a purchase policy.

## Environment and execution

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook Milestone3_final_executed.ipynb
```

Run cells from top to bottom. The final analysis uses development observations through 2023, selects Ridge alpha from `{0.1, 1, 10}` on earlier rolling-origin folds, and evaluates 2024–2025 once after workflow choices were frozen. Because the 2024 target distribution was inspected descriptively, the final holdout is not claimed to be completely untouched. The bootstrap uses seed `5971` and 300 property-level draws; it does not account for residual spatial dependence because WARD is unavailable in the 2024 schema.

The notebook regenerates the eligibility counts, rolling evaluation, model and ranking metrics, budget sensitivity, verification example, figures, and `final_outputs/reproducibility_manifest.json`. Saved outputs are included so the report can be reviewed without immediate access to the source data.

## Version and reproducibility note

The submitted working snapshot is dated `2026-12-11`. The current repository `HEAD` is recorded by Git locally; before submission, create an exact commit or versioned ZIP and put that identifier in the Canvas submission comments. The notebook contains the feedback-response matrix, assumptions, remaining risks, data-source reference, and AI-use statement required by the final-project instructions.
