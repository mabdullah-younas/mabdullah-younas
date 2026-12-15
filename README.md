# Muhammad Abdullah Younas

**BS Data Science** · AI Engineering · Medical AI · Time-Series & Causal Modeling · Applied Statistics

I build reproducible, mathematically grounded AI and data science systems across **AI application engineering (RAG & MCP)**, **medical & clinical AI**, **smart-grid time-series forecasting & policy simulation**, **satellite earth observation**, and **large-scale anomaly detection**. Previously a **Data Science Intern (2025)** with the *Upscaling of Green Pakistan Programme (UGPP)*, Ministry of Climate Change and Environmental Coordination.

---

## Flagship Repositories at a Glance (Recommended 6 Pinned)

| Project | Domain | Core Methods & Verified Engineering |
|---|---|---|
| [`crc-pathassist`](https://github.com/mabdullah-younas/crc-pathassist) | Medical AI & Pathology | Local Gemma 4 (`ollama`), two-call anti-anchoring pipeline, deterministic `pT` & concordance validators, Pydantic v2, FastAPI, React 19 (`19` tests) |
| [`precon-rebound-forecasting`](https://github.com/mabdullah-younas/precon-rebound-forecasting) | Smart-Grid Forecasting & Policy | PRECON 1-min smart meters (`2,756` outages, `41` houses), leak-free XGBoost + SHAP (`Test R² = 0.760`), 41-fold LOHO-CV (`median R² = 0.653`), db4 wavelets, DSM peak shaving (`-31.8%`) |
| [`ai-genius`](https://github.com/mabdullah-younas/ai-genius) | AI Systems, RAG & MCP | Streaming Hybrid RAG (BM25 + 256-d Vector RRF, `16,986` chunks/s), native **MCP JSON-RPC 2.0 `stdio` server** + HTTP bridge, LRU cache (`281×` speedup), JWT rotation, Docker/CI |
| [`vegetation-monitoring`](https://github.com/mabdullah-younas/vegetation-monitoring) | Earth Observation & Causal Inference | Sentinel-2 L2A Harmonized + Google Earth Engine, BACI Difference-in-Differences (bootstrap CIs), Mann–Kendall/Pettitt trends, RESTREND climate attribution, dual-mode Streamlit |
| [`covid-anomaly-big-data`](https://github.com/mabdullah-younas/covid-anomaly-big-data) | Big Data & Anomaly Detection | 1.70M HHS hospital records, Polars/Zstd Parquet Medallion (`-87.9%`), past-only `shift(1)` features, hybrid Robust Z + Isolation Forest/LOF, synthetic shock validation |
| [`pakistan-heart-disease-analytics`](https://github.com/mabdullah-younas/pakistan-heart-disease-analytics) | Applied Statistics & Clinical ML | Uncovered `58.2%` duplicate-row leakage (`368 → 154` unique), BH-FDR inference, low-VIF Logit/MNLogit (`max VIF = 1.89`), 5-fold CV, 4-module R/Shiny app |

---

## Featured Projects by Domain

### AI Application Engineering & Medical AI
- **[`ai-genius`](https://github.com/mabdullah-younas/ai-genius)** — Production-hardened Node.js/Express 5 AI backend combining streaming JSONL Hybrid RAG (Okapi BM25 + L2-normalized hashed vectors with Reciprocal Rank Fusion), near-duplicate suppression & token-budget context packing, a native **Model Context Protocol (MCP)** `stdio` JSON-RPC 2.0 server (`rag_search`, `rag_answer`, `rag_ingest`, `cache_metrics`), single-flight request coalescing, two-tier LRU+TTL caching (`281.2×` warm speedup), SHA-256 JWT refresh-token rotation with replay revocation, and Docker Compose + GitHub Actions CI.
- **[`crc-pathassist`](https://github.com/mabdullah-younas/crc-pathassist)** — Privacy-preserving, offline colorectal cancer pathology research prototype running `gemma4:e4b` locally via Ollama. Decouples visual morphology extraction (Call 1) from staging concordance (Call 2) to mitigate anchoring bias, enforces Pydantic v2 schemas and deterministic Python `pT` consistency checks, and verifies core logic + temp-file cleanup with `19` passing `pytest` tests.
- **[`smart-health-emergency-triage`](https://github.com/mabdullah-younas/smart-health-emergency-triage)** — Modular computational healthcare prototype pairing a complete $3^6 = 729$-rule Mamdani fuzzy inference engine (0 dead zones, vital-sign sensitivity curves) and a from-scratch A\* ambulance routing engine verified against Dijkstra's algorithm (`100%` exact optimal cost match, `-49.99%` average node expansions).

### Time-Series Forecasting, Earth Observation & Big Data
- **[`precon-rebound-forecasting`](https://github.com/mabdullah-younas/precon-rebound-forecasting)** — 8-stage smart-grid analytics framework on 1-minute PRECON residential meter data (`2,756` outage events across `41` active houses). Combines counterfactual baseline modeling, db4 wavelet & NILM sub-metering audits, leak-free XGBoost + SHAP (`5-fold CV R² = 0.774`, `Test R² = 0.760`), 41-fold Leave-One-House-Out zero-shot validation (`82.9%` of houses $\ge 0.50\ R^2$), chronological stability tests, and 20-house LV feeder Demand-Side Management (DSM) simulations reducing peak rebound by **31.8%** (up to **40.9%**).
- **[`vegetation-monitoring`](https://github.com/mabdullah-younas/vegetation-monitoring)** — Sentinel-2 (`S2_SR_HARMONIZED`) and Google Earth Engine remote sensing suite monitoring afforestation recovery across four Punjab districts ($26{,}592\text{ km}^2$) and targeted UGPP plantation polygons (2019–2025) using radiometrically scaled spectral indices, BACI Difference-in-Differences against $500\text{–}2000\text{ m}$ control buffer rings, Mann–Kendall/Pettitt trends, RESTREND climate attribution (CHIRPS + ERA5-Land), and a dual-mode Streamlit dashboard.
- **[`covid-anomaly-big-data`](https://github.com/mabdullah-younas/covid-anomaly-big-data)** — Polars/Parquet Medallion pipeline processing `1,698,334 × 94` U.S. HHS/CDC hospital capacity records (`2020–2024`). Resolves overlapping Friday/Sunday reporting series and `-999999` privacy sentinels, engineers perturbation-verified past-only rolling features, classifies `923,894` hospital-weeks into operational vs. reporting/DQ anomalies, validates hybrid sensitivity on `20,000` synthetic shocks (`88.7%–99.5%` recall on severe/extreme surges), and includes a 6-section Streamlit dashboard.

### Applied Statistics, Calibration & Algorithmic Fairness
- **[`pakistan-heart-disease-analytics`](https://github.com/mabdullah-younas/pakistan-heart-disease-analytics)** — Reproducible statistical inference and linked 4-module R/Shiny analytics on the Open Data Pakistan Heart Patients cohort. Audited and eliminated `214` exact duplicate rows (`58.2%`) that inflated naive CV metrics, delivering deduplicated BH-FDR inference, binary & multinomial logistic regression, leakage-free 5-fold CV (`HistGradientBoosting` Mortality ROC-AUC `0.867`), and risk-ordered PCA/K-Means phenotypes.
- **[`employee-attrition-statistical-modeling`](https://github.com/mabdullah-younas/employee-attrition-statistical-modeling)** — Statistical inference, calibrated modeling, and subgroup fairness audit on the IBM HR Analytics benchmark (`n = 1,470`). Pairs Mann–Whitney/Chi-square + BH-FDR with multivariable Logit (`McFadden R² = 0.253`), calibrated 5-fold CV (`L2 LogisticRegression` ROC-AUC `0.831`, `ECE = 0.023`), and EEOC four-fifths / Equalized Odds audits across `Gender`, `AgeGroup`, and `MaritalStatus`.

---

## Core Technical Stack

| Area | Tools & Methods |
|---|---|
| **Languages** | Python, JavaScript / TypeScript (Node.js), R, SQL |
| **AI Engineering & Deployment** | Hybrid RAG (BM25 + Vector RRF), Model Context Protocol (MCP JSON-RPC 2.0), Ollama (Local VLMs/LLMs), FastAPI, Express 5, Pydantic v2, Docker / Docker Compose, GitHub Actions CI |
| **Data, Time-Series & Big Data** | Polars, Pandas, NumPy, PyArrow, Parquet (Medallion architecture), Wavelets (db4), XGBoost, SHAP |
| **Statistics, Fairness & Causal** | SciPy, Statsmodels, scikit-learn, BH-FDR, Logit/MNLogit, Probability Calibration, Algorithmic Fairness, Difference-in-Differences (BACI / DiD), Mann–Kendall / Pettitt, RESTREND |
| **Geospatial & Visualization** | Google Earth Engine, Sentinel-2 L2A, MODIS LAI, CHIRPS, ERA5-Land, Streamlit, R/Shiny, React / Vite, Matplotlib, Seaborn, Plotly |
| **Security & Verification** | JWT Refresh-Token Rotation, RBAC, Rate Limiting, `pytest`, `node:test`, MongoDB |

---

## Engineering & Research Standards

- **Data Integrity First:** Automated deduplication, leakage perturbation checks, sentinel auditing, and strict in-fold preprocessing.
- **Statistical Rigor:** Effect sizes, confidence intervals, multiple-testing control (BH-FDR), VIF diagnostics, cross-entity validation (LOHO-CV), and probability calibration.
- **Systems & Deployment Depth:** Streaming ingestion, LRU caching, single-flight coalescing, MCP tool standardization, Dockerized services, and automated CI test suites.
- **Transparent Limitations:** Explicit separation of observational association vs. causation, synthetic validation vs. real-world ground truth, and research prototypes vs. clinical tools.

---

## Contact

- **GitHub:** [github.com/mabdullah-younas](https://github.com/mabdullah-younas)
- **Email:** `mabdullah.younasr@gmail.com`
- **LinkedIn:** [linkedin.com/in/muhammad-abdullah-younas-](https://www.linkedin.com/in/muhammad-abdullah-younas-)
