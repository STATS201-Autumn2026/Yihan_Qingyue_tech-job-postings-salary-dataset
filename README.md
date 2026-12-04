# The Digital Skill Premium in the Technology Labor Market
## The Role of AI and Complementary Skills

A STATS 201 course project by Qingyue Liu and Yihan Wang, Duke Kunshan University.

## Research Question

Among AI-related job postings, how are non-AI skill requirements and department associated with posted salaries, accounting for other job characteristics?

## Current Progress

Completed:
- Crosswalk-based skill classification and data cleaning.
- Descriptive analysis and Figures 1, 2, and 4.
- Linear Regression and XGBoost training.
- Comparison with a training-set median salary baseline.
- SHAP feature-importance analysis and ranking-stability checks.

Next steps:
- Review provisional classification decisions and unusual salary values.
- Refine department labels.
- Compare individual and grouped skill features.
- Evaluate generalization to new snapshots and unseen companies.

## Data Source

Original dataset:  
https://huggingface.co/datasets/zalizedata/tech-job-postings-salary-dataset

Course dataset copy:  
https://huggingface.co/datasets/DKU-STATS201-Autumn2026/Yihan_Qingyue_tech-job-postings-salary-dataset

Provider: DataForge  
https://data.zalize.com

We use configuration `L` at the fixed input revision:

`8e89cbb137e8b4ca40ac4f0ed6756ad6468c4c35`

Each observation is a job posting. Listed requirements and advertised salaries do not measure workers' actual skills or realized earnings.

## Skill Classification

The classification is documented in:
- `data/Skills_Crosswalk.xlsx`
- `data/skills_crosswalk.csv`

The crosswalk covers all 101 observed skill tags:
- 3 AI-General-related tags.
- 5 AI-Specific-related tags.
- 93 Non-AI tags.

A posting is AI-related if it contains at least one tag from either AI category.

AI-General-related tags:
- computer-vision
- machine-learning
- spark

AI-Specific-related tags:
- deep-learning
- nlp
- pytorch
- scikit-learn
- tensorflow

The current crosswalk provisionally classifies `llm` as Non-AI and assumes that `spark` refers to Apache Spark. These decisions remain subject to review. “Non-AI” therefore refers to the operational crosswalk category.

Changing the classification requires rerunning sample selection, descriptive figures, and modeling.

## Sample Preparation

We remove identified duplicate postings, records missing required analysis information, and records with invalid salary bounds. Department labels are standardized for case and whitespace without semantic merging.

| Stage | Remaining postings |
|---|---:|
| Original L dataset | 394,300 |
| AI-related postings | 26,947 |
| After duplicate removal | 24,683 |
| After missing-information removal | 5,638 |
| After invalid-salary removal | 5,630 |
| USD annual-pay subset | 4,846 |
| Modeling sample with valid posting dates | 2,637 |

Salary is the midpoint of the reported minimum and maximum. No currency or pay-period conversion is performed. Salary comparisons and modeling use USD annual-pay postings; this does not imply that all postings are located in the United States.

Of the 4,846 USD annual-pay postings, 2,209 lack valid posting dates and are excluded from modeling.

## Modeling and Evaluation

We use a chronological split:
- Training: 2,069 earlier postings.
- Test: 568 later postings.

Predictors include non-AI skill indicators, department, job title, location, employment type, and remote-work status. Encoding and skill-frequency filtering are fitted on training data only. Skills require at least 20 training occurrences, and infrequent categorical values are grouped.

Salary bounds and other salary-derived variables are excluded from predictors.

Linear Regression and XGBoost predict log salary. Predictions are exponentiated for evaluation in USD. The median baseline predicts the training-set median salary.

All models are evaluated on the same test observations. Model settings are specified before test evaluation.

| Model | MAE (USD) ↓ | RMSE (USD) ↓ | R² ↑ |
|---|---:|---:|---:|
| Training-set median | 44,879.51 | 54,968.85 | -0.018 |
| Linear Regression | 43,269.66 | 57,215.53 | -0.102 |
| XGBoost | 38,660.77 | 50,725.98 | 0.133 |

XGBoost outperforms both benchmarks on this test set, although predictive performance remains limited.

Results: [Model performance](results/modeling/model_performance.csv)

## Feature Importance

We calculate mean absolute SHAP values across a reproducible sample of 500 test postings. SHAP contributions are measured in log-salary units.

