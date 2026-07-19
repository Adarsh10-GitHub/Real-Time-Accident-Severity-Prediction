# 🚦 Smart City Traffic Accident Prediction & Real-Time Analytics

## 📖 Project Overview

Road traffic accidents remain one of the leading challenges for modern smart cities. When an accident is reported, emergency operators often have limited information about its severity, making it difficult to allocate the appropriate emergency resources. Overestimating the response wastes valuable resources, while underestimating it can delay life-saving assistance during the critical "Golden Hour."

This project presents an end-to-end **Big Data and Machine Learning solution** for intelligent traffic accident monitoring and emergency response. Using historical road accident data, a machine learning model is trained to predict accident severity based on environmental, road, and vehicle-related attributes. The trained model is then deployed within a real-time streaming architecture where incoming accident events are continuously processed using **Apache Spark Structured Streaming**, allowing severity predictions and operational insights to be generated in near real time.

To emulate a production-grade streaming environment, the application leverages **Apache Kafka** for data ingestion, **Apache Spark Structured Streaming** for distributed stream processing, **PySpark MLlib** for machine learning inference, and **Docker containers** to provide a portable and reproducible runtime environment.

---

# ✨ Features

### 🚗 Historical Accident Analysis

- Load and preprocess historical UK road accident datasets.
- Perform feature engineering and missing value imputation.
- Explore accident trends through statistical analysis and visualisations.

### 🤖 Machine Learning Model Development

- Build predictive models using PySpark MLlib.
- Train and evaluate Random Forest and Gradient Boosted Tree models.
- Perform hyperparameter tuning to improve prediction performance.
- Persist the best-performing model for deployment.

### 📡 Real-Time Data Streaming

- Simulate live accident events using an Apache Kafka producer.
- Continuously publish accident records into Kafka topics.
- Mimic real-world traffic sensor data streams.

### ⚡ Stream Processing

- Consume streaming events using Apache Spark Structured Streaming.
- Apply feature transformations on incoming data.
- Load the trained machine learning pipeline.
- Generate accident severity predictions in real time.
- Aggregate streaming results using tumbling windows.

### 📊 Live Analytics Dashboard

- Display high-severity accidents as they occur.
- Monitor accident severity distributions over time.
- Visualise accident locations on an interactive geographic map.
- Provide operational insights to support emergency dispatch decisions.

### 🐳 Containerised Deployment

- Run Apache Kafka, Spark and supporting services inside Docker containers.
- Ensure consistent execution across different operating systems.
- Simplify environment setup and dependency management.

---

# 🎯 Objectives

The primary objective of this project is to demonstrate how **machine learning** and **stream processing** can be integrated to support intelligent decision-making in smart-city environments.

The project aims to:

- Build a scalable real-time streaming analytics pipeline.
- Predict road traffic accident severity using historical data.
- Deploy the trained ML model for online inference.
- Generate operational insights for emergency response centres.
- Demonstrate scalable Big Data processing using Apache Spark.
- Build an end-to-end streaming analytics pipeline representative of real-world intelligent transportation systems.

---

# 🚀 Technologies Used

- Apache Spark
- Spark Structured Streaming
- PySpark MLlib
- Apache Kafka
- Docker
- Python
- Jupyter Notebook
- Parquet
- Pandas
- Matplotlib
- Plotly

---

# 📂 Project Structure

```text
├── Model_Creation.ipynb            # Data preprocessing, feature engineering & ML model training
├── Task1_producer.ipynb            # Kafka Producer
├── Task2_spark_streaming.ipynb     # Spark Structured Streaming pipeline
├── Task3_consumer.ipynb            # Kafka Consumer & Real-Time Dashboard
│
├── best_model_gbt_weighted_v2/     # Saved production ML model
├── checkpoints/                    # Spark checkpointing
├── parquet/                        # Streaming output
├── A2B/
└── README.md
```

---

# ⚙️ Pipeline Workflow

