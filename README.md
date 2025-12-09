# IoT-Sensor-Analytics
This project implements a production-grade IoT Sensor Monitoring &amp; Anomaly Detection Pipeline using the Databricks Lakehouse Platform.
Designed for manufacturing and industrial IoT, the project demonstrates:

Medallion architecture (Bronze → Silver → Gold)

Streaming JSON ingestion (Auto Loader)

Semi-structured data flattening & feature engineering

Time-series transformations (rolling averages, deltas)

Business KPI dashboards

Machine learning anomaly detection

Secure storage using Unity Catalog Volumes

Automated end-to-end pipeline using Databricks Workflows

This project is built specifically to run on Databricks Community / Free Edition, which means:

❌ No MLflow experiments

❌ No access to DBFS root

✔ All models + checkpoints stored in UC Volume




iot-lakehouse/
│
├── data/
│   └── iot_sensor_data.zip
│
├── notebooks/
│   ├── 01_bronze_iot_autoloader.py
│   ├── 02_silver_iot_transform.sql
│   ├── 02b_silver_features.py
│   ├── 03_gold_iot_analytics.sql
│   ├── 04_ml_iot_anomaly_model.py
│   └── 05_ml_predictions.py
│
├── diagrams/
│   └── iot_architecture.png
│
└── README.md


Machines generate telemetry every 15 minutes:

Motors (MTR-001, MTR-002)

Pumps (PMP-010, PMP-011)

Cooling Tower Fan (FAN-020)

Each event is JSON:
Machines generate telemetry every 15 minutes:

Motors (MTR-001, MTR-002)

Pumps (PMP-010, PMP-011)

Cooling Tower Fan (FAN-020)

Each event is JSON:



                ┌────────────────────────────────────┐
                │  IoT Sensor NDJSON Files (raw)     │
                │  Day-wise sensor_events_*.json     │
                └─────────────────────┬──────────────┘
                                      │ Auto Loader (cloudFiles)
                                      ▼
┌───────────────────────────────────────────────────────────────────┐
│                           BRONZE LAYER                            │
│ Raw JSON → Delta, schema inference, checkpointing in UC Volume    │
└───────────────────────────────────────────────────────────────────┘
                                      ▼
┌───────────────────────────────────────────────────────────────────┐
│                            SILVER LAYER                           │
│ Flatten JSON                                                      │
│ Create time features (hour, date)                                 │
│ Rolling windows (avg, deltas)                                     │
│ Feature engineering                                               │
└───────────────────────────────────────────────────────────────────┘
                                      ▼
┌───────────────────────────────────────────────────────────────────┐
│                             GOLD LAYER                            │
│ Device KPIs (avg temp, peak vibration)                            │
│ Hourly anomaly summaries                                           │
│ Location health index                                              │
│ ML Predictions table                                               │
└───────────────────────────────────────────────────────────────────┘
                                      ▼
┌───────────────────────────────────────────────────────────────────┐
│                          ML ANOMALY MODEL                         │
│ RandomForestRegressor predicts expected temperature               │
│ Residual error → ML anomaly score                                 │
│ Stored in UC Volume (no MLflow)                                   │
└───────────────────────────────────────────────────────────────────┘
