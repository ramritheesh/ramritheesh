<div align="center">

<img src="assets/hero-banner.png" alt="Ram Ritheesh — AI/ML, Grounded RAG & FastAPI Systems" width="100%" />

<br />
<br />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-k--v--ram--ritheesh-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/k-v-ram-ritheesh/)
[![Email](https://img.shields.io/badge/Email-ram123ritheesh%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ram123ritheesh@gmail.com)
[![YouTube Demo](https://img.shields.io/badge/Live%20Demo-Dukan%20Shati-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/LdlShvv0FG4)
[![Open to Work](https://img.shields.io/badge/Open%20To-Full--Time%20%26%20Internships-10B981?style=for-the-badge)](mailto:ram123ritheesh@gmail.com)

</div>

---

### Why My Systems Don't Stop at `model.fit()`

Most student portfolios end inside a Jupyter notebook. Every flagship repository here is built around **a real failure mode**—how retrieval breaks on exact identifiers, why voice AI shouldn't write straight to a ledger, or how threshold tuning changes under asymmetric fraud costs—and backed by **CI, containerization, and automated test suites**:

| Failure Mode Solved | Engineering Decision | Verified Proof | System |
|---|---|---|---|
| **LLM Hallucinations on Unseen Repos** | Python AST + 50-line chunking, SQLite FTS5 BM25 + `all-MiniLM-L6-v2` RRF (`k=60`), pre-LLM abstention & citation verifier | **67/67 `unittest` tests pass** · Python CI | [`codebase-intelligence-rag`](https://github.com/ramritheesh/codebase-intelligence-rag) |
| **Noisy Voice ASR Corrupting Balances** | Deterministic Telugu (`te-IN`)/Romanized/English parser, mandatory 2-step confirmation card & integer-paise atomic SQLite ledger | **46 Pytest + 3 frontend tests pass** · multi-job CI | [`dukan-shati`](https://github.com/ramritheesh/dukan-shati) |
| **Asymmetric Fraud Costs (`FP=₹20`, `FN=₹500`)** | Chronological split on 10,000 transactions, velocity features, `0.18` threshold tuning, `SHAP TreeExplainer` & FastAPI | **0.9055 ROC-AUC** · **61.9% recall** | [`razorguard`](https://github.com/ramritheesh/razorguard) |
| **Notebook-to-Service Drift** | Leakage-safe scikit-learn `Pipeline`, 5-fold Stratified CV, MLflow SQLite Registry, non-root Docker & Ruff | **98.25% acc · 0.9954 ROC-AUC · 38/38 Pytest** | [`mlops-classification-pipeline`](https://github.com/ramritheesh/mlops-classification-pipeline) |

---

## Featured Systems

### 1. [Codebase Intelligence RAG](https://github.com/ramritheesh/codebase-intelligence-rag) — `RAG · Python AST · SQLite FTS5 · Ollama`
Local-first code search and grounded Q&A engine engineered to retrieve exact symbols *and* semantic intent without external LLM APIs.
- Indexes codebases via stdlib Python `ast` and overlapping line windows; executes hybrid **SQLite FTS5 BM25 + `all-MiniLM-L6-v2`** retrieval fused via **Reciprocal Rank Fusion (`k=60`)**.
- Gates unsupported queries with deterministic pre-LLM abstention and verifies claim-level line citations on local **Ollama (`qwen2.5:0.5b`)**, backed by **67/67 `unittest` tests** and Python CI.

<details>
<summary>Inspect Architecture & Engineering Breakdown</summary>

1. **Ingestion:** Python stdlib `ast` extracts classes, methods, and exact line bounds; non-Python/unparseable files fall back to overlapping line windows.
2. **Dual Retrieval + RRF:** Lexical FTS5 handles dotted/underscored identifiers where dense vectors lose precision; cosine search catches conceptual queries; RRF (`k=60`) merges ranks cleanly.
3. **Abstention & Verification:** Deterministic checks reject missing entities before generation, while post-generation verification inspects `[file:start-end]` line bounds.

</details>

---

### 2. [Dukan Shati (దుకాణ్ సాథీ)](https://github.com/ramritheesh/dukan-shati) — `Voice AI · FastAPI · React · Docker` · [Watch Demo](https://youtu.be/LdlShvv0FG4)
Bilingual **Telugu (`te-IN`), Romanized Telugu, and Indian English** voice-first bookkeeping assistant designed for noisy neighborhood kirana counters.
- Replaces slow cloud LLM parsing on short counter utterances with a deterministic regex/phonetic parser and enforces a **mandatory 2-step editable confirmation card** before database writes.
- Commits all currency amounts in **atomic integer-paise SQLite transactions**, configures environment-validated CORS, ships with Docker Compose + Nginx, and passes **46 backend Pytest + 3 frontend test scripts** under multi-job CI.

<details>
<summary>Inspect Safety Controls & Stack Details</summary>

- **Cross-Script Entity Resolution:** Maps spoken Telugu script and Romanized spellings to the same customer ledger (`normalized_name`).
- **Financial Integrity:** Positive integer paise (`₹1 = 100 paise`) plus unique `idempotency_key` protection prevents float rounding drift and duplicate mobile retries.

</details>

---

### 3. [MLOps Classification Pipeline](https://github.com/ramritheesh/mlops-classification-pipeline) — `MLOps · MLflow · FastAPI · Docker`
End-to-end reproducible binary classification pipeline built on the Wisconsin benchmark (`N=569`) with zero train/test leakage.
- Compares baselines across 5-fold Stratified CV (`LogisticRegression` champion: **98.25%** test accuracy, **0.9762** F1 Malignant, **0.9954** ROC-AUC) tracked in **MLflow SQLite + Model Registry**.
- Packaged in a **non-root Docker container** and gated by Ruff + **38/38 Pytest tests** + CI container checks.

---

### 4. [RazorGuard](https://github.com/ramritheesh/razorguard) — `Applied ML · Fraud · SHAP · FastAPI`
Real-time synthetic payment fraud risk engine (`10,000` transactions) designed around explicit business error costs rather than a naive `0.5` cutoff.
- Uses a chronological split, behavioral velocity features, and cost-sensitive threshold tuning (`FP=₹20`, `FN=₹500` → **`0.18` threshold**, **0.9055** ROC-AUC, **61.9%** recall).
- Serves `ALLOW / REVIEW / BLOCK` decisions via FastAPI with **SHAP `TreeExplainer`** feature explanations and a React dashboard.

---

### 5. [Customer Churn Prediction](https://github.com/ramritheesh/Customer-Churn-Prediction) — `Data Science · Streamlit · Pytest`
Retention analytics and churn prediction pipeline on the IBM Telco dataset (`7,043` rows) using leakage-safe `ColumnTransformer` pipelines.
- Benchmarks Logistic Regression, Random Forest (**0.8438** ROC-AUC, **79.41%** recall), and XGBoost inside a **6-page Streamlit dashboard**, verified with Ruff and **14/14 Pytest tests**.

---

### 6. [Egg Segmentation & Tracking](https://github.com/ramritheesh/egg-segmentation-tracking) — `Computer Vision · PyTorch · OpenCV`
Robotics & AI computer vision pipeline pairing deep foundation-model pseudo-labels with classical vision baselines.
- Compares **SAM (`segment-anything`)** pseudo-labels against classical **HSV/GrabCut** segmentation (IoU, Dice, Precision, Recall) and implements **motion-aware centroid tracking** on video using OpenCV and PyTorch.

---

### More Built & Verified Projects

| Project | Stack & Core Contribution | Repository |
|---|---|---|
| **Career.OS — AI Career Assistant** | Express, MongoDB, React, JWT auth, PDF resume parsing, Hugging Face embeddings & Gemini RAG chat | [`career-os-ai-career-assistant`](https://github.com/ramritheesh/career-os-ai-career-assistant) |
| **ScamShield AI** | React 19, FastAPI & Gemini (`gemini-3.6-flash`) text/screenshot scam classifier + interactive recovery checklists | [`ScamShield-AI`](https://github.com/ramritheesh/ScamShield-AI) |
| **Olist Customer & Revenue Intelligence** | 6-stage PostgreSQL analytics workflow (`DATE_TRUNC` cohorts, retention, delivery delay impact) + Power BI | [`olist-customer-revenue-intelligence`](https://github.com/ramritheesh/olist-customer-revenue-intelligence) |
| **Enterprise Knowledge RAG** | FastAPI + ChromaDB + Ollama RAG prototype with retrieval/answer evaluation scripts and a pytest suite | [`enterprise-knowledge-rag`](https://github.com/ramritheesh/enterprise-knowledge-rag) |

---

## Experience

**Project Intern · KodNest Technologies** *(Feb 2026 – May 2026)*
- Built **FastAPI** microservice components with **Pydantic** contracts between services.
- Automated ingestion validation that filtered malformed inputs with **95% precision**.
- Wrote **Pytest** unit and regression suites that caught **25+** integration bugs before staging.
- Built Power BI and Excel reports for team leads and documented runbooks and test logs using Git/GitHub.

---

## Open-Source Contributions

| Upstream Repository | Contribution | Pull Request |
|---|---|---|
| `mozarkai/optics-framework` | Added unit tests covering SDK error definitions and screen error detection (`tests/units/test_optics.py`, +235 lines) | [PR #1378](https://github.com/mozarkai/optics-framework/pull/1378) *(Open)* |
| `scikit-learn-contrib/imbalanced-learn` | Added feature-count validation and unit tests for `ValueDifferenceMetric` (`imblearn/metrics/pairwise.py`) | [PR #1235](https://github.com/scikit-learn-contrib/imbalanced-learn/pull/1235) *(Open)* |
| `scikit-learn-contrib/imbalanced-learn` | Documentation typo fix in introduction (`doc/introduction.rst`) | [PR #1209](https://github.com/scikit-learn-contrib/imbalanced-learn/pull/1209) *(Open)* |
| `supreetha9/saas-growth-analytics` | Submitted 18-file PR adding SQL marts, 6 Streamlit analytics pages, tests (also in fork [`saas-product-growth-revenue-intelligence`](https://github.com/ramritheesh/saas-product-growth-revenue-intelligence)), and Poetry Streamlit deployment fix | [PR #1](https://github.com/supreetha9/saas-growth-analytics/pull/1) *(Open)* |

---

## Technical Stack & Credentials

| Focus Area | Technologies & Tools |
|---|---|
| **Languages & Data** | `Python` · `SQL (PostgreSQL, SQLite FTS5, DuckDB)` · `TypeScript` · `JavaScript` · `Java` · `pandas` · `NumPy` |
| **AI, RAG & ML** | `scikit-learn` · `XGBoost` · `PyTorch` · `Sentence Transformers` · `Hugging Face` · `Ollama` · `MLflow` · `SHAP` |
| **APIs, UI & Quality** | `FastAPI` · `Pydantic v2` · `React` · `Streamlit` · `Docker` · `GitHub Actions` · `Pytest` · `Ruff` |

- **Education:** B.Tech, Robotics and Artificial Intelligence — **Bangalore Institute of Technology** (2022–2026) | **CGPA: 8.63 / 10**
- **Certifications:** AI/ML Specialization (**Infosys**) · Introduction to Machine Learning (**NPTEL**) · Full-Stack Web Development (**Internshala**) · AI Foundation Course (**Jio Institute**)

---

<div align="center">

**Let's build something reliable.**<br />
[GitHub](https://github.com/ramritheesh) · [LinkedIn](https://www.linkedin.com/in/k-v-ram-ritheesh/) · [ram123ritheesh@gmail.com](mailto:ram123ritheesh@gmail.com)

</div>
