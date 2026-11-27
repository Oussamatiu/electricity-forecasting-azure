# Electricity Consumption Forecasting with Azure Machine Learning

## 1. Project Overview

This project aims to develop an end-to-end Machine Learning solution using Microsoft Azure to predict future electricity consumption based on historical data.

The project combines Data Engineering and Machine Learning, covering data ingestion, storage, preprocessing, feature engineering, model training, evaluation, and inference.

We use a Linear Regression model to predict electricity consumption based on temporal features.

## 2. Project Objectives

- Automate data ingestion.
- Store and organize data in the cloud.
- Clean and prepare historical data.
- Apply feature engineering.
- Train and evaluate a regression model.
- Register and reuse the trained model.
- Create an inference pipeline for future predictions.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Microsoft Azure | Cloud infrastructure |
| Azure Data Factory | Data ingestion and orchestration |
| Azure Data Lake Storage Gen2 | Data storage and organization |
| Azure Machine Learning | Machine Learning lifecycle management |
| Azure ML Designer | Visual pipeline development |
| Python | Data processing |
| Pandas | Data manipulation |
| Jupyter Notebook | Data exploration and experimentation |
| Linear Regression | Electricity consumption prediction |

## 4. Project Architecture

```text
Source Dataset (CSV)
        |
        v
Azure Storage - Source Container
        |
        v
Azure Data Factory
        |
        v
Azure Storage - Target Container
        |
        v
Azure ML Datastore
        |
        v
Data Asset
        |
        v
Azure ML Designer
        |
        v
Training Pipeline
        |
        v
Model Registration
        |
        v
Inference Pipeline
        |
        v
Electricity Consumption Prediction
```

## 5. Dataset

The dataset contains historical electricity consumption observations.

- Number of rows: 145,362
- Number of columns: 2
- File format: CSV
- Problem type: Time Series Forecasting

| Column | Description |
|---|---|
| Datetime | Date and time of the observation |
| PJME_MW | Electrical load measured in megawatts (MW) |

The `PJME_MW` column is the target variable that our model aims to predict.

## 6. Data Exploration and Preparation

Before working with Azure, we created a Jupyter Notebook to explore the dataset and prepare the Machine Learning workflow.

The main tasks include:

- Understanding the dataset structure.
- Checking data types.
- Identifying missing values.
- Detecting duplicate records.
- Analyzing temporal patterns.
- Preparing the features required for model training.

The notebook serves as an experimental environment before implementing the final pipeline in Azure Machine Learning.

## 7. Azure Data Lake Storage Gen2

Azure Data Lake Storage Gen2 is a cloud storage service designed to store and organize large amounts of data.

In this project, we created an Azure Storage Account with the Hierarchical Namespace option enabled, allowing us to organize data into directories.

### Storage Account

**Screenshot to add:** Azure Storage Account configuration with Hierarchical Namespace enabled.

![Storage Account](pics/storage-account.png)

### Storage Containers

We created two containers:

- **Source Container:** Stores the original dataset.
- **Target Container:** Stores the data transferred by Azure Data Factory.

The destination data is organized using the following directory structure:

```text
target/
└── Year/
    └── Month/
        └── Day/
            └── data.csv
```

This structure facilitates data management, accessibility, and organization.

**Screenshot to add:** Source and target containers with the hierarchical directory structure.

![Storage Containers](pics/storage-containers.png)

## 8. Azure Data Factory

Azure Data Factory (ADF) is a cloud-based data integration and orchestration service.

In this project, we use ADF to transfer data from the source container to the target container and organize files according to a dynamic date-based path.

### Main Components

| Component | Purpose |
|---|---|
| Pipeline | Organizes and executes activities |
| Activity | Performs a specific operation |
| Linked Service | Defines connections to external resources |
| Dataset | Describes the location and format of data |
| Integration Runtime | Provides the integration infrastructure |
| Copy Data | Transfers data between sources and destinations |

### Linked Service

The Linked Service establishes a connection between Azure Data Factory and the Azure Storage Account.

**Screenshot to add:** Linked Service configuration in Azure Data Factory.

![Linked Service](pics/linked-service.png)

### Data Ingestion Pipeline

We created a pipeline using the Copy Data activity to transfer the CSV file between the two storage containers.

A dynamic destination path organizes the data by year, month, and day.

**Screenshot to add:** Azure Data Factory pipeline showing the Copy Data activity.

![ADF Pipeline](pics/adf-pipeline.png)

### Pipeline Monitoring

Azure Data Factory provides monitoring tools to track pipeline executions and identify errors.

**Screenshot to add:** Successful pipeline execution in the Monitor section.

![ADF Monitoring](pics/adf-monitoring.png)

## 9. Azure Machine Learning

Azure Machine Learning is a cloud service that allows developers and data scientists to build, train, evaluate, register, and deploy Machine Learning models.

In this project, we use Azure ML Designer to create and execute our Machine Learning pipelines.

### 9.1. Datastore

A Datastore provides a connection between Azure Machine Learning and an external storage service.

We use it to access the data stored in Azure Data Lake Storage Gen2 without manually configuring the storage connection for every pipeline.

**Screenshot to add:** Datastore configuration in Azure Machine Learning.

![Datastore](pics/datastore.png)

### 9.2. Data Asset

A Data Asset is a registered data resource that can be reused across different Machine Learning experiments and pipelines.

In this project, it references the `data.csv` file stored in the target container.

