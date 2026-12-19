# Heart Disease Prediction · End-to-end ML Project with MLOps

[Español](README.md) · **English**

An end-to-end machine learning project: from analyzing the heart disease dataset to a containerized API, with tests and data drift monitoring.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white"/>
</p>

## What's inside

| Path | Contents |
|---|---|
| `notebooks/1_model_leakage_demo.ipynb` | Data leakage demo: what happens when you scale before splitting train and test |
| `notebooks/2_model_pipeline_cv.ipynb` | The correct pipeline with `ColumnTransformer` and `GridSearchCV`; comparison of SVC, logistic regression, Random Forest, KNN and Gradient Boosting; confusion matrix, AUC and ROC curve |
| `notebooks/Heart_Disease_MLOps_completo.ipynb` | Full workflow, including data drift monitoring |
| `app/api.py` | **FastAPI** service with `/health` and `/predict` (returns the probability of heart disease) |
| `frontend/index.html` | Web interface for the API |
| `docker/`, `docker-compose.yml` | API container |
| `k8s/` | Kubernetes deployment and service manifests |
| `tests/test_api.py` | API tests with pytest |
| `drift_report.html` | Data drift report |

## Getting started

### Prerequisites

Python 3.11 or later; Docker is optional.

### Installation

```bash
git clone https://github.com/lauraformore/Heart_Predition_ML.git
cd Heart_Predition_ML
pip install -r requirements.txt
```

## Usage

```bash
uvicorn app.api:app --reload        # API at http://127.0.0.1:8000/docs
pytest                              # tests
docker compose up --build           # with Docker
```

Sample request to `/predict`:

```json
{
  "Age": 54, "Sex": "M", "ChestPainType": "ASY", "RestingBP": 140,
  "Cholesterol": 239, "FastingBS": 0, "RestingECG": "Normal",
  "MaxHR": 160, "ExerciseAngina": "N", "Oldpeak": 1.2, "ST_Slope": "Flat"
}
```

## Author

[Laura Rivera Figueredo](https://github.com/lauraformore)

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE).

> Academic project. The model is not a medical diagnostic tool.
