# MSCS-634 Project Deliverable 4

Mohammed Rehaan | 005046243  
Dr. Penmatsa | University of the Cumberlands  
MSCS-634-B01: Advanced Big Data and Data Mining | Fall 2026, Second Bi-term

## Project and dataset

This deliverable combines the three earlier phases of the UCI Bank Marketing project. The original semicolon-delimited file has 41,188 records and 21 attributes. The local cleaned file has 41,176 records after removal of 12 exact duplicates. The recorded outcome is whether a client subscribed to a term deposit; 4,639 cleaned records (11.27%) have `y=yes`. The dataset was selected because its size and combination of numeric, categorical and outcome fields support exploration, regression, classification, clustering and association-rule mining.

Source: Moro, S., Rita, P., & Cortez, P. (2014). *Bank Marketing* [Data set]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306

## Methods and principal findings

The notebook loads the original source, normalizes category labels, removes duplicates and displays the exploratory figures before moving to feature engineering. Recorded `unknown` values remain categories. Duration is not used as a pre-call predictor because it is only known after the call. Contact-channel and prior-outcome differences are descriptive, not causal.

Regression estimates the current-campaign contact count. The engineered random forest had held-out RMSE 2.5743 and R-squared 0.0992, compared with RMSE 2.5767 for the baseline forest and 2.6666 for engineered Ridge. Its five-fold training cross-validation mean RMSE was 2.6491. The slight improvement and low R-squared do not support precise individual contact quotas.

Classification estimates subscription at the start of a recorded call. On an 8,236-record stratified test set, the tuned decision tree had subscriber F1 0.4711 and ROC AUC 0.7923, with 909 false positives and 362 false negatives. Balanced logistic regression had F1 0.4617 and ROC AUC 0.8001, with 1,068 false positives and 329 false negatives. A 0.5 threshold was used for both. The tree was tuned with three-fold stratified training-only grid search using F1.

K-Means grouped the 41,176 records into four groups using age, current and previous contact counts and Euribor rate. A fixed 2,000-record comparison sample gave the best silhouette score of 0.4497 at k=4. One 1,664-record high-contact group had an observed 3.97% subscription rate. Apriori returned 16 subscription rules at minimum 1% support, minimum 15% confidence and lift above 1.2. Prior campaign success had 65.11% confidence and 5.78 lift; association does not establish that an intervention would cause subscription.

## Challenges and limitations

The subscription outcome is imbalanced, so the classification work uses F1, ROC AUC and confusion matrices rather than relying on accuracy alone. Call duration is unavailable before a contact starts and was excluded from both predictive tasks to prevent leakage. The regression model's low R-squared limits its usefulness for individual contact planning.

The regression phase named its `pdays != 999` feature `previously_contacted`. That name overstates its meaning: 4,110 records with `pdays = 999` also have `previous > 0`. Its evaluated feature and metrics remain unchanged to preserve the original comparison. The classification phase separates `previous > 0` (any earlier contact) from `pdays != 999` (a known elapsed interval).

## Project files

- `Mohammed_Rehaan_MSCS_634_ProjectDeliverable_4.ipynb`: Executed combined notebook with code, comments, evaluations, explanations and figures.
- `Mohammed_Rehaan_MSCS_634_Final_Report.pdf`: PDF copy of the written report.
- `Mohammed_Rehaan_MSCS_634_Presentation.pptx`: Presentation slides.
- `Final Recording.mp4`: Recorded project presentation.
- `data/raw/` and `data/processed/`: Local UCI source and cleaned snapshot; no network download is necessary.
- `figures/`: Notebook figures and focused slide charts produced from the same measured results.

## Reproduce the analysis

From this directory, create an environment and install the listed dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter notebook Mohammed_Rehaan_MSCS_634_ProjectDeliverable_4.ipynb
```

Run all cells in order from the project directory to regenerate the cleaned dataset, training results and figures. The notebook combines the original executed code from the earlier deliverables.

The report uses aggregate research findings and omits individual customer examples. A prospective test, privacy review and subgroup fairness checks are proposed before operational use; they were not completed in this coursework.
