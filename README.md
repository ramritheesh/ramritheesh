# Ram Ritheesh

**2026 B.Tech Graduate in Robotics and Artificial Intelligence** | Bangalore Institute of Technology (`CGPA: 8.63 / 10`) | Bengaluru, India

**Open to Full-Time Roles & Paid Internships:** AI/ML Engineer · Generative AI / RAG Engineer · Data Scientist · Python Backend / Software Engineer

- **GitHub:** [github.com/ramritheesh](https://github.com/ramritheesh)
- **LinkedIn:** [linkedin.com/in/k-v-ram-ritheesh](https://www.linkedin.com/in/k-v-ram-ritheesh/)
- **Email:** [ram123ritheesh@gmail.com](mailto:ram123ritheesh@gmail.com)

---

## About Me

I build end-to-end AI/ML, Retrieval-Augmented Generation (RAG), and Python backend systems—from data validation, feature engineering, and model evaluation to FastAPI services, containerization, and automated test suites.

- **Core Focus:** Local & API-backed RAG architectures, tabular ML pipelines with explainability (SHAP, permutation importance), FastAPI REST services, and reproducible testing/CI.
- **Languages & Frameworks:** Python, SQL (PostgreSQL, SQLite FTS5, DuckDB), TypeScript, JavaScript, Java, FastAPI, React, Streamlit, Docker, GitHub Actions.
- **ML & AI Tooling:** scikit-learn, XGBoost, PyTorch, Sentence Transformers, Hugging Face, Ollama, MLflow, SHAP, pandas, NumPy, Pydantic v2, Pytest, Ruff.

---

## Featured Projects

| Project | Domain | Highlights & Verified Engineering Details | Repository |
|---|---|---|---|
| **Codebase Intelligence RAG** | RAG / GenAI / Python | Indexes codebases via stdlib Python AST & overlapping line windows; hybrid SQLite FTS5 BM25 + `all-MiniLM-L6-v2` RRF retrieval (`k=60`); deterministic pre-LLM abstention; claim-level citation verification on local Ollama (`qwen2.5:0.5b`); **67/67 `unittest` tests pass**; Python CI. | [ramritheesh/codebase-intelligence-rag](https://github.com/ramritheesh/codebase-intelligence-rag) |
| **Dukan Shati (దుకాణ్ సాథీ)** | Voice AI / Full-Stack / FinTech | Bilingual Telugu (`te-IN`), Romanized Telugu & Indian English voice-first kirana bookkeeping assistant; deterministic regex/phonetic parser; mandatory 2-step confirmation card; integer-paise atomic SQLite ledger; env-validated CORS; Docker Compose + Nginx; **46 backend Pytest + 3 frontend test scripts pass**; multi-job CI. | [ramritheesh/dukan-shati](https://github.com/ramritheesh/dukan-shati) |
| **MLOps Classification Pipeline** | MLOps / FastAPI / MLflow | Leakage-safe scikit-learn `Pipeline` on Wisconsin benchmark (`N=569`); 5-fold Stratified CV (`LogisticRegression` champion: **98.25%** test accuracy, **0.9762** F1 Malignant, **0.9954** ROC-AUC); MLflow SQLite tracking & Model Registry; non-root Docker; Ruff + **38/38 Pytest tests** + CI container checks. | [ramritheesh/mlops-classification-pipeline](https://github.com/ramritheesh/mlops-classification-pipeline) |
| **RazorGuard** | Applied ML / Fraud / SHAP | Synthetic payment fraud risk engine (`10,000` transactions) with chronological split, behavioral velocity features, cost-sensitive threshold tuning (`FP=₹20`, `FN=₹500` → `0.18` threshold, **0.9055** ROC-AUC, **61.9%** recall), SHAP `TreeExplainer` explanations, FastAPI API, and React dashboard. | [ramritheesh/razorguard](https://github.com/ramritheesh/razorguard) |
| **Customer Churn Prediction** | Data Science / Streamlit | Leakage-safe `ColumnTransformer` pipelines comparing Logistic Regression, Random Forest (**0.8438** ROC-AUC, **79.41%** recall), and XGBoost on IBM Telco (`7,043` rows); 6-page Streamlit dashboard; Ruff + **14/14 Pytest tests**. | [ramritheesh/Customer-Churn-Prediction](https://github.com/ramritheesh/Customer-Churn-Prediction) |
| **Egg Segmentation & Tracking** | Computer Vision / Robotics & AI | Compares SAM pseudo-labels with classical HSV/GrabCut segmentation (IoU, Dice, Precision, Recall) and implements motion-aware centroid tracking on video (`OpenCV`, `PyTorch`, `segment-anything`). | [ramritheesh/egg-segmentation-tracking](https://github.com/ramritheesh/egg-segmentation-tracking) |

### Additional Projects
- **Career.OS — AI Career Assistant:** Full-stack Express/MongoDB/React career tool with JWT auth, PDF resume parsing, Hugging Face embeddings, and Gemini RAG chat ([career-os-ai-career-assistant](https://github.com/ramritheesh/career-os-ai-career-assistant)).
- **ScamShield AI:** Full-stack React 19 + FastAPI + Gemini (`gemini-3.6-flash`) app for text/screenshot scam detection and interactive recovery checklists ([ScamShield-AI](https://github.com/ramritheesh/ScamShield-AI)).
- **Olist Customer & Revenue Intelligence:** Six-stage PostgreSQL analytics workflow (`DATE_TRUNC` cohorts, retention, delivery delay impact) paired with Power BI report pages ([olist-customer-revenue-intelligence](https://github.com/ramritheesh/olist-customer-revenue-intelligence)).
- **Enterprise Knowledge RAG:** FastAPI + ChromaDB + Ollama RAG prototype with retrieval/answer evaluation scripts and a pytest suite ([enterprise-knowledge-rag](https://github.com/ramritheesh/enterprise-knowledge-rag)).

---

## Open-Source Contributions

| Upstream Repository | Contribution | Pull Request & Status |
|---|---|---|
| `mozarkai/optics-framework` | Added unit tests covering SDK error definitions and screen error detection (`tests/units/test_optics.py`, +235 lines) | [PR #1378](https://github.com/mozarkai/optics-framework/pull/1378) *(Open)* |
| `scikit-learn-contrib/imbalanced-learn` | Added feature-count validation and unit tests for `ValueDifferenceMetric` (`imblearn/metrics/pairwise.py`) | [PR #1235](https://github.com/scikit-learn-contrib/imbalanced-learn/pull/1235) *(Open)* |
| `scikit-learn-contrib/imbalanced-learn` | Documentation typo fix in introduction (`doc/introduction.rst`) | [PR #1209](https://github.com/scikit-learn-contrib/imbalanced-learn/pull/1209) *(Open)* |
| `supreetha9/saas-growth-analytics` | Submitted 18-file PR adding SQL marts, 6 Streamlit analytics pages, tests (also in fork [saas-product-growth-revenue-intelligence](https://github.com/ramritheesh/saas-product-growth-revenue-intelligence)), and Poetry Streamlit deployment fix | [PR #1](https://github.com/supreetha9/saas-growth-analytics/pull/1) *(Open)* |

---

## Experience

**Project Intern · KodNest Technologies** *(Feb 2026 – May 2026)*
- Built **FastAPI** microservice components with **Pydantic** contracts between services.
- Automated ingestion validation that filtered malformed inputs with **95% precision**.
- Wrote **Pytest** unit and regression suites that caught **25+** integration bugs before staging.
- Built Power BI and Excel reports for team leads and documented runbooks and test logs using Git/GitHub.

---

## Education & Certifications

- **B.Tech, Robotics and Artificial Intelligence** — Bangalore Institute of Technology (2022–2026) | **CGPA: 8.63/10**
- AI/ML Specialization — **Infosys**
- Introduction to Machine Learning — **NPTEL**
- Full-Stack Web Development — **Internshala**
- AI Foundation Course — **Jio Institute**
