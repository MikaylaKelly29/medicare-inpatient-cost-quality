U.S. Medicare Inpatient Cost, Markup & Quality Analysis (2011–2015)

An end-to-end healthcare analytics case study examining hospital charge-to-payment markups, patient out-of-pocket cost burdens, and CMS star-rating disparities across 45,488 state-procedure records from 2011 to 2015.

Interactive Dashboard: U.S. Medicare Inpatient Cost, Markup & Quality (2011–2015) on Tableau Public

Tech Stack

SQL & Cloud Data Warehousing: Google BigQuery (bigquery-public-data.cms_medicare)

Statistical Analysis & EDA: Python (pandas, scipy.stats, seaborn, matplotlib), Jupyter Notebook

BI & Visualization: Tableau Public

Business Questions

Charge-to-Payment Markup: Which states and inpatient procedures (MS-DRGs) show the widest gap between hospital billed charges and actual Medicare total payments?

Patient Cost Burden: Where is the out-of-pocket gap (average_total_payments - average_medicare_payments, representing co-pays and deductibles) highest, and how does Arkansas compare nationally?

Quality vs. Pricing: Do higher-rated hospital cohorts charge higher markups, and does higher discharge volume correlate with lower cost per case?

Key Findings

Lower-Rated Cohorts Charge Higher Markups: Hospital cohorts with <3.0 average stars charge a 3.69x median markup vs. 2.95x for 4.0+ star cohorts (Kruskal-Wallis H = 2084.17, p < 0.001), showing that higher list-price markups do not buy higher care quality.

Volume Economies of Scale: Higher discharge volume correlates with lower total payment per case overall (Spearman r = -0.2765, p < 0.001) and within the highest-volume procedure, 470 – Major Joint Replacement (r = -0.2139, p = 5.84e-04).

Regional & Arkansas Benchmarks: The South carries the highest median markup (3.65x) compared with the Northeast (3.07x). Arkansas sits slightly below the national median markup (3.35x vs. 3.43x) and has a lower median out-of-pocket gap ($1,260.79 vs. $1,604.17 nationally).
