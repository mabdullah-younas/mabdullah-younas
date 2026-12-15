# Muhammad Abdullah Younas

**AI Engineer | Medical AI Research | Computational Pathology**  
Final-year BS Data Science Student · Air University, Islamabad, Pakistan

I design and evaluate reproducible AI systems across **medical AI and computational pathology**, **LLM/RAG/MCP application engineering**, and **statistical and time-series modelling**. My work emphasizes data integrity, leakage-free validation, deterministic verification layers, and transparent reporting of methodological limitations.

**Supporting expertise:** Reliable AI systems · RAG & MCP servers · Applied statistics · Time-series forecasting · Geospatial analytics

---

## Primary Technical Specialization

- **Medical AI & Computational Pathology:** Offline vision-language pathology workflows (Gemma 4 via Ollama), whole-slide patch sampling, deterministic CAP/AJCC validation rules, and clinical risk modelling.
- **AI Application & Systems Engineering:** Hybrid BM25 + vector retrieval (Reciprocal Rank Fusion), Model Context Protocol (MCP) JSON-RPC 2.0 tool servers, LRU caching, single-flight coalescing, JWT rotation/RBAC, and Dockerized FastAPI/Node.js services.
- **Statistical & Time-Series Modelling:** Leakage-free cross-validation (including Leave-One-House-Out and chronological splits), SHAP interpretability, Benjamini-Hochberg FDR control, probability calibration, and quasi-experimental causal inference (DiD / BACI).

---

## Three Flagship Projects

### 1. [`crc-pathassist`](https://github.com/mabdullah-younas/crc-pathassist) — Local-First Colorectal Cancer Pathology Research Prototype
Privacy-preserving histopathology assistant running `gemma4:e4b` locally via Ollama with zero external API calls. Uses a two-stage decoupled architecture (Call 1 images-only morphology; Call 2 text-only concordance) designed to mitigate staging anchoring bias, backed by deterministic Python `pT` consistency & indeterminate-concordance validators, Pydantic v2 schemas, a FastAPI backend, and a React 19 UI (`19` passing `pytest` tests; research prototype only, not clinically validated).

### 2. [`ai-genius`](https://github.com/mabdullah-younas/ai-genius) — Hybrid RAG, MCP Tool Server & AI Backend Platform
Production-oriented Node.js/Express 5 AI engineering backend combining streaming JSONL Hybrid RAG (Okapi BM25 + 256-d dense hashed vectors with Reciprocal Rank Fusion, `16,986` chunks/s on a 5,000-chunk synthetic benchmark), a native **MCP JSON-RPC 2.0 `stdio` server** and HTTP bridge (`rag_search`, `rag_answer`, `rag_ingest`, `cache_metrics`), two-tier LRU+TTL caching, single-flight request coalescing, SHA-256 JWT refresh-token rotation with replay revocation, Docker Compose, and GitHub Actions CI (`7` passing `node:test` suites).

### 3. [`precon-rebound-forecasting`](https://github.com/mabdullah-younas/precon-rebound-forecasting) — Post-Outage Electricity Rebound Forecasting & DSM Policy Analysis
8-stage smart-grid research pipeline on 1-minute PRECON residential meter data (`2,756` outage events across `41` active houses). Combines counterfactual baselines, db4 wavelets, leak-free XGBoost + SHAP (`5-fold CV R² = 0.774`, `Test R² = 0.760`), 41-fold Leave-One-House-Out zero-shot validation (`median R² = 0.653`), chronological stability evaluation, and 20-house low-voltage feeder Demand-Side Management (DSM) simulations reducing peak rebound by **31.8%** (up to **40.9%**). Connected to an accepted **ICET 2026** conference paper.

---

## Selected Additional Projects

