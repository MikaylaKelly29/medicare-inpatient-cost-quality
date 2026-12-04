[Readme (2).md](https://github.com/user-attachments/files/35850029/Readme.2.md)
# U.S. Medicare Inpatient Cost, Markup & Quality Analysis (2011–2015)

An end-to-end healthcare analytics case study examining hospital charge-to-payment markups, patient out-of-pocket cost burdens, and CMS star-rating disparities across **45,488 state-procedure records** from 2011 to 2015\.

**Interactive Dashboard:** [U.S. Medicare Inpatient Cost, Markup & Quality (2011–2015) on Tableau Public](https://www.google.com/search?q=https%3A%2F%2Fpublic.tableau.com%2Fapp%2Fprofile%2Fmikayla.kelly%2Fviz%2FU_S_MedicareInpatientCostMarkupQuality20112015%2FMedicarecostdashboard)

## Tech Stack

* **SQL & Cloud Data Warehousing:** Google BigQuery (`bigquery-public-data.cms_medicare`)  
* **Statistical Analysis & EDA:** Python (`pandas`, `scipy.stats`, `seaborn`, `matplotlib`), Jupyter Notebook  
* **BI & Visualization:** Tableau Public

## Business Questions

1. **Charge-to-Payment Markup:** Which states and inpatient procedures (MS-DRGs) show the widest gap between hospital billed charges and actual Medicare total payments?  
2. **Patient Cost Burden:** Where is the out-of-pocket gap (`average_total_payments - average_medicare_payments`, representing co-pays and deductibles) highest, and how does Arkansas compare nationally?  
3. **Quality vs. Pricing:** Do higher-rated hospital cohorts charge higher markups, and does higher discharge volume correlate with lower cost per case?

## Key Findings

* **Lower-Rated Cohorts Charge Higher Markups:** Hospital cohorts with `<3.0` average stars charge a **3.69x** median markup vs. **2.95x** for `4.0+` star cohorts (`Kruskal-Wallis H = 2084.17, p < 0.001`), showing that higher list-price markups do not buy higher care quality.  
* **Volume Economies of Scale:** Higher discharge volume correlates with lower total payment per case overall (`Spearman r = -0.2765, p < 0.001`) and within the highest-volume procedure, *470 – Major Joint Replacement* (`r = -0.2139, p = 5.84e-04`).  
* **Regional & Arkansas Benchmarks:** The South carries the highest median markup (**3.65x**) compared with the Northeast (**3.07x**). Arkansas sits slightly below the national median markup (**3.35x** vs. **3.43x**) and has a lower median out-of-pocket gap (**$1,260.79**vs.**$1,604.17** nationally).  
* **Outlier Audit:** IQR fencing (`0.52x`–`6.52x`) flagged **1,389** extreme markup records (`3.05%`), peaking at **15.75x** in California (2015).

## Repository Files

* [cms\_medicare\_inpatient\_analysis.sql](https://www.google.com/search?q=cms_medicare_inpatient_analysis.sql) — BigQuery Standard SQL script uniting `inpatient_charges_2011`–`2015` via `UNION ALL`, joining `hospital_general_info` on `provider_id`, and using CTEs with `LAG()` and `RANK()` window functions to compute discharge-weighted metrics.  
* [medicare\_inpatient\_eda.ipynb](https://www.google.com/search?q=medicare_inpatient_eda.ipynb) — Jupyter Notebook auditing nulls and outliers, mapping U.S. Census regions, running `scipy.stats` hypothesis tests and `seaborn` visualizations, and scoring the final dataset.  
* [medicare\_tableau\_scored.csv](https://www.google.com/search?q=medicare_tableau_scored.csv) — Cleaned, scored 45,488-row dataset powering the Tableau Public dashboard.

## Data Scope & Governance

* **Source:** [CMS Medicare Provider and Payment Data in BigQuery](https://mastheadata.com/bigquery/public-datasets/cms-medicare) (`2011–2015`, the latest years available in the public BigQuery dataset).  
* **Missingness:** `avg_hospital_star_rating` is null for `17.86%` of aggregated rows (unrated/specialty facilities); year-over-year comparison fields are null for `37.43%` (expected for 2011 baseline records and newly appearing state-DRG pairs).