### Stage 1 — Model Development

- Load historical accident datasets.
- Perform preprocessing and feature engineering.
- Train Random Forest and Gradient Boosted Tree models.
- Evaluate model performance.
- Save the best-performing model.

### Stage 2 — Streaming Data Generation

- Simulate real-time accident events.
- Publish streaming data to Kafka.

### Stage 3 — Stream Processing

- Consume Kafka streams.
- Perform feature transformations.
- Load the trained ML model.
- Predict accident severity.
- Generate window-based aggregations.
- Persist streaming outputs to Parquet.

### Stage 4 — Real-Time Visualisation

- Consume prediction streams from Kafka.
- Display:
  - High-severity accident counts
  - Severity distributions
  - Geographic accident map

---

# 🐳 Docker Environment

The streaming infrastructure is deployed using **Docker containers**, providing an isolated and reproducible execution environment.

The containerised setup includes:

- Apache Kafka
- Apache Spark
- Supporting runtime services

Using Docker eliminates dependency conflicts and enables the complete streaming pipeline to be deployed consistently across different development environments.

---

# 🚀 Usage

### Step 1 — Train the Machine Learning Model

Run:

```bash
Model_Creation.ipynb
```

This notebook:

- Cleans the dataset
- Performs feature engineering
- Trains the machine learning model
- Evaluates model performance
- Saves the best-performing model

---

### Step 2 — Start the Kafka Producer

Run:

```bash
Task1_producer.ipynb
```

This notebook continuously streams simulated accident events into an Apache Kafka topic.

---

### Step 3 — Start Spark Structured Streaming

Run:

```bash
Task2_spark_streaming.ipynb
```

This notebook:

- Reads streaming events from Kafka
- Performs feature engineering
- Loads the trained ML model
- Predicts accident severity
- Computes streaming aggregations
- Writes outputs to Parquet and Kafka topics

---

### Step 4 — Launch the Dashboard

Run:

```bash
Task3_consumer.ipynb
```

The dashboard continuously visualises:

- High-severity accident counts
- Severity distributions
- Geographic accident locations

---

# 📊 Streaming Architecture

```text
                    Historical Accident Data
                              │
                              ▼
                 Data Preprocessing & Feature Engineering
                              │
                              ▼
              Random Forest / Gradient Boosted Tree Model
                              │
                              ▼
                    Saved Machine Learning Model
                              │
─────────────────────────────────────────────────────────────
                     Real-Time Streaming Pipeline
─────────────────────────────────────────────────────────────
                              │
                              ▼
                      Kafka Producer
                              │
                              ▼
                       Apache Kafka
                              │
                              ▼
             Spark Structured Streaming Application
                              │
          ┌───────────────────┼───────────────────┐
          │                   │                   │
          ▼                   ▼                   ▼
  Feature Engineering   ML Prediction   Window Aggregations
          │                   │                   │
          └───────────────────┼───────────────────┘
                              ▼
                  Parquet Files & Kafka Topics
                              │
                              ▼
               Consumer Dashboard & Visualisations
```

---

# 📈 Future Enhancements

- Deploy the application on Kubernetes.
- Integrate cloud storage and processing using AWS or Azure.
- Enable automated model retraining using streaming feedback.
- Add Prometheus and Grafana for monitoring.
- Store prediction results in PostgreSQL or Cassandra.
- Expose predictions through REST APIs.
- Develop a web-based dashboard using Streamlit or Dash.
- Implement CI/CD pipelines using GitHub Actions.

---

# 📄 License

This project is licensed under the **MIT License**. See the **LICENSE** file for more information.

---

# 🙏 Acknowledgements

- Apache Spark
- Apache Kafka
- PySpark MLlib
- Docker
- Jupyter Notebook
- UK Road Traffic Accident Dataset Contributors
- Open Source Community

---

⭐ **If you found this project useful, consider giving it a star! Contributions, suggestions, and feedback are always welcome.**