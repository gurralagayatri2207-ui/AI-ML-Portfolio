# AI/ML Engineering Portfolio

## Gayatri Sowmya Gurrala

**2025 Computer Science Engineering Graduate | Machine Learning | Generative AI | Data Engineering**

Based in Hyderabad, India. Open to entry-level AI/ML engineering, applied AI, generative AI and data science opportunities.

[GitHub profile](https://github.com/gurralagayatri2207-ui) · [LinkedIn](https://www.linkedin.com/in/gayatri-sowmya-gurrala-3953873a0)

**[View the portfolio website](https://gurralagayatri2207-ui.github.io/AI-ML-Portfolio/)**

## All projects

| Project | Domain | Evidence |
|---|---|---|
| [FraudShield](#fraudshield) | Applied ML | 0.903 PR-AUC on a held-out sample of 46,851 simulated transactions |
| [CiteLens](#citelens) | Generative AI / RAG | Hybrid search, reranking, verifiable page citations and abstention |
| [Olist ELT](#olist-elt) | Data engineering | 1.55M source records, 26 SQL warehouse models, 217 passing dbt tests |
| [Brain MRI classification](#brain-mri-classification) | Computer vision | Exploratory CNN and ResNet50 experiments; image-level evaluation |
| [Bitcoin forecasting](#bitcoin-forecasting) | Time series | Historical market data and actual-vs-predicted visualizations |
| [RewardStream](#rewardstream) | Backend engineering | Transactional outbox, idempotency, append-only ledger and secure REST APIs |

All results below refer to documented local experiments. They do not represent commercial deployment or professional employment.

## FraudShield

**Explainable transaction fraud detection and investigation platform**

**Stack:** Python, LightGBM, scikit-learn, SHAP, FastAPI, React

**Problem:** Score simulated financial transactions for risk-based analyst review rather than automatically blocking transactions.

**Implementation:** Chronological splitting and deterministic card-hash sampling, feature engineering, candidate model comparison, validation-selected decision thresholds, explainability, drift monitoring and investigation workflows.

```mermaid
flowchart LR
    A[Simulated transactions] --> B[Feature engineering]
    B --> C[Chronological model evaluation]
    C --> D[LightGBM risk score]
    D --> E[Explanation and case review]
```

| Held-out sample metric | Result |
|---|---:|
| Source records validated | 1,852,394 |
| Evaluated sample | 155,899 |
| Test records | 46,851 |
| PR-AUC | 0.902745 |
| Precision | 65.18% |
| Recall | 89.02% |
| F1 | 75.26% |

These are results from the documented December 13, 2026 experiment on a subset of the simulated Sparkov dataset, not live financial performance.

[Source code and demo screenshots](https://github.com/gurralagayatri2207-ui/Fraud-Detection-System)

<details>
<summary>View project screenshot</summary>

![FraudShield transaction replay dashboard](https://github.com/gurralagayatri2207-ui/Fraud-Detection-System/raw/refs/heads/main/docs/screenshots/overview.png)

</details>

## CiteLens

**Evidence-grounded document search and retrieval-augmented answers**

**Stack:** Python, FastAPI, Qdrant, Redis/RQ, React, BGE, MiniLM

**Problem:** Retrieve relevant evidence from text PDFs and present verifiable quotations with source-page references.

**Implementation:** Page-aware parsing and chunking, dense and sparse retrieval, reciprocal rank fusion, cross-encoder reranking, evidence validation, abstention and collection-level access controls.

```mermaid
flowchart LR
    A[PDFs] --> B[Parse and chunk]
    B --> C[Dense and sparse index]
    C --> D[Hybrid retrieval]
    D --> E[Rerank]
    E --> F[Verifiable citations or abstention]
```

Measurement includes retrieval quality and citation evaluation. The illustrated FinanceBench run covers 11 of 150 questions whose source documents were available. The default answer provider selects evidence deterministically; optional LLMs select source IDs.

[Source code, architecture, evaluation and demo screenshots](https://github.com/gurralagayatri2207-ui/Cite-Lens)

<details>
<summary>View project screenshot</summary>

![CiteLens document search answer with a page citation](https://github.com/gurralagayatri2207-ui/Cite-Lens/raw/refs/heads/main/docs/screenshots/cited-answer.png)

</details>

## Olist ELT

**Reproducible e-commerce warehouse and analytics pipeline**

**Stack:** Python, SQL, PostgreSQL, dbt, Docker Compose, pytest

**Problem:** Ingest and transform heterogeneous CSV exports into validated, auditable warehouse models.

**Implementation:** Manifest-based data contracts, SHA-256 file history, transactional COPY, row reconciliation, grain-safe joins, dimensional modeling and blocking data quality gates.

| Documented local verification | Result |
|---|---:|
| Source datasets | 9 |
| RAW records | 1,550,922 |
| SQL warehouse models | 26 |
| dbt analytics models | 25 |
| Warehouse checks | 37 |
| Passing dbt tests | 217 |
| Passing pytest cases | 70 |

All 25 blocking warehouse checks passed. The Airflow schedule and Azure execution remain pending; Power BI is a report specification. This project demonstrates the reliable data foundations needed for applied ML.

[Source code and verification](https://github.com/gurralagayatri2207-ui/Olist-Ecommerce-ELT-Pipeline)

## Brain MRI classification

**Computer vision research and educational classification practice**

**Stack:** TensorFlow, Keras, CNN, ResNet50, Grad-CAM

Explores image-level four-class classification with duplicate-aware data audits, transfer learning and explainability. A local frozen ResNet50 pilot achieved 54.31% accuracy and 0.4505 macro F1 on 720 slices. A separate CNN run achieved 76.92% accuracy on 572 held-out slices using a different collection; the experiments cannot be compared directly.

**Limitations:** Patient identifiers were unavailable. This is not a clinical diagnostic system; Grad-CAM does not establish tumor boundaries.

[Source code, audit report and demo screenshots](https://github.com/gurralagayatri2207-ui/Brain-Tumor-Detection)

<details>
<summary>View project screenshot</summary>

![Research demo showing MRI slice and Grad-CAM explanation](https://github.com/gurralagayatri2207-ui/Brain-Tumor-Detection/raw/refs/heads/main/docs/screenshots/grad-cam.png)

</details>

## Bitcoin forecasting

**Exploratory historical price prediction**

An educational time-series forecasting project with historical market observations and visualizations of actual versus predicted closing prices. The work is a learning exercise, not a trading or investment system.

[Source code and result visualizations](https://github.com/gurralagayatri2207-ui/Bitcoin-Price-Prediction)

## RewardStream

**Transaction-driven loyalty rewards platform**

**Stack:** Java 21, Spring Boot, PostgreSQL, Flyway, Spring Security, Docker Compose, JUnit

**Problem:** Reliably process synthetic purchase events, calculate rewards and provide auditable point balances and redemptions.

**Implementation:** REST APIs, transactional outbox, polling worker, idempotent event consumption, bounded retries, append-only ledger, per-customer concurrency protection and JWT authorization.

```mermaid
flowchart LR
    A[Purchase API] --> B[Transaction database and outbox]
    B --> C[Polling worker]
    C --> D[Reward rules]
    D --> E[Rewards ledger]
```

**Engineering relevance:** Reliability, access controls, data consistency and service design complement the deployment and integration skills needed for applied AI systems. The local demo uses synthetic purchases; it does not process real payments.

[Source code, demo screenshots and verification](https://github.com/gurralagayatri2207-ui/Reward-Stream)

<details>
<summary>View project screenshot</summary>

![RewardStream member dashboard and points ledger](https://github.com/gurralagayatri2207-ui/Reward-Stream/raw/refs/heads/main/docs/screenshots/member-dashboard.png)

</details>

## Core technical toolkit

| Area | Tools and concepts |
|---|---|
| Programming | Python, SQL, Java |
| Machine learning | scikit-learn, LightGBM, feature engineering, classification, evaluation |
| Deep learning | TensorFlow, Keras, CNN, ResNet50, LSTM |
| Applied AI | RAG, Qdrant, hybrid retrieval, reranking, evidence validation |
| Data engineering | Pandas, NumPy, PostgreSQL, dbt, data validation |
| Engineering | FastAPI, REST APIs, Docker, Git, automated testing |

## Education

**SRK Institute of Technology** — B.Tech in Computer Science and Engineering (2021–2025), CGPA 8.0/10.

## Contact

For suitable AI/ML, generative AI, data science and applied AI opportunities, connect via [LinkedIn](https://www.linkedin.com/in/gayatri-sowmya-gurrala-3953873a0).
