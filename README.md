# Evgenija Siljanovska — Building Backend Systems That Learn

**Email:** siljanovskae19@gmail.com | **GitLab:** [gitlab.com/evgenija09](https://gitlab.com/evgenija09) | **LinkedIn:** [Evgenija Siljanovska](https://www.linkedin.com/in/evgenija-siljanovska-8027a824a/)

> Prefer a concise overview? See the [Quick Portfolio Summary](README_SHORT.md)

---

## ABOUT ME

I’m a **Java backend engineer** with a strong interest in **data-heavy systems and analytics**.

In my day-to-day work I focus on building and maintaining clean, testable backend services in Java. On the side, I explore data and machine learning through personal and academic projects — using Python, SQL, and dashboards to turn datasets into insights and prototypes.

All projects in this portfolio are **personal/academic** rather than production client work, but they are built to mirror **real-world engineering standards**: explicit architectures, migrations, tests, CI/CD and containerized environments.

**My sweet spot:** Backend systems for products that rely on data — where robust APIs, clean schemas, and clear metrics matter.

---

## TECHNICAL FOUNDATION

### ► BACKEND ENGINEERING (Proficient)
Java 17 · Spring Boot · Quarkus · REST APIs · Microservices · JWT Security · Liquibase · PostgreSQL · MySQL · MongoDB

### ► MACHINE LEARNING & DATA SCIENCE (Project & Academic Experience)
Python · Pandas · Scikit-learn · XGBoost · TensorFlow/Keras · Prophet · SHAP · Feature Engineering · Predictive Modeling · Time Series Forecasting · NLP

### ► INFRASTRUCTURE & DEVOPS (Production Experience)
Docker · Docker Compose · Redis · Kafka · RabbitMQ/ActiveMQ · Elasticsearch · Azure (App Service, SQL, Storage) · CI/CD (GitLab, Jenkins) · JUnit · Mockito · JaCoCo

### ► DATA VISUALIZATION & ANALYTICS (Project & Academic Experience)
Tableau · Power BI · Plotly · FastAPI · Statistical Analysis · A/B Testing

### ► EXPLORING
MLflow · Kubernetes · AWS (EC2, S3) · Real-time ML inference · LLM fine-tuning · Angular

---

## FEATURED WORK

<details>
<summary><b>Global Health & Socio-Economic Data Insights Platform</b></summary>

**FastAPI | Angular | PostgreSQL | XGBoost | RandomForest | SHAP | KMeans | PCA | Docker**

Full-stack platform integrating data engineering, machine learning, and visualization to analyze global health and socio-economic indicators.

**Highlights**
- RESTful FastAPI backend serving life expectancy predictions (XGBoost + RandomForest) with SHAP explainability  
- Angular frontend for dashboards, country comparison, disease insights, and AI-driven analysis  
- KMeans + PCA clustering to identify country similarity profiles  
- Asynchronous SQLAlchemy ORM with modular architecture and CI/CD pipeline  
- Integrated ETL and ML notebooks for automated retraining and data updates  
- Dockerized deployment for reproducibility across environments  

**Impact:** Unified health and economic data into an interpretable, reproducible analytics system powering MSc research outcomes.  

[Backend](https://gitlab.com/evgenija09/healthcare-demand-backend) | [Frontend](https://gitlab.com/evgenija09/healthcare-demand-frontend) | [ML Pipeline](https://gitlab.com/evgenija09/healthcare-demand-ml)
</details>

---

<details>
<summary><b>Enterprise E-commerce Microservices Platform</b></summary>

**Java 17 | Spring Boot | PostgreSQL | Docker Compose | JWT | Swagger**

Distributed production-ready system with 3 independent services (**User, Product, Order**) implementing database-per-service pattern, RESTful APIs, and zero-downtime deployments.

**Engineering Highlights**
- JWT-secured inter-service communication with role-based access control  
- 100% test coverage (JUnit + Mockito) with integration tests  
- Swagger UI and OpenAPI documentation per service  
- One-command startup via Docker Compose orchestration  
- Liquibase schema versioning and migrations  
- CI/CD pipeline with coverage reports and static analysis  
- Event-driven architecture pattern enabling horizontal scalability  

[Repository](https://gitlab.com/evgenija09/ecommerce-microservices)
</details>

---

<details>
<summary><b>Distributed Rate Limiter API</b></summary>

**Spring Boot | PostgreSQL | Docker | Token-Bucket Algorithm**

High-performance API rate-limiting service protecting microservices from abuse while maintaining sub-10 ms response overhead.

**Engineering Highlights**
- Token-bucket algorithm handling 10 000 + requests/s  
- Configurable per-user quotas with Redis-backed counters  
- PostgreSQL audit logging for compliance & analytics  
- HTTP 429 handling with Retry-After headers  
- Concurrent load testing (50 + threads) validating race-condition safety  
- Database migrations with Liquibase and observability metrics  

[Repository](https://gitlab.com/evgenija09/distributed-rate-limiter)
</details>

---

<details>
<summary><b>Customer Churn Prediction Engine (Telecom)</b></summary>

**Python | XGBoost | Scikit-learn | SHAP | Pandas**

Predictive ML system identifying at-risk customers 90 days before churn with **79 % accuracy (AUC 0.82)**.

**Highlights**
- Feature engineering on 20 + telecom metrics (tenure, charges, usage patterns)  
- SHAP explainability surfacing key churn drivers  
- Class imbalance handling via SMOTE and weighted loss  
- Cross-validated model comparison (RandomForest, XGBoost, LogReg)  
- Delivered retention playbook and proactive intervention scenarios  

**Business Impact:** Predicted churn cohorts achieved 3.2 × higher retention after targeted offers.

[Repository](https://gitlab.com/evgenija09/customer-churn)
</details>

---

<details>
<summary><b>Financial Time-Series Forecasting (AAPL Stock)</b></summary>

**Python | Prophet | LSTM | Statsmodels | TensorFlow**

Comparative forecasting framework predicting Apple stock prices — LSTM achieved **MAE $ 2.15**, **RMSE $ 3.40**.

**Highlights**
- Benchmarked ARIMA, Prophet, and LSTM architectures  
- Engineered technical indicators (RSI, MACD, momentum signals)  
- Walk-forward validation for realistic backtesting  
- Quantified prediction uncertainty and volatility periods  
- Extensible pipeline for multi-asset forecasting  

[Repository](https://gitlab.com/evgenija09/stock-price-forecasting-aapl)
</details>

---

<details>
<summary><b>Sentiment Analysis on Airline Customer Feedback</b></summary>

**BERT | NLP | spaCy | NLTK | Plotly**

NLP pipeline classifying 15 000 + tweets with **80 % accuracy**, extracting actionable complaint themes via topic modeling.

**Highlights**
- Fine-tuned BERT transformer for aviation domain  
- Preprocessing pipeline: tokenization, lemmatization, stopword removal  
- LDA topic modeling revealing key pain points (delays, cancellations, service)  
- Named-entity recognition for route and airline insights  
- Interactive Plotly dashboard for PR and operations teams  

[Repository](https://gitlab.com/evgenija09/sentiment-analysis-tweets)
</details>

---

<details>
<summary><b>Breast Cancer Survival Analytics Dashboard</b></summary>

**Python | Tableau | Statistical Analysis**

Interactive Tableau dashboard analyzing 4 000 + patient records, revealing survival patterns correlated with tumor characteristics (**p < 0.001**).

**Highlights**
- Statistical significance testing (Chi-square, Logistic Regression)  
- Risk stratification by tumor size and lymph node ratio  
- Kaplan-Meier survival analysis with confidence intervals  
- Clean ETL pipeline in Python feeding Tableau  
- Clinical insight: lymph-node ratio stronger predictor than absolute count  

[Repository](https://gitlab.com/evgenija09/breast-cancer-survival-dashboard) | [Live Dashboard](https://public.tableau.com/views/BreastCancerInsightsDashboard/Dashboard1)
</details>

---

<details>
<summary><b>Adventure Works – Sales Analysis</b></summary>

**Python | Pandas | Scikit-learn | Random Forest | Matplotlib | Seaborn**

Comprehensive analysis of Adventure Works sales data to uncover revenue trends, customer behavior, and product performance.

**Highlights**
- Exploratory Data Analysis (EDA) identifying seasonal and category-level patterns  
- Baseline Random Forest model predicting `SalesAmount` from order date features (month, day of week)  
- Achieved baseline **RMSE = 930.49**, **R² = 0.001** using minimal features  
- Created summary CSV (`portfolio_summary.csv`) of first 100 sales orders for quick business insights  
- Recommended enrichment with promotions, product mix, and CLV for stronger modeling  
- Suggested time-series forecasting for inventory optimization and interactive dashboards for executives  

**Dataset**
- `DimCustomer` — demographics and customer profile  
- `DimDate` — calendar details  
- `DimProduct` — product info  
- `DimProductCategory` / `DimProductSubcategory` — product hierarchy  
- `FactInternetSales` — sales transactions  

**Files**
- `Sales-Analysis.ipynb` — main analysis notebook with code and visuals  
- `portfolio_summary.csv` — sample summary for stakeholders  

[Repository](https://gitlab.com/evgenija09/sales-analysis)
</details>

---

## WHAT I BRING TO TEAMS

| Dimension | Capability |
|-----------|------------|
| **Backend Architecture** | Design and implement microservices with clean separation, async processing, and horizontal scaling |
| **ML in Production** | Deploy models as APIs with monitoring, versioning, and explainability built-in |
| **Data Engineering** | Build ETL pipelines processing millions of records with data quality validation |
| **Testing & Quality** | Write comprehensive test suites (unit, integration, load) with CI/CD automation |
| **Cross-Functional Impact** | Translate business problems into technical solutions; communicate ML insights to non-technical stakeholders |

---

## ENGINEERING PHILOSOPHY

**Code is for humans.** I write systems that the next engineer (or future me) can understand in 6 months. That means comprehensive documentation, architecture diagrams, and test coverage that serves as living documentation.

**ML without engineering is research; engineering without ML is leaving value on the table.** The best systems learn from their data — whether that's anomaly detection in logs, demand forecasting for capacity planning, or recommendation engines for user engagement.

**What I'd do differently:** Early projects lacked monitoring and observability. Now I instrument everything — latency percentiles, error rates, model drift metrics. You can't improve what you don't measure.

---

## CURRENTLY BUILDING

**→ MLOps Pipeline:** Containerized model inference with MLflow tracking and A/B testing framework  
**→ Real-Time Analytics:** Kafka streaming pipeline for click-stream analysis with 5-second latency SLAs  
**→ LLM Experimentation:** Fine-tuning open-source models for domain-specific text classification

---

## LET'S CONNECT

All projects include documentation, architecture diagrams, test coverage reports, and runnable Docker environments. I'm happy to walk through technical decisions, trade-offs, and lessons learned.

**OPEN TO:** Backend Engineering · ML Engineering · Data Engineering · Platform Engineering roles where impact matters more than titles.

**CONTACT:** siljanovskae19@gmail.com

---

_“Portfolio crafted with a focus on reproducibility, observability, and measurable impact.”_
