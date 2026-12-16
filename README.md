# Truck air pressure fault detection

![Model](https://img.shields.io/badge/XGBoost-1.6.2-185C9E) ![API](https://img.shields.io/badge/FastAPI-0.78-097266) ![Source](https://img.shields.io/badge/Source-MongoDB-176442) ![Storage](https://img.shields.io/badge/Artifacts-S3-91410D)

[Example](#try-the-example) · [Architecture](#from-sensor-readings-to-predictions) · [Setup](#run-the-api-locally) · [Trade-offs](#trade-offs)

## Project overview

**Did a truck fail because of its air pressure system (APS)?** The classifier separates APS-related failures (`pos`) from failures with other causes (`neg`). The training pipeline learns from labeled sensor readings. The FastAPI service scores new CSV rows using a saved model.

[Training pipeline](sensor/pipeline/training_pipeline.py) · [Sensor schema](config/schema.yaml) · [API](main.py)

## Results and demonstration

### Try the example

Score a CSV that follows the linked sensor schema. Expect one prediction per input row in the HTML result table.

### Reading the results

A false positive flags an unrelated fault for APS inspection. A false negative misses an APS fault. Review per-class recall and false positives alongside F1 when comparing runs. Recompute older scores on the untouched test split before comparing them with this version.

## System architecture

#### From sensor readings to predictions

```mermaid
flowchart TD
    A[MongoDB readings] --> B[Split and validate]
    B --> C[Fit preprocessing on training data]
    C --> D[Resample training rows only]
    D --> E[Train XGBoost]
    B --> F[Held-out rows]
    E --> G{Model accepted?}
    F --> G
    G -->|Yes| H[Save preprocessor and model]
    G -->|No| I[Keep existing model]
    H --> J[Sync artifacts to S3]
    H --> K[Local model]
    L[CSV upload] --> K
    K --> M[Rows with predicted_column]
```

## Technology stack

### Tech stack flow

![MongoDB to Python · imbalanced-learn to XGBoost · S3 to FastAPI](docs/tech-stack-flow.svg)

## Engineering design decisions

### Engineering decisions

| Component | Why it matters |
| --- | --- |
| [Feature preparation](sensor/components/data_transformation.py) | Fit preprocessing on the training split and apply it to both splits. SMOTE-Tomek balances training rows while the test set retains its observed class distribution. |
| [Training](sensor/components/model_trainer.py) | Check training F1 and the gap between training and test scores before promoting a candidate to evaluation. |
| [Model resolution](sensor/ml/model/estimator.py) | Load preprocessing and classifier together from the latest numeric model directory. Map predicted values back to `pos` and `neg`. |

Resampling happens on the training split so the holdout retains its original class distribution. Report positive-class recall and false positives together to show the maintenance consequences.

## Getting started

### Run the API locally

From the repository root, use a Python 3.8 environment matching the [Dockerfile](Dockerfile). The upload route requires `python-multipart` in addition to the listed dependencies.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt python-multipart
python main.py
```

Open [the API docs](http://localhost:8080/docs). To check that the server is responding without launching training, request the OpenAPI schema.

```bash
curl -fsS http://localhost:8080/openapi.json
```

#### Train a model

Before starting the service for training, set `MONGO_DB_URL` in your shell to a TLS-enabled MongoDB connection. The [data reader](sensor/data_access/sensor_data.py) reads `sensordata.fromkafkatopic` directly. Load sensor documents matching the schema, including the `class` label.

Configure your own [training bucket](sensor/constant/s3_bucket.py), install the AWS CLI, and supply credentials with access to the target prefixes. The pipeline attempts to sync artifacts even on a failed run.

```bash
curl -sS http://localhost:8080/train
```

Check the response body and the latest `saved_models/<timestamp>/model.pkl` before scoring.

#### Score a CSV

Use feature columns in training order, excluding the target and dropped columns. The current route expects a multipart file in a GET request. Use curl because some clients reject GET bodies.

```bash
curl -sS -X GET -F 'file=@readings.csv' http://localhost:8080/predict
```

Expect the original rows with a new `predicted_column` rendered as HTML table markup. If the response says `Model is not available`, train a model or restore a trusted model directory locally.

## Limitations and future enhancements

### Trade-offs

For maintenance decisions, evaluate missed APS faults and unnecessary inspections separately. A single aggregate score can hide both costs.
