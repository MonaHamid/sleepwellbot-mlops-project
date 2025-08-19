# 💤 SleepWellBot: MLOps Pipeline for Sleep Disorder Prediction

## 📖 Problem Description
Sleep disorders like **Insomnia** and **Sleep Apnea** are linked to lifestyle factors such as stress, BMI, and daily activity.  
This project builds an **end-to-end MLOps pipeline** for predicting sleep disorders from lifestyle and health metrics.  

The pipeline supports:  
- 🔬 **Experiment tracking & model registry** (MLflow)  
- ⚙️ **Workflow orchestration** (Prefect)  
- 🚀 **Model deployment** (FastAPI + Docker + AWS EC2 via Terraform)  
- 📊 **Monitoring & drift detection** (Evidently + Grafana + Prometheus)  
- 🤖 **User interaction** (Streamlit app + Telegram bot)  

---

## 🏗 Project Structure
```bash
sleepwellbot-mlops/
├── 📊 data/
│   ├── raw/                     # Original Sleep dataset
│   ├── processed/               # Cleaned and feature-engineered data
│   └── predictions/             # Model prediction outputs
├── 🤖 models/
│   ├── trained/                 # Serialized trained models
│   ├── artifacts/               # MLflow artifacts
│   └── registry/                # Model registry exports
├── 📓 notebooks/
│   ├── 01_eda.ipynb             # Exploratory Data Analysis
│   ├── 02_feature_engineering.ipynb
│   └── 03_model_evaluation.ipynb
├── 🐍 src/
│   ├── data/
│   │   ├── load_sleep_data.py          # Data ingestion
│   │   ├── preprocess.py               # Data preprocessing
│   │   └── feature_engineering.py      # Feature creation
│   ├── models/
│   │   ├── train_sleep_model.py        # Model training
│   │   ├── evaluate.py                 # Model evaluation
│   │   └── hyperparameter_tuning.py    # GridSearchCV / Optuna HPO
│   ├── api/
│   │   ├── sleep_api.py                # FastAPI service
│   │   ├── schemas.py                  # Pydantic models
│   │   └── utils.py                    # API utilities
│   ├── monitoring/
│   │   ├── sleep_monitor.py            # Evidently monitoring
│   │   ├── drift_detection.py          # Data/model drift
│   │   └── alerts.py                   # Slack/Telegram alerts
│   └── workflows/
│       ├── training_pipeline.py        # Prefect training flow
│       ├── prediction_pipeline.py      # Prefect prediction flow
│       └── monitoring_pipeline.py      # Prefect monitoring flow
├── 🧪 tests/
│   ├── unit/                   # Unit tests
│   ├── integration/            # Integration tests
│   └── conftest.py             # pytest configuration
├── 🚀 deployment/
│   ├── docker/
│   │   ├── Dockerfile.api       # API container
│   │   ├── Dockerfile.training  # Training container
│   │   └── docker-compose.yml
│   ├── terraform/
│   │   ├── main.tf              # AWS infrastructure
│   │   ├── variables.tf         # Terraform variables
│   │   └── outputs.tf           # Infrastructure outputs
│   └── kubernetes/
│       ├── api-deployment.yaml
│       └── monitoring-deployment.yaml
├── 🔄 .github/workflows/
│   ├── ci-cd.yml                # Main CI/CD pipeline
│   ├── model-training.yml       # Automated model training
│   └── infrastructure.yml       # Infrastructure deployment
├── ⚙️ config/
│   ├── model_config.yaml        # Model hyperparameters
│   ├── data_config.yaml         # Data processing config
│   └── monitoring_config.yaml   # Monitoring thresholds
├── 📋 Makefile                  # Development commands
├── 📄 requirements.txt          # Python dependencies
├── 🔧 .pre-commit-config.yaml   # Pre-commit hooks
├── 🐳 docker-compose.yml        # Local development services
└── 📖 README.md                 # This file
```

---

## ⚙️ Setup Instructions

### 1️⃣ Clone Repo & Setup Environment
```bash
git clone https://github.com/your-username/sleepwellbot-mlops.git
cd sleepwellbot-mlops
python -m venv venv
source venv/bin/activate   # or .\venv\Scripts\activate on Windows
pip install -r requirements.txt
```

### 2️⃣ Install Dev Tools
```bash
pre-commit install
make lint
make test
```

---

## 🧪 Experiment Tracking & Model Registry
Run MLflow locally:
```bash
mlflow ui --port 6003
```
Track experiments and register best models.

---

## 🔄 Workflow Orchestration (Prefect)
```bash
prefect deployment build src/workflows/training_pipeline.py:train_flow -n "sleep-train"
prefect deployment apply train_flow-deployment.yaml
prefect agent start --work-queue "default"
```

---

## 🚀 Model Deployment
### Local with Docker
```bash
docker-compose up --build
```

### AWS EC2 with Terraform
```bash
cd deployment/terraform
terraform init
terraform apply
```

---

## 📊 Monitoring & Drift Detection
- **Evidently**: Generates drift & performance reports  
- **Grafana + Prometheus**: Dashboards for latency, error rate, drift alerts  
- **Slack/Telegram Alerts**: Triggered when drift > threshold  

---

## 🤖 Streamlit & Telegram Bot
Run Streamlit UI:
```bash
streamlit run src/app/streamlit_app.py
```

Start Telegram Bot (replace TOKEN):
```bash
python src/app/telegram_bot.py --token YOUR_BOT_TOKEN
```

---

## ✅ Best Practices & Reproducibility
- `requirements.txt` with pinned versions  
- `Makefile` for automation  
- `.pre-commit-config.yaml` for linting/formatting  
- Unit & integration tests in `tests/`  
- GitHub Actions CI/CD pipeline  

---

## 📖 Architecture Diagram
```text
          ┌─────────────┐       ┌─────────────┐
          │   Prefect   │──────▶│   Training  │
          └─────────────┘       └─────────────┘
                 │
                 ▼
          ┌─────────────┐
          │  MLflow     │◀─── Experiment tracking
          └─────────────┘
                 │
                 ▼
          ┌─────────────┐       ┌─────────────┐
          │ FastAPI API │──────▶│  Docker/EC2 │
          └─────────────┘       └─────────────┘
                 │
                 ▼
          ┌─────────────┐       ┌─────────────┐
          │ Evidently   │──────▶│ Grafana/Slack│
          └─────────────┘       └─────────────┘
```

---

## 🏆 Evaluation Criteria Checklist
- ✅ Problem description  
- ✅ Cloud (Terraform + AWS EC2)  
- ✅ Experiment tracking & registry (MLflow)  
- ✅ Workflow orchestration (Prefect)  
- ✅ Model deployment (FastAPI + Docker + EC2)  
- ✅ Model monitoring (Evidently + Grafana + alerts)  
- ✅ Reproducibility (requirements.txt, Makefile)  
- ✅ Best practices (tests, linter, pre-commit, CI/CD)  

---
