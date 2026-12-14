# Muhammad Abdullah Younas

**BS Data Science** · Medical AI · Applied Statistics · Big Data Anomaly Detection · Geospatial & Causal Modeling

I build reproducible, mathematically grounded data science and AI systems across **clinical & healthcare AI**, **large-scale anomaly detection**, **satellite remote sensing & causal impact evaluation**, and **applied statistical modeling**. Previously a **Data Science Intern (2025)** with the *Upscaling of Green Pakistan Programme (UGPP)*, Ministry of Climate Change and Environmental Coordination.

---

## Portfolio at a Glance

| Project | Domain | Core Methods & Engineering |
|---|---|---|
| [`crc-pathassist`](https://github.com/mabdullah-younas/crc-pathassist) | Medical AI & Pathology | Local Gemma 4 (`ollama`), two-call anti-anchoring pipeline, deterministic `pT` & concordance validators, Pydantic v2, FastAPI, React 19 |
| [`vegetation-monitoring`](https://github.com/mabdullah-younas/vegetation-monitoring) | Earth Observation & Causal Inference | Sentinel-2 L2A Harmonized + Google Earth Engine, BACI Difference-in-Differences (bootstrap CIs), Mann–Kendall/Pettitt trends, RESTREND climate attribution, dual-mode Streamlit |
| [`covid-anomaly-big-data`](https://github.com/mabdullah-younas/covid-anomaly-big-data) | Big Data & Anomaly Detection | 1.70M HHS hospital records, Polars/Zstd Parquet Medallion (`-87.9%`), past-only `shift(1)` features, hybrid Robust Z + Isolation Forest/LOF, synthetic shock validation |
| [`pakistan-heart-disease-analytics`](https://github.com/mabdullah-younas/pakistan-heart-disease-analytics) | Applied Statistics & Clinical ML | Uncovered `58.2%` duplicate-row leakage (`368 → 154` unique), BH-FDR inference, low-VIF Logit/MNLogit (`max VIF = 1.89`), 5-fold CV, 4-module R/Shiny app |
| [`employee-attrition-statistical-modeling`](https://github.com/mabdullah-younas/employee-attrition-statistical-modeling) | Statistical Modeling & Fairness | Mann–Whitney/Chi-square + BH-FDR, multivariable Logit (McFadden $R^2 = 0.253$), calibrated 5-fold CV (`ECE = 0.023`), EEOC four-fifths & Equalized Odds audit |
| [`smart-health-emergency-triage`](https://github.com/mabdullah-younas/smart-health-emergency-triage) | Computational Healthcare & Search | Pure-NumPy Mamdani fuzzy triage (`729/729` rules, 0 dead zones) + provably admissible/consistent A\* vs. Dijkstra routing (`-49.99%` node expansions) |

---

## Featured Projects by Domain

### Medical AI & Computational Healthcare
- **[`crc-pathassist`](https://github.com/mabdullah-younas/crc-pathassist)** — Privacy-preserving, offline colorectal cancer pathology research prototype running `gemma4:e4b` locally via Ollama. Decouples visual morphology extraction (Call 1) from staging concordance (Call 2) to mitigate anchoring bias, enforces Pydantic v2 schemas and deterministic Python `pT` consistency checks, and verifies core logic + temp-file cleanup with `19` passing `pytest` tests.
- **[`smart-health-emergency-triage`](https://github.com/mabdullah-younas/smart-health-emergency-triage)** — Modular clinical decision-support prototype pairing a complete $3^6 = 729$-rule Mamdani fuzzy inference engine (with vital-sign sensitivity analysis) and a from-scratch A\* ambulance routing engine verified against Dijkstra's algorithm (`100%` exact optimal cost match, `0` heuristic consistency/admissibility violations).

### Earth Observation & Quasi-Experimental Impact Evaluation
- **[`vegetation-monitoring`](https://github.com/mabdullah-younas/vegetation-monitoring)** — End-to-end Sentinel-2 (`S2_SR_HARMONIZED`) and Google Earth Engine remote sensing suite monitoring afforestation recovery across four Punjab districts ($26{,}592\text{ km}^2$) and targeted UGPP plantation polygons (2019–2025). Combines radiometrically scaled spectral indices (NDVI, EVI, SAVI, MSAVI2, NDMI, NBR, LAI), BACI Difference-in-Differences against unplanted $500\text{–}2000\text{ m}$ control buffer rings, Mann–Kendall/Theil–Sen/Pettitt trend tests, RESTREND climate attribution (CHIRPS + ERA5-Land), and a dual-mode offline/live Streamlit dashboard.

### Big Data Engineering & Anomaly Detection
- **[`covid-anomaly-big-data`](https://github.com/mabdullah-younas/covid-anomaly-big-data)** — Medallion Parquet pipeline in Polars processing `1,698,334 × 94` U.S. HHS/CDC facility-week capacity records (`2020–2024`). Resolves overlapping Friday/Sunday reporting series and `-999999` privacy sentinels, engineers perturbation-verified past-only rolling features, classifies `923,894` hospital-weeks into operational vs. reporting/DQ anomalies, validates hybrid sensitivity on `20,000` synthetic shocks (`88.7%–99.5%` recall on severe/extreme surges), and includes a 6-section Streamlit dashboard.

### Applied Statistics, Clinical Risk Modeling & Algorithmic Fairness
- **[`pakistan-heart-disease-analytics`](https://github.com/mabdullah-younas/pakistan-heart-disease-analytics)** — Reproducible statistical inference and linked modular R/Shiny analytics on the Open Data Pakistan Heart Patients cohort. Audited and eliminated `214` exact duplicate rows (`58.2%`) that severely inflated naive CV metrics, delivering deduplicated BH-FDR inference, binary & multinomial logistic regression, leakage-free 5-fold CV (`HistGradientBoosting` Mortality ROC-AUC `0.867`), and risk-ordered PCA/K-Means phenotypes.
- **[`employee-attrition-statistical-modeling`](https://github.com/mabdullah-younas/employee-attrition-statistical-modeling)** — Statistical inference, calibrated modeling, and subgroup fairness audit on the IBM HR Analytics benchmark (`n = 1,470`). Demonstrates how unweighted L2 Logistic Regression (`ROC-AUC = 0.831`, `ECE = 0.023`) outperforms balanced reweighting on probability calibration, and quantifies Disparate Impact and Equalized Odds across `Gender`, `AgeGroup`, and `MaritalStatus`.

---

## Core Technical Stack

| Area | Tools & Methods |
|---|---|
| **Languages** | Python, R, TypeScript / JavaScript, SQL |
| **Data & Big Data** | Polars, Pandas, NumPy, PyArrow, Parquet (Medallion architecture), YAML |
| **Statistics & Causal Inference** | SciPy, Statsmodels, BH-FDR, Non-parametric Tests, Logit/MNLogit, Difference-in-Differences (BACI), RESTREND, Mann–Kendall / Pettitt |
| **Machine Learning & Medical AI** | scikit-learn, Probability Calibration, Algorithmic Fairness, Ollama (Local VLMs/LLMs), Pydantic v2 |
| **Geospatial & Earth Observation** | Google Earth Engine, Sentinel-2 L2A, MODIS LAI, CHIRPS, ERA5-Land, GIS Polygon Hygiene |
| **Applications & Verification** | FastAPI, Streamlit, R/Shiny (modular), React / Vite, Matplotlib, Seaborn, Plotly, `pytest` |

---

## Engineering & Research Standards

- **Data Integrity First:** Automated deduplication, leakage perturbation checks, sentinel auditing, and strict in-fold preprocessing.
- **Statistical Rigor:** Effect sizes, confidence intervals, multiple-testing control (BH-FDR), VIF diagnostics, and probability calibration over raw accuracy.
- **Reproducible by Default:** Relative paths, pinned/bounded environments, scripted data downloaders, offline-runnable test suites, and dual-mode dashboards.
- **Transparent Limitations:** Explicit separation of observational association vs. causation, synthetic validation vs. real-world ground truth, and research prototypes vs. clinical tools.

---

## Contact

- **GitHub:** [github.com/mabdullah-younas](https://github.com/mabdullah-younas)
- **Email:** `mabdullah.younasr@gmail.com`
- **LinkedIn:** [linkedin.com/in/muhammad-abdullah-younas-](https://www.linkedin.com/in/muhammad-abdullah-younas-)
