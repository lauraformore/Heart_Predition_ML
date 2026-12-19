# Predicción de enfermedad cardíaca · Proyecto integrador de ML con MLOps

**Español** · [English](README.en.md)

Proyecto de aprendizaje automático de punta a punta: desde el análisis del dataset de enfermedad cardíaca hasta una API desplegable en contenedores, con pruebas y monitoreo de *data drift*.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white"/>
</p>

## Qué incluye

| Ruta | Contenido |
|---|---|
| `notebooks/1_model_leakage_demo.ipynb` | Demostración de *data leakage*: qué pasa si se escala antes de dividir entrenamiento y prueba |
| `notebooks/2_model_pipeline_cv.ipynb` | Pipeline correcto con `ColumnTransformer` y `GridSearchCV`; comparación de SVC, regresión logística, Random Forest, KNN y Gradient Boosting; matriz de confusión, AUC y curva ROC |
| `notebooks/Heart_Disease_MLOps_completo.ipynb` | Versión completa del flujo, incluido el monitoreo de deriva de datos |
| `app/api.py` | API en **FastAPI** con `/health` y `/predict` (devuelve la probabilidad de enfermedad cardíaca) |
| `frontend/index.html` | Interfaz web para consultar la API |
| `docker/`, `docker-compose.yml` | Contenedor de la API |
| `k8s/` | Manifiestos de despliegue y servicio para Kubernetes |
| `tests/test_api.py` | Pruebas de la API con pytest |
| `drift_report.html` | Reporte de *data drift* |

## Comenzando

### Requisitos

Python 3.11 o superior; Docker es opcional.

### Instalación

```bash
git clone https://github.com/lauraformore/Heart_Predition_ML.git
cd Heart_Predition_ML
pip install -r requirements.txt
```

## Uso

```bash
uvicorn app.api:app --reload        # API en http://127.0.0.1:8000/docs
pytest                              # pruebas
docker compose up --build           # con Docker
```

Ejemplo de petición a `/predict`:

```json
{
  "Age": 54, "Sex": "M", "ChestPainType": "ASY", "RestingBP": 140,
  "Cholesterol": 239, "FastingBS": 0, "RestingECG": "Normal",
  "MaxHR": 160, "ExerciseAngina": "N", "Oldpeak": 1.2, "ST_Slope": "Flat"
}
```

## Autora

[Laura Rivera Figueredo](https://github.com/lauraformore)

## Licencia

Distribuido bajo la licencia MIT. Ver [`LICENSE`](LICENSE).

> Proyecto académico. El modelo no es una herramienta de diagnóstico médico.
