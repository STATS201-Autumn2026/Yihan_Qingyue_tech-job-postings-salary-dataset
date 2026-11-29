# AI-Related Job Postings: Skills, Departments, and Salaries

STATS201 course project by Qingyue Liu and Yihan Wang.

## Research Question

Among job postings requiring AI-related skills, how are non-AI skill
requirements and department associated with posted salaries, after
accounting for other job characteristics?

## Current Progress

Completed:
- Data selection and cleaning.
- Descriptive summaries.
- Research framework, sample-selection, and salary-distribution figures.

Planned:
- Linear regression and XGBoost salary prediction.
- Model evaluation and interpretation.

The model workflow figure describes the planned analysis, not completed
model results.

## Data Source

Original dataset:
https://huggingface.co/datasets/zalizedata/tech-job-postings-salary-dataset

Course dataset copy:
https://huggingface.co/datasets/DKU-STATS201-Autumn2026/Yihan_Qingyue_tech-job-postings-salary-dataset

Provider: DataForge — https://data.zalize.com

We use configuration L at input revision:
`8e89cbb137e8b4ca40ac4f0ed6756ad6468c4c35`.

The dataset contains job postings, not observations of workers'
actual skills or realized earnings.

## Sample Preparation

AI-related postings contain at least one of these skill tags:
- machine-learning
- deep-learning
- llm
- nlp
- computer-vision
- pytorch
- tensorflow
- scikit-learn

We remove identified duplicate postings, records missing required analysis
information, and records with invalid salary bounds. Department labels
are standardized for case and whitespace without semantic merging.

| Stage | Remaining postings |
|---|---:|
| Original L dataset | 394,300 |
| AI-related postings | 32,530 |
| After duplicate removal | 30,350 |
| After missing-information removal | 7,129 |
| After invalid-salary removal | 7,122 |
| USD annual-pay subset | 6,106 |

Salary is measured as the midpoint of the reported minimum and maximum.

No currency or pay-period conversion is performed. Salary values from
different currency-period groups must not be pooled directly. Figure 4
uses the USD annual-pay subset and displays its ten largest department
groups.

## Repository Structure

- `notebooks/`: data preparation and figure-generation notebook.
- `figures/`: Figures 1–4 and the editable Figure 1 source.
- `results/`: cleaning records, descriptive summaries, and run metadata.

## How to Run

1. Open `notebooks/AI_Job_Postings_Data_Cleaning.ipynb` in Google Colab.
2. Run all cells from top to bottom.
3. The notebook reads the course dataset and records its input revision.
4. Outputs are saved under `/content/ai_jobs_outputs`.
5. The final cell packages the outputs for download.

To reproduce the exact input used here, replace:

`REVISION = HfApi().dataset_info(REPO_ID).sha`

with:

`REVISION = "8e89cbb137e8b4ca40ac4f0ed6756ad6468c4c35"`

Runtime package versions are recorded in `results/run_metadata.json`.
The notebook installs dependencies without pinning their versions, so
future environments may differ.

## Expected Outputs

- Cleaned AI-related postings in original salary units.
- A USD annual-pay subset.
- Sample-selection and missing-value records.
- Skill and department frequency tables.
- Figures 2 and 4.
- Run metadata documenting the source revision and cleaning rules.

## Interpretation

Descriptive salary differences are not adjusted for other job
characteristics and do not establish causal effects. Successful code
execution does not guarantee that every source salary value is accurate.

## Data Attribution and Reuse

The source dataset declares CC BY-NC 4.0 for its curated layer.
Retain DataForge attribution and review the source license and upstream
terms before reusing or redistributing data. This statement concerns the
source data and does not assign a license to all repository content.

## Reference

Garcia-Lazaro, A., Mendez-Astudillo, J., Lattanzio, S., Larkin, C.,
& Newnes, L. (2025). The digital skill premium: Evidence from job
vacancy data. Economics Letters, 250, 112294.
https://doi.org/10.1016/j.econlet.2025.112294
