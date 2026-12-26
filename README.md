# 🍃 Tea Leaf Plucking Productivity Prediction

### An End-to-End Machine Learning Operations (MLOps) Pipeline

\<p align="center">   \*\*Predicting Daily Tea Leaf Plucking Productivity Using Machine Learning and MLOps\*\* \</p>

\<p align="center">   ![Python]\([https://img.shields.io/badge/Python-3.12-blue?logo=python](https://img.shields.io/badge/Python-3.12-blue?logo=python))   ![MLflow]\([https://img.shields.io/badge/MLflow-Experiment%20Tracking-blue?logo=mlflow](https://img.shields.io/badge/MLflow-Experiment%20Tracking-blue?logo=mlflow))   ![DVC]\([https://img.shields.io/badge/DVC-Data%20Versioning-purple](https://img.shields.io/badge/DVC-Data%20Versioning-purple))   ![FastAPI]\([https://img.shields.io/badge/FastAPI-REST%20API-green?logo=fastapi](https://img.shields.io/badge/FastAPI-REST%20API-green?logo=fastapi))   ![Docker]\([https://img.shields.io/badge/Docker-Containerization-blue?logo=docker](https://img.shields.io/badge/Docker-Containerization-blue?logo=docker))   ![Kubernetes]\([https://img.shields.io/badge/Kubernetes-Deployment-blue?logo=kubernetes](https://img.shields.io/badge/Kubernetes-Deployment-blue?logo=kubernetes)) \</p>

---

## 📌 1. Project Overview

Tea leaf plucking is an important agricultural activity where productivity depends on several operational and environmental factors. Predicting daily plucking productivity can help improve workforce planning, operational efficiency and resource allocation.

This project develops an **end-to-end Machine Learning Operations (MLOps) pipeline** to predict daily tea leaf plucking productivity, measured in kilograms per worker.

Rather than focusing only on model development, the project demonstrates how a machine learning solution can be developed, tracked, deployed, monitored and improved through an integrated MLOps workflow.

The system brings together data preprocessing, data versioning, experiment tracking, model registration, API development, containerization, automated testing, monitoring and model retraining.

## 🎯 2. Project Objectives

- Develop a machine learning solution for predicting daily tea leaf plucking productivity.
- Build a structured and reproducible ML pipeline.
- Implement data versioning and experiment tracking.
- Track and manage different model versions.
- Deploy predictions through a REST API.
- Containerize the application for consistent execution.
- Implement automated testing and deployment workflows.
- Monitor data drift and support model retraining.

## 🏗️ 3. System Architecture

The project follows an end-to-end MLOps workflow:

```text
             DATA INPUT
                 |
                 ▼
        Data Preprocessing
                 |
                 ▼
          Data Versioning
              (DVC)
                 |
                 ▼
       Model Training Pipeline
                 |
                 ▼
       Experiment Tracking
              (MLflow)
                 |
                 ▼
         Model Evaluation
                 |
                 ▼
         Model Registration
                 |
                 ▼
           FastAPI Server
                 |
                 ▼
         Docker Container
                 |
                 ▼
       Kubernetes Deployment
                 |
                 ▼
       Prediction & Monitoring
                 |
                 ▼
          Data Drift Check
                 |
                 ▼
          Model Retraining
```

## ⚙️ 4. Technology Stack

| Technology       | Purpose                                  |
| ---------------- | ---------------------------------------- |
| Python 3.12      | Core programming language                |
| Machine Learning | Productivity prediction                  |
| DVC              | Data and pipeline versioning             |
| MLflow           | Experiment tracking and model management |
| FastAPI          | Model serving through REST APIs          |
| Docker           | Application containerization             |
| Kubernetes       | Container orchestration and deployment   |
| CI/CD            | Automated testing and workflow execution |

## 🔄 5. End-to-End MLOps Workflow

### 5.1 Data Preprocessing

The pipeline begins with data preparation and preprocessing to make the input suitable for machine learning model training.

### 5.2 Data Versioning with DVC

DVC is integrated to manage data versions and support reproducibility across different pipeline executions.

### 5.3 Experiment Tracking with MLflow

MLflow is used to track machine learning experiments, manage model versions and maintain experiment records.

### 5.4 Model Training and Evaluation

Machine learning models are trained and evaluated to identify the best-performing model for productivity prediction.

### 5.5 Model Registration

The selected model is registered and managed to support model version control and deployment.

### 5.6 API Development with FastAPI

FastAPI provides an interface for serving predictions through REST API endpoints.

### 5.7 Containerization with Docker

Docker packages the application and its dependencies into a consistent execution environment.

### 5.8 Deployment with Kubernetes

Kubernetes is used as part of the deployment workflow for container orchestration.

### 5.9 Automated Testing and CI

Automated testing and CI workflows help validate the application and support reliable development.

### 5.10 Monitoring and Retraining

The pipeline includes data drift monitoring and model retraining to support improvements when data characteristics change.

## 📊 6. Model Performance and Results

The project includes model version tracking and evaluation as part of the MLOps workflow.

**Reported result:**

- The recorded champion model achieved a **34.90% reduction in Mean Absolute Error (MAE)** compared with Version 1 on the retraining check set.
- The containerized prediction API was successfully tested.
- API testing included health checks, prediction requests and structured JSON logging.

## 🚀 7. Key Features

- End-to-end machine learning pipeline.
- Reproducible data and model workflows.
- Experiment tracking and model registration.
- REST API-based prediction serving.
- Docker-based containerization.
- Kubernetes deployment workflow.
- Automated testing and CI integration.
- Data drift monitoring.
- Model retraining support.

## 💡 8. What This Project Demonstrates

This project demonstrates the practical application of MLOps concepts beyond traditional machine learning model development.

It brings together several important stages of the ML lifecycle:

- Model development and evaluation.
- Experiment and model version management.
- Reproducible data workflows.
- API-based model deployment.
- Containerized application execution.
- Automated validation.
- Monitoring and continuous improvement.

## 🔮 9. Future Enhancements

Potential improvements include:

- Adding real-time productivity prediction.
- Developing an interactive monitoring dashboard.
- Integrating additional agricultural and environmental features.
- Improving automated model selection.
- Expanding model monitoring and performance alerts.
- Implementing more advanced model retraining strategies.

## 👩‍💻 10. Project Information

**Project:** Tea Leaf Plucking Productivity Prediction
**Group ID:** G159
**Problem ID:** MP179
**Domain:** Machine Learning | MLOps | Agricultural Technology
**Institution:** Bennett University
**Course:** MLOps

**Collaborative Project:** Developed as a group project, with contributions to the machine learning and MLOps workflow.

---

\<p align="center">
&#x20; 🍃 \*\*Turning Machine Learning Models into Deployable, Reproducible and Maintainable Systems.\*\*
\</p>