| Project | Domain | Key Verified Contribution |
|---|---|---|
| [`vegetation-monitoring`](https://github.com/mabdullah-younas/vegetation-monitoring) | Earth Observation & Causal Inference | Sentinel-2 L2A Harmonized + Google Earth Engine suite for UGPP afforestation monitoring (`26,592 km²`); BACI DiD with bootstrap CIs, Mann–Kendall/Pettitt trends, RESTREND climate attribution, dual-mode Streamlit app (`12` passing unit tests) |
| [`covid-anomaly-big-data`](https://github.com/mabdullah-younas/covid-anomaly-big-data) | Big Data & Anomaly Detection | Polars/Zstd Parquet Medallion pipeline on `1.70M` U.S. HHS hospital capacity rows (`-87.9%` size); past-only `shift(1)` features, hybrid Robust Z + Isolation Forest/LOF, synthetic shock validation, 6-section Streamlit dashboard |
| [`pakistan-heart-disease-analytics`](https://github.com/mabdullah-younas/pakistan-heart-disease-analytics) | Applied Statistics & Clinical ML | Uncovered `58.2%` exact duplicate-row leakage (`368 → 154` unique patients) in Open Data Pakistan cohort; BH-FDR inference, low-VIF Logit/MNLogit (`max VIF = 1.89`), 5-fold CV (`HistGradientBoosting` ROC-AUC `0.867`), 4-module R/Shiny app (`4` passing tests) |
| [`employee-attrition-statistical-modeling`](https://github.com/mabdullah-younas/employee-attrition-statistical-modeling) | Statistical Modelling & Fairness | Clean-room IBM HR (`n = 1,470`) study pairing BH-FDR inference, multivariable Logit (`McFadden R² = 0.253`), calibrated 5-fold CV (`ECE = 0.023`), and EEOC four-fifths / Equalized Odds audits (`10` passing tests) |
| [`smart-health-emergency-triage`](https://github.com/mabdullah-younas/smart-health-emergency-triage) | Clinical Decision Support & Search | Pure-NumPy Mamdani fuzzy triage (`729/729` rules, 0 dead zones) + provably admissible/consistent A\* vs. Dijkstra emergency routing (`-49.99%` node expansions; `7` passing tests) |

---

## Research & Publications

- **ICET 2026 (Accepted Conference Paper):** Post-outage residential electricity demand rebound forecasting, cross-house generalization, and demand-side management policy simulation on the PRECON smart-meter cohort. Associated code and figures: [`precon-rebound-forecasting`](https://github.com/mabdullah-younas/precon-rebound-forecasting) *(proceedings link / DOI will be added upon formal publication)*.
- **Active Research Interests:** Local-first multimodal models for computational pathology, deterministic verification layers for clinical VLMs, uncertainty calibration, and leakage-free validation on small clinical cohorts.

---

## Professional Experience

- **Data Science Intern — Upscaling of Green Pakistan Programme (UGPP), Ministry of Climate Change & Environmental Coordination (2025)**  
  Conducted multi-district Sentinel-2 and Google Earth Engine vegetation cover analysis across Punjab and targeted plantation sites, later engineered into the reproducible open-source evaluation suite [`vegetation-monitoring`](https://github.com/mabdullah-younas/vegetation-monitoring).

---

## Technical Expertise

- **Languages:** Python, JavaScript / TypeScript (Node.js), R, SQL
- **Medical AI & AI Engineering:** Ollama (local VLMs/LLMs), Hybrid RAG (BM25 + Vector RRF), Model Context Protocol (MCP), FastAPI, Express 5, Pydantic v2, React / Vite, Docker, GitHub Actions CI
- **ML, Statistics & Time-Series:** scikit-learn, XGBoost, SHAP, SciPy, Statsmodels, Wavelets (db4), Probability Calibration, Algorithmic Fairness, Difference-in-Differences (BACI / DiD), Mann–Kendall / Pettitt
- **Data & Geospatial:** Polars, Pandas, NumPy, PyArrow, Parquet (Medallion architecture), Google Earth Engine, Sentinel-2 L2A, Streamlit, R/Shiny

---

## Engineering & Research Standards

- **Data Integrity & Leakage Control:** Automated duplicate detection, strictly in-fold preprocessing, past-only temporal shifts, and entity-grouped validation (LOHO-CV).
- **Statistical Rigor:** Effect sizes, confidence intervals, multiple-testing correction (BH-FDR), VIF diagnostics, and calibration metrics over headline accuracy.
- **Reproducibility & Verification:** Scripted data ingestion, automated test suites (`pytest`, `unittest`, `node:test`), pinned/bounded environments, and explicit limitation disclosures.

---

## Contact

- **Email:** `mabdullah.younasr@gmail.com`
- **LinkedIn:** [linkedin.com/in/muhammad-abdullah-younas-](https://www.linkedin.com/in/muhammad-abdullah-younas-)
- **GitHub:** [github.com/mabdullah-younas](https://github.com/mabdullah-younas)
