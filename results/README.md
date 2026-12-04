# AI job-posting cleaning outputs

Source: https://huggingface.co/datasets/DKU-STATS201-Autumn2026/Yihan_Qingyue_tech-job-postings-salary-dataset
Original provider: https://data.zalize.com
Original dataset: https://huggingface.co/datasets/zalizedata/tech-job-postings-salary-dataset
Configuration: L
Revision: 8e89cbb137e8b4ca40ac4f0ed6756ad6468c4c35

Original rows: 394,300
Cleaned AI-related rows: 5,630
USD annual-pay subset: 4,846

## Files
- cleaned_ai_jobs_original_units: cleaned records in original salary units.
- cleaned_ai_jobs_usd_annual: comparable USD annual-pay subset.
- sample_flow.csv: exclusions at each cleaning stage.
- original_skill_inventory.csv: original normalized skill inventory.
- missingness_before_complete_case_filter.csv: missingness before exclusion.
- currency_period_summary.csv: salary summaries separated by units.
- department_counts.csv: department frequencies in the cleaned sample.
- non_ai_skill_frequency.csv: non-AI skill frequencies in the cleaned sample.
- usd_annual_department_summary.csv: descriptive department salary summaries.
- run_metadata.json: exact source revision, rules, and runtime versions.

## Interpretation
No currency or pay-period conversion was performed.
Do not pool original-unit salary values across currency-period groups.
The USD annual subset does not imply that every posting is located in the US.
Empty non-AI skill lists are retained.
Distinct normalized department names have not been semantically harmonized.
These outputs are data preparation and descriptive summaries, not causal findings.

## Reuse
The source repository declares CC BY-NC 4.0 for the curated layer.
Retain source attribution and review upstream terms before redistribution.
