# Algerian Forest Fire — FWI Prediction

[![Python](https://img.shields.io/badge/Python-3.12-3776AB.svg?logo=python&logoColor=white)](requirements.txt)
[![Flask](https://img.shields.io/badge/Flask-Web%20App-000000.svg?logo=flask&logoColor=white)](application.py)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-Ridge-F79336.svg?logo=scikit-learn&logoColor=white)](models/ridge.pkl)
[![AWS Elastic Beanstalk](https://img.shields.io/badge/AWS-Elastic%20Beanstalk-FF9900.svg?logo=amazonaws&logoColor=white)](.ebextensions/python.config)

A Flask app that predicts the **Fire Weather Index (FWI)** from 9 weather and fire-condition inputs using a `StandardScaler` + `Ridge` regression model.

## Tech Stack

| Layer | Tools |
| --- | --- |
| Language | Python 3.12 |
| Web | Flask, HTML templates (Jinja2) |
| Data & analysis | pandas, NumPy, seaborn, Jupyter notebooks |
| Modeling | scikit-learn (`Ridge`, `LinearRegression`, `Lasso`, `ElasticNet`, `RidgeCV`, `LassoCV`, `ElasticNetCV`, `StandardScaler`) |
| Model storage | `pickle` (`models/ridge.pkl`, `models/scaler.pkl`) |
| Deployment | AWS Elastic Beanstalk (`.ebextensions/python.config`) |

## Model & Results

Notebooks clean the raw dataset to **243 rows × 15 columns**, encode `Classes` (`0` = not fire, `1` = fire), drop `day`/`month`/`year`, split **182 train / 61 test**, remove `DC` and `BUI` via a `0.85` correlation filter, and scale features with `StandardScaler` → **9 model inputs**: `Temperature`, `RH`, `Ws`, `Rain`, `FFMC`, `DMC`, `ISI`, `Classes`, `Region`.

All 7 linear models evaluated on the 61-row test set:

| Model | MAE | MSE | R² |
| --- | ---: | ---: | ---: |
| `LinearRegression` | 0.7036 | 0.8764 | **0.9839** |
| `Ridge` (deployed) | 0.7094 | 0.8868 | 0.9837 |
| `RidgeCV(cv=5)` | 0.7094 | 0.8868 | 0.9837 |
| `LassoCV(cv=5)` | 0.7222 | 0.8972 | 0.9835 |
| `ElasticNetCV(cv=5)` | 0.7354 | 0.9249 | 0.9830 |
| `Lasso` | 1.2163 | 2.6029 | 0.9521 |
| `ElasticNet` | 1.7493 | 5.5692 | 0.8975 |

`RidgeCV` selected `alpha=1.0`, so the persisted and served model is `Ridge(alpha=1.0)` with `StandardScaler` (`models/`).

## Setup

```bash
git clone https://github.com/sudeepkumarshahi/algerian_forestfire_prediction.git
cd algerian_forestfire_prediction

python3.12 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

python application.py
```

Open **<http://localhost:5000/predict>** (run from the repo root so `models/*.pkl` load correctly).

## Usage

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/` | Welcome page |
| `GET` / `POST` | `/predict` | FWI prediction form and result |

Form fields: `Temperature`, `RH`, `Ws`, `Rain`, `FFMC`, `DMC`, `ISI`, `Classes` (`0` = not fire, `1` = fire), `Region` (`0` = Bejaia, `1` = Sidi-Bel Abbes).

```bash
curl -X POST http://localhost:5000/predict \
  -d "Temperature=29&RH=57&Ws=18&Rain=0&FFMC=65.7&DMC=3.4&ISI=1.3&Classes=0&Region=0"
```

## Deployment

`.ebextensions/python.config` sets `WSGIPath: application:application` for AWS Elastic Beanstalk:

```bash
eb init -p python algerian-forestfire-prediction --region <AWS_REGION>
eb create algerian-forestfire-env
eb deploy
```

## Project Structure

```text
├── application.py                 # Flask app
├── requirements.txt
├── .ebextensions/python.config    # Elastic Beanstalk WSGI config
├── models/                        # ridge.pkl, scaler.pkl
├── notebooks/                     # Dataset, EDA, model training
└── templates/                     # index.html, home.html
```