Product management, recruiting, and robotics are the leading features. They remain the top three across training windows covering approximately 80%, 90%, and 100% of the training observations, with some changes in order.

The two supplementary plots show:
- The 15 most important encoded features overall.
- The 15 most important non-AI skill tags.

Plots:
- [XGBoost feature importance](figures/XGBoost_Feature_Importance.png)
- [Non-AI skill importance](figures/Non_AI_Skill_Importance.png)

Tables:
- [Overall SHAP importance](results/modeling/shap_importance.csv)
- [Non-AI skill importance](results/modeling/non_ai_skill_importance.csv)
- [Ranking stability](results/modeling/importance_rank_stability.csv)

SHAP importance does not indicate whether a feature increases or decreases salary and does not establish causal effects.

## Repository Structure

- `data/`: skill classification crosswalk.
- `data/processed/`: cleaned datasets in CSV format.
- `notebooks/`: data preparation, figures, modeling, and SHAP notebook.
- `figures/`: report figures, supplementary SHAP plots, and editable diagrams.
- `results/`: descriptive summaries, sample-selection records, and metadata.
- `results/modeling/`: model performance, predictions, SHAP rankings, and experiment settings.
- `paper/`: report files.

## How to Run

Colab notebook:  
https://colab.research.google.com/drive/1qHUrks72t_QivHbmG4lfr2L2OFyhWs3O

1. Open the Colab link or `notebooks/AI_Job_Postings_Data_Cleaning.ipynb`.
2. Run cells from top to bottom.
3. When prompted, upload `data/Skills_Crosswalk.xlsx` and wait for the classification summary.
4. Confirm that `REVISION` is set to `8e89cbb137e8b4ca40ac4f0ed6756ad6468c4c35`.
5. Continue through cleaning, descriptive figures, model evaluation, SHAP analysis, and stability checks.
6. Outputs are saved under `/content/ai_jobs_outputs`, with model results in its `modeling/` subfolder.
7. Download the outputs before the temporary Colab runtime is reset.

The crosswalk upload is interactive; execution pauses until the file is selected. The workbook is not embedded in the notebook.

## Reproducibility Records

- `results/run_metadata.json`: input revision, cleaning rules, and runtime information.
- `results/classification_record.json`: classification sets and crosswalk file hash.
- `results/modeling/experiment_record.json`: split details, model parameters, explanation sample size, and package versions.
- `results/modeling/split_summary.csv`: training and test sample counts and dates.

Dependencies are installed without fixed package versions, so future environments may differ. Consult the recorded versions when reproducing the experiment.

Use the GitHub commit associated with the reported results to recover the corresponding notebook, crosswalk, and outputs.

## Limitations and Responsible Use

The sample excludes postings without required information or disclosed salaries. Modeling additionally excludes postings without valid dates. Results may not generalize to all AI-related jobs.

Departmental salary comparisons are unadjusted. Model predictions and SHAP importance do not establish causal effects or guarantee returns from learning particular skills.

Classification decisions and unusual salary values require further review. Successful code execution does not guarantee that all source values are accurate.

## Data Attribution and Reuse

The source dataset declares CC BY-NC 4.0 for its curated layer. Retain DataForge attribution and review the source license and upstream terms before reuse or redistribution.

This statement concerns the source data and does not assign a license to all repository content.

## References

Agarwal, P., Seyam, M. S., Chacon, S., & Mahbub, N. (2026). Explainable salary forecasting for recent college graduates: A two-stage machine learning approach with uncertainty quantification. Knowledge-Based Systems, 351, Article 116810.  
https://doi.org/10.1016/j.knosys.2026.116810

Garcia-Lazaro, A., Mendez-Astudillo, J., Lattanzio, S., Larkin, C., & Newnes, L. (2025). The digital skill premium: Evidence from job vacancy data. Economics Letters, 250, Article 112294.  
https://doi.org/10.1016/j.econlet.2025.112294

Borgonovi, F., Calvino, F., Criscuolo, C., Samek, L., Seitz, H., Nania, J., Nitschke, J., & O’Kane, L. (2023). Emerging trends in AI skill demand across 14 OECD countries. OECD Artificial Intelligence Papers, No. 2. OECD Publishing.
https://doi.org/10.1787/7c691b9a-en
