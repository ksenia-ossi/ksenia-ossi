# Ksenia

**Data / ML student at [42 Paris](https://42.fr), ex-QA engineer, looking for a 6-month Data / ML / AI internship (stage de fin d'études) in Paris.**

My projects below cover the full data workflow: loading raw data into PostgreSQL and exploring it, building and evaluating ML models, analysing experiments, and building LLM tools that I test against question sets with known answers. Before 42 I worked as a QA engineer and did a Master's in World Economy & International Business.

- 🔎 Looking for: **Data Scientist / Data Analyst / ML / AI Engineer internship**, 6 months, Paris (convention de stage from 42)
- 📅 Available from: **January 2027**, flexible start
- 🗣️ English (professional) · French (B1)
- 📫 [LinkedIn](https://www.linkedin.com/in/ksenia-ossi)

## Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-2E8B57?style=flat)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=flat&logo=anthropic&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat)
![Power BI](https://img.shields.io/badge/Power_BI_(DAX)-F2C811?style=flat&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)

## Data projects

| Project | What it is | Stack | Result |
|---|---|---|---|
| **[cookie-cats-ab-test](https://github.com/ksenia-ossi/cookie-cats-ab-test)** | A/B test from the mobile puzzle game Cookie Cats (90k players): does moving the first gate from level 30 to level 40 change retention? Sample ratio check, z-tests, bootstrap intervals, power analysis, breakdown by engagement. | Python, pandas, SciPy, Matplotlib | Day-7 retention **−0.82 pp** with the later gate (p = 0.002); found a **sample ratio mismatch** (50.4/49.6 split, p = 0.009) to check before trusting the size of the effect |
| **[product-affinity](https://github.com/ksenia-ossi/product-affinity)** | Predicts which grocery categories a customer will order next, on the public Instacart dataset (34M order rows): raw CSV → PostgreSQL → SQL features → candidate categories from history and popularity → models ranked per customer. Evaluated on held-out users against simple baselines. Runs logged to MLflow, model served with FastAPI, checks in GitHub Actions. | Python, PostgreSQL (Docker), SQL, pandas, LightGBM, implicit (ALS), MLflow, FastAPI, pytest | LightGBM **NDCG@10 0.626** vs user-history baseline 0.609 and popularity 0.429 |
| **[ad-click-prediction](https://github.com/ksenia-ossi/ad-click-prediction)** | End-to-end CTR pipeline on the public Criteo dataset: raw TSV → PostgreSQL → SQL/pandas EDA → feature engineering (hashing trick, missing-value indicators, log1p) → models → calibrated metrics. Time-based split, baseline first. | Python, PostgreSQL (Docker), pandas, scikit-learn, LightGBM, pytest | Logistic regression **AUC 0.766 / log-loss 0.466** vs LightGBM 0.756, both beating the constant baseline (0.546) |
| **[tr-emea-supply-chain-dashboard](https://github.com/ksenia-ossi/tr-emea-supply-chain-dashboard)** | Supply-chain KPI dashboard for EMEA travel retail (synthetic data, 1 800 orders): star schema, OTIF / fill rate / lead time / cost per order, regional and seasonal breakdown. Power BI-ready data model with documented DAX measures. | Python, Excel, star schema, DAX | Found OTIF 2.7 pp below target, worst region (Africa, 73%) and the peak-season drop (66% in Dec) |

## LLM projects

| Project | What it is | Stack |
|---|---|---|
| **[data-science-agent](https://github.com/ksenia-ossi/data-science-agent)** | An LLM agent that takes a dataset and a task in plain words and works through the analysis on its own in a Python kernel: split, EDA, baseline, models, one final test, report. Every step is saved as a notebook, every model in an experiment log, every LLM call with its latency and tokens. | Python, Claude API (tool use), Jupyter kernel, scikit-learn, Docker |
| **[ask-folio](https://github.com/ksenia-ossi/ask-folio)** | Ask questions about your own PDFs and get answers with the file and page they come from, or "not found" instead of a guess. Hybrid retrieval (embeddings + BM25), built-in evaluation on a question set with known answers. | Python, Claude API, LangChain, multilingual-e5 embeddings, BM25, Tesseract OCR |

## Other projects

| Project | What it is | Stack |
|---|---|---|
| **[stage-finder](https://github.com/ksenia-ossi/stage-finder)** | Small Python web app that scrapes 3 job boards (LinkedIn, Welcome to the Jungle, HelloWork), de-duplicates offers, filters to Île-de-France internships and ranks them against a configurable skills profile. Tracks seen/saved/applied offers in SQLite, exports CSV. | Python, Flask, requests, SQLite |
| **[transcendence](https://github.com/ksenia-ossi/transcendence)** | Real-time multiplayer Pong (42 team project of 3). I built the frontend SPA and the WebSocket game flow. | React 19, TypeScript, Tailwind, Zustand, WebSockets, Docker |
| **[sound-access](https://github.com/ksenia-ossi/sound-access)** | SwiftUI music-player prototype exploring inclusive iOS UI: VoiceOver, Dynamic Type, Reduce Motion. | Swift, SwiftUI, XCTest |
| **[clothes-try-on-extension](https://github.com/ksenia-ossi/clothes-try-on-extension)** | Chrome extension (Manifest V3): save clothing images from any shop and run a virtual try-on through the Replicate API. | JavaScript, Chrome Extensions API, Replicate |

## Background

- **42 Paris**: Common Core completed (RNCP level 7). ML projects: multiclass logistic regression (team), multilayer perceptron from scratch, linear regression, SQL/PostgreSQL.
- **Master's in World Economy & International Business**, Ural State University of Economics (statistics & econometrics coursework).
- **Hackathons:** 2nd place, European AI Championship Paris 2026 (CISPA), LLM evaluation · winner of the LVMH Hackathon · participant twice, Voodoo Hackathon · participant, Agora / Assemblée Nationale hackathon.
- **Courses:** Hugging Face Agents Course (2025) · Google Cloud Data Analytics.
- **Previously:** QA Engineer (test automation in Python, regression testing, checking A/B experiment variants before release).