**Screenshot to add:** Registered Data Asset in Azure Machine Learning.

![Data Asset](pics/data-asset.png)

### 9.3. Compute Cluster

A Compute Cluster provides the computing resources required to execute Machine Learning pipelines.

We used the following configuration:

| Parameter | Value |
|---|---|
| Region | North Europe |
| Compute type | CPU |
| Virtual machine | Standard_DS11_v2 |
| vCPU | 2 |
| RAM | 14 GB |
| Minimum nodes | 0 |
| Maximum nodes | 1 |
| Autoscaling | Enabled |

Setting the minimum number of nodes to zero helps reduce compute costs when the cluster is not in use.

**Screenshot to add:** Compute Cluster configuration in Azure Machine Learning.

![Compute Cluster](pics/compute-cluster.png)

## 10. Azure ML Designer — Training Pipeline

Azure ML Designer provides a visual interface for building Machine Learning pipelines using predefined components and custom scripts.

### 10.1. Data Preprocessing

The preprocessing phase consists of cleaning and preparing the dataset before training the model.

| Component | Purpose |
|---|---|
| Summarize Data | Display descriptive statistics |
| Clean Missing Data | Handle missing values |
| Remove Duplicate Rows | Remove duplicate records |
| Edit Metadata | Correct data types |
| Execute Python Script | Apply custom data transformations |

### 10.2. Feature Engineering

Feature Engineering transforms raw data into meaningful features that help the model identify patterns.

Temporal features can be extracted from the `Datetime` column, such as:

- Year
- Month
- Day
- Hour
- Day of the week

The Execute Python Script component is used to implement custom transformations.

### 10.3. Data Splitting

The dataset is divided into two subsets:

- **Training Set:** Used to train the model.
- **Test Set:** Used to evaluate the model on unseen data.

Since the project involves time series data, the split should respect chronological order to prevent data leakage.

### 10.4. Model Training

We selected Linear Regression to predict electricity consumption as a continuous numerical value.

The Train Model component receives the selected algorithm and the training dataset.

The target column is `PJME_MW`.

### 10.5. Model Evaluation

The Score Model component generates predictions using the trained model and the test dataset.

The Evaluate Model component compares predicted values with actual values.

The main evaluation metrics are:

| Metric | Description |
|---|---|
| MAE | Mean Absolute Error |
| RMSE | Root Mean Squared Error |
| R² | Coefficient of Determination |

**Screenshot to add:** Evaluation metrics generated by the Evaluate Model component in Azure ML Designer.

![Model Evaluation](pics/model-evaluation.png)

### 10.6. Final Training Pipeline

The final pipeline combines all the components required for data preparation, model training, prediction, and evaluation.

```text
Data Asset
    |
    v
Data Preprocessing
    |
    v
Feature Engineering
    |
    v
Data Splitting
    |
    v
Train Model
    |
    v
Score Model
    |
    v
Evaluate Model
```

**Screenshot to add:** Complete Training Pipeline in Azure ML Designer.

![Training Pipeline](pics/training-pipeline.png)

## 11. Model Registration

After training and evaluating the model, it is registered in Azure Machine Learning.

Suggested model name:

`forecasting_model_v1`

Model registration allows us to store the trained model, manage its versions, and reuse it without repeating the training process.

**Screenshot to add:** Registered model showing its name and version.

![Registered Model](pics/registered-model.png)

## 12. Inference Pipeline

An Inference Pipeline uses an already trained model to generate predictions on new data without retraining the model.

The pipeline is created from the Training Pipeline using:

`Create inference pipeline → Real-time inference pipeline`

The inference pipeline retains the necessary data preparation, feature engineering, and prediction components.

```text
New Data
    |
    v
Data Preprocessing
    |
    v
Feature Engineering
    |
    v
Score Model <--- Trained Model
    |
    v
Electricity Consumption Prediction
```

The transformations applied during inference must match those used during training.

If the model uses lag features or rolling statistics, the required historical observations must also be available during inference.

**Screenshot to add:** Complete Inference Pipeline in Azure ML Designer.

![Inference Pipeline](pics/inference-pipeline.png)

## 13. Project Structure

```text
electricity-forecasting-azure/
├── data/
│   └── data.csv
├── notebooks/
│   └── exploration.ipynb
├── pics/
│   ├── storage-account.png
│   ├── storage-containers.png
│   ├── linked-service.png
│   ├── adf-pipeline.png
│   ├── adf-monitoring.png
│   ├── datastore.png
│   ├── data-asset.png
│   ├── compute-cluster.png
│   ├── model-evaluation.png
│   ├── training-pipeline.png
│   ├── registered-model.png
│   └── inference-pipeline.png
└── README.md
```

## 14. Future Improvements

- Compare multiple regression algorithms.
- Improve temporal feature engineering.
- Implement hyperparameter tuning.
- Track experiments using MLflow.
- Automate pipeline execution.
- Deploy the model using an Azure Online Endpoint.
- Build a dashboard for electricity consumption predictions.
- Monitor model performance in production.

## 15. Conclusion

This project demonstrates an end-to-end Machine Learning workflow using Microsoft Azure.

Azure Data Factory handles data ingestion and orchestration, Azure Data Lake Storage Gen2 provides structured data storage, and Azure Machine Learning manages model training, evaluation, registration, and inference.

The project demonstrates how Data Engineering and Machine Learning work together to build a cloud-based predictive solution.
