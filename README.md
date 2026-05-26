# Hi, I'm Mohammad Mowla Mohiddin 👋

CS Undergraduate at VITAP University · Data Analysis · Machine Learning · Full-Stack

---

## What I Build

I work at the intersection of data analysis and machine learning — turning messy real-world datasets into models and insights that mean something. My projects range from mining 9 years of government expenditure data to running 20,000-iteration evolutionary optimizers on industrial manufacturing problems.

---

## Featured Projects

### 🏛️ [AP District-Wise MGNREGA Expenditure Analysis](https://github.com/mohiddin0786/AP-MGNREGA-DATA-ANALYSIS)
> *Python · XGBoost · Random Forest · Scikit-learn · Pandas · Matplotlib · Seaborn*

Mined 9 years of district-level government data (156 records, 26 AP districts) to analyze India's largest rural employment scheme.

- Detected and removed **target leakage** that inflated R² from 0.98 to an honest **0.90**
- Handled AP's 2022 administrative reorganization (13 → 26 districts) as a structural break
- Built two predictive models: Random Forest for persondays (CV R² = 0.90) and XGBoost for expenditure (R² = 0.90, MAPE ≈ 18%)
- Key finding: **AP districts deliver only 52.3 days against the 100-day MGNREGA guarantee** — pending liabilities identified as the strongest negative driver

---

### ⚡ [AI Batch Optimizer](https://github.com/mohiddin0786/Batch-AI-Optimiser-ML-model)
> *Python · XGBoost · NSGA-II (DEAP) · SHAP · Flask · FastAPI*

Built in 24 hours at a hackathon (Theme: Energy Conservation) with a 5-member team for pharmaceutical tablet manufacturing optimization.

- Engineered 22 per-batch features from time-series sensor data; caught a pre-training domain flaw and redesigned the quality target formula before any model training
- Trained 3 independent XGBoost surrogate models (Quality R² = 0.91) via 5-fold CV + GridSearchCV on a 60-row industrial dataset
- Assembled NSGA-II with DEAP to evaluate **20,000 candidate configurations** (60,000 model calls)
- Result: **15.5% reduction in energy and carbon footprint** with simultaneously improved quality

---

### 🗄️ [SQL Query Executor](https://github.com/mohiddin0786/SQL-query-executor)
> *Java · Jakarta EE Servlets · MS SQL Server · Apache Tomcat · HTML/CSS/JS*

Full-stack web application for live SQL execution with role-based access control, query validation, and schema exploration — built across four clean backend layers.

---

## Skills

```
Languages      Python · Java · C++ · SQL
Data Analysis  EDA · Feature Engineering · Data Cleaning · Visualization · Time Series
ML / AI        XGBoost · Random Forest · NSGA-II · SHAP · Scikit-learn · Predictive Modeling
Libraries      Pandas · NumPy · Matplotlib · Seaborn · DEAP
Web            Flask · FastAPI · React · Jakarta EE · Apache Tomcat
```

---

## Currently Working On

### [India Smart Grid ML System](https://github.com/mohiddin0786) *(Phase 1 — Research & Problem Definition)*
> *Python · LSTM / XGBoost · cvxpy / RL · Streamlit · FastAPI · pandas · numpy*

An end-to-end ML intelligence layer for the Andhra Pradesh + Telangana regional power grid — forecasting renewable supply, optimizing real-time dispatch decisions, and detecting grid anomalies.

**The problem:** India generates 70%+ of electricity from coal despite having world-class solar and wind resources. The missing piece isn't hardware — it's the intelligence layer that coordinates renewable sources, storage systems, and demand in real time.

**What I'm building:**
- 📈 **Forecasting** — Solar, wind, and demand prediction (5-min interval time series)
- ⚡ **Dispatch Optimiser** — Constrained optimisation to minimize coal usage given renewable forecasts
- 🔴 **Anomaly Detection** — Real-time grid fault and irregularity detection
- 📊 **Live Dashboard** — Streamlit UI showing forecast vs actual, coal displaced, CO₂ saved

**6-phase roadmap:**

| Phase | Status | Deliverable |
|---|---|---|
| 1 — Research & Problem Definition | 🔄 In Progress | 1-page problem statement with inputs, outputs, constraints |
| 2 — Data Design & Dummy Scenario Generation | ⏳ Upcoming | Python generator: 1 year of 5-min interval grid data |
| 3 — High-Level Design | ⏳ Upcoming | Architecture diagram + model selection rationale |
| 4 — Low-Level Design | ⏳ Upcoming | Full technical spec — every module defined |
| 5 — Build & Implement | ⏳ Upcoming | Working end-to-end system |
| 6 — Evaluate & Iterate | ⏳ Upcoming | Backtesting report + findings writeup |

> Geographic scope: AP east coast (coastal wind) + Deccan solar + Na-ion / Zn-air storage + EV fleet charging

---

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-md--m--mohiddin-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/md-m-mohiddin)
[![Email](https://img.shields.io/badge/Email-mowlamohiddinmohammad%40gmail.com-D14836?style=flat&logo=gmail)](mailto:mowlamohiddinmohammad@gmail.com)

📍 Andhra Pradesh, India · Open to Data Analysis and ML internship opportunities