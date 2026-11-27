# Electricity Consumption Forecasting with Azure Machine Learning

## 1. Project Overview

This project aims to develop an end-to-end Machine Learning solution on Microsoft Azure to predict future electricity consumption using historical data.

The project combines Data Engineering and Machine Learning concepts, covering the entire workflow from data ingestion and storage to data preprocessing, model training, evaluation, and inference.

We use a Linear Regression model to predict electricity consumption based on temporal features.

## 2. Project Objectives

- Automate data ingestion using Azure Data Factory.
- Store and organize data using Azure Data Lake Storage Gen2.
- Explore, clean, and prepare historical data.
- Apply feature engineering.
- Train and evaluate a regression model.
- Register and manage the trained model.
- Create an inference pipeline for new predictions.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Microsoft Azure | Cloud infrastructure |
| Azure Data Factory | Data ingestion and orchestration |
| Azure Data Lake Storage Gen2 | Data storage and organization |
| Azure Machine Learning | Machine Learning lifecycle management |
| Azure ML Designer | Visual pipeline development |
| Python | Data processing |
| Pandas | Data manipulation and analysis |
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
Data Preprocessing
        |
        v
Feature Engineering
        |
        v
Model Training and Evaluation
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

**Image 01 — Project Architecture**

> Add an architecture diagram showing all Azure services and the data flow between them.

![Project Architecture](pics/01-architecture.png)

## 5. Dataset

The dataset contains historical electricity consumption observations.

- Number of rows: 145,362
- Number of columns: 2
- File format: CSV
- Problem type: Time Series Forecasting / Regression

| Column | Description |
|---|---|
| Datetime | Date and time of the observation |
| PJME_MW | Electrical load measured in megawatts (MW) |

The `PJME_MW` column is the target variable that the model aims to predict.

**Image 02 — Dataset Preview**

> Add a screenshot showing the first rows of the dataset using `df.head()`.

![Dataset Preview](pics/02-dataset.png)

## 6. Exploratory Data Analysis (EDA)

Before working with Azure, we created a Jupyter Notebook to explore the dataset and prepare the different stages of the Machine Learning pipeline.

This phase helps us understand the data and identify potential quality issues before training the model.

The main tasks include:

- Inspecting the dataset structure.
- Checking data types.
- Identifying missing values.
- Detecting duplicate records.
- Analyzing electricity consumption over time.
- Identifying temporal patterns and trends.

**Image 03 — Exploratory Data Analysis**

> Add a chart showing electricity consumption over time.

![Exploratory Data Analysis](pics/03-eda.png)

## 7. Azure Infrastructure

### 7.1. Azure Data Lake Storage Gen2

Azure Data Lake Storage Gen2 is a cloud storage service designed to store and organize large amounts of data.

For this project, we created an Azure Storage Account with the Hierarchical Namespace option enabled.

This option allows us to organize files into a directory structure.

**Image 04 — Storage Account**

> Add a screenshot of the Storage Account configuration with Hierarchical Namespace enabled.

![Storage Account](pics/04-storage-account.png)

### Storage Containers

We created two containers:

- **Source Container:** Stores the original dataset.
- **Target Container:** Stores the data transferred by Azure Data Factory.

The target data is organized using the following structure:

```text
target/
└── Year/
    └── Month/
        └── Day/
            └── data.csv
```

This organization makes data easier to locate, manage, and process.

**Image 05 — Storage Containers**

> Add a screenshot showing the source and target containers and the hierarchical folder structure.

![Storage Containers](pics/05-containers.png)

### 7.2. Azure Data Factory

Azure Data Factory (ADF) is a cloud-based data integration and orchestration service.

In this project, we use ADF to automate the transfer of data from the source container to the target container.

The main components are:

| Component | Purpose |
|---|---|
| Pipeline | Organizes and executes activities |
| Activity | Performs a specific operation |
| Linked Service | Defines a connection to an external resource |
| Dataset | Describes the location and format of data |
| Integration Runtime | Provides the integration infrastructure |
| Copy Data | Transfers data between sources and destinations |

### Linked Service

A Linked Service establishes the connection between Azure Data Factory and the Azure Storage Account.

**Image 06 — Linked Service Configuration**

> Add a screenshot showing the Linked Service configuration.

![Linked Service](pics/06-linked-service.png)

### Data Ingestion Pipeline

We created a pipeline using the Copy Data activity to transfer the CSV file from the source container to the target container.

A dynamic path is used to organize the destination files by year, month, and day.

**Image 07 — Azure Data Factory Pipeline**

> Add a screenshot showing the ADF pipeline and the Copy Data activity.

![ADF Pipeline](pics/07-adf-pipeline.png)

### Pipeline Monitoring

Azure Data Factory provides monitoring tools to track pipeline executions and identify potential errors.

**Image 08 — Pipeline Execution**

> Add a screenshot of a successful pipeline execution from the Monitor section.

![ADF Monitoring](pics/08-adf-monitoring.png)

## 8. Azure Machine Learning

Azure Machine Learning is a cloud service that allows developers and data scientists to build, train, evaluate, register, and deploy Machine Learning models.

In this project, we use Azure ML Designer to create our Machine Learning pipelines visually.

### 8.1. Datastore

A Datastore provides a connection between Azure Machine Learning and an external storage service.

In our project, it connects the Azure ML workspace to the Azure Storage Account containing the processed data.

**Image 09 — Datastore Configuration**

> Add a screenshot showing the Datastore configuration in Azure Machine Learning.

![Datastore](pics/09-datastore.png)

### 8.2. Data Asset

A Data Asset is a registered data resource in Azure Machine Learning.

It allows us to reference and reuse data across multiple experiments and pipelines.

In this project, the Data Asset references the `data.csv` file stored in the target container.

**Image 10 — Data Asset**

> Add a screenshot showing the registered Data Asset.

![Data Asset](pics/10-data-asset.png)

### 8.3. Compute Cluster

A Compute Cluster provides the computing resources required to execute Machine Learning pipelines.

The following configuration was used:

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

**Image 11 — Compute Cluster**

> Add a screenshot showing the Compute Cluster configuration.

![Compute Cluster](pics/11-compute-cluster.png)

## 9. Training Pipeline

Azure ML Designer provides a visual interface for building Machine Learning pipelines using predefined components and custom scripts.

### 9.1. Data Preprocessing

Data preprocessing consists of cleaning and preparing the raw dataset before training the model.

The main components used include:

| Component | Purpose |
|---|---|
| Summarize Data | Display descriptive statistics |
| Clean Missing Data | Handle missing values |
| Remove Duplicate Rows | Remove duplicate records |
| Edit Metadata | Correct data types |
| Execute Python Script | Apply custom transformations |

**Image 12 — Data Preprocessing**

> Add a screenshot showing the data preprocessing components connected in Azure ML Designer.

![Data Preprocessing](pics/12-preprocessing.png)

### 9.2. Feature Engineering

Feature Engineering consists of transforming raw data into meaningful features that help the model identify patterns.

From the `Datetime` column, temporal features can be extracted, such as:

- Year
- Month
- Day
- Hour
- Day of the week

We use the Execute Python Script component to implement custom feature engineering operations.

**Image 13 — Feature Engineering**

> Add a screenshot showing the Python script used for feature engineering.

![Feature Engineering](pics/13-feature-engineering.png)

### 9.3. Data Splitting

The dataset is divided into two subsets:

- **Training Set:** Used to train the model.
- **Test Set:** Used to evaluate the model on unseen data.

Since this project involves time series data, the split should respect chronological order to prevent data leakage.

**Image 14 — Data Splitting**

> Add a screenshot showing the components used to separate training and testing data.

![Data Splitting](pics/14-data-splitting.png)

### 9.4. Model Training

We selected Linear Regression because the objective is to predict a continuous numerical value.

The Train Model component receives the selected algorithm and the training dataset.

The `PJME_MW` column is selected as the target variable.

**Image 15 — Model Training**

> Add a screenshot showing the Linear Regression and Train Model components, including the selected target column.

![Model Training](pics/15-model-training.png)

### 9.5. Model Evaluation

The Score Model component generates predictions using the trained model and the test dataset.

The Evaluate Model component compares the predicted values with the actual values.

The main evaluation metrics are:

| Metric | Description |
|---|---|
| MAE | Mean Absolute Error |
| RMSE | Root Mean Squared Error |
| R² | Coefficient of Determination |

MAE and RMSE measure prediction errors, while R² measures how well the model explains the variability of the target.

**Image 16 — Model Evaluation**

> Add a screenshot showing the actual evaluation metrics generated by Azure ML.

![Model Evaluation](pics/16-model-evaluation.png)

### 9.6. Final Training Pipeline

The final Training Pipeline combines data preprocessing, feature engineering, model training, prediction, and evaluation.

```text
Data Asset
    |
    v
Data Cleaning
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

**Image 17 — Final Training Pipeline**

> Add a complete screenshot of the Training Pipeline in Azure ML Designer, showing all connected components.

![Training Pipeline](pics/17-training-pipeline.png)

## 10. Model Registration

After training and evaluating the model, it is registered in Azure Machine Learning.

Suggested model name:

`forecasting_model_v1`

Model registration allows us to:

- Store the trained model.
- Manage model versions.
- Reuse the model without retraining it.
- Prepare the model for future deployment.

**Image 18 — Registered Model**

> Add a screenshot showing the registered model, its name, and version.

![Registered Model](pics/18-registered-model.png)

## 11. Inference Pipeline

An Inference Pipeline uses an already trained model to generate predictions on new data without retraining the model.

The pipeline is created from the Training Pipeline using the following option:

`Create inference pipeline → Real-time inference pipeline`

The inference workflow keeps the necessary preprocessing, feature engineering, and prediction components.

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

The same transformations used during training must also be applied during inference.

If the model uses lag features or rolling statistics, the required historical observations must also be provided.

**Image 19 — Inference Pipeline**

> Add a complete screenshot of the Inference Pipeline in Azure ML Designer.

![Inference Pipeline](pics/19-inference-pipeline.png)

### 11.1. Prediction Results

The Score Model component generates predictions based on new input data.

After a successful pipeline execution, the prediction results can be accessed through the Scored Dataset output.

The `Scored Labels` column contains the predicted electricity consumption values.

**Image 20 — Prediction Results**

> Add a screenshot showing the prediction results and the Scored Labels column.

![Prediction Results](pics/20-predictions.png)

## 12. Project Structure

```text
electricity-forecasting-azure/
|
├── data/
│   └── data.csv
|
├── notebooks/
│   └── exploration.ipynb
|
├── pics/
│   ├── 01-architecture.png
│   ├── 02-dataset.png
│   ├── 03-eda.png
│   ├── 04-storage-account.png
│   ├── 05-containers.png
│   ├── 06-linked-service.png
│   ├── 07-adf-pipeline.png
│   ├── 08-adf-monitoring.png
│   ├── 09-datastore.png
│   ├── 10-data-asset.png
│   ├── 11-compute-cluster.png
│   ├── 12-preprocessing.png
│   ├── 13-feature-engineering.png
│   ├── 14-data-splitting.png
│   ├── 15-model-training.png
│   ├── 16-model-evaluation.png
│   ├── 17-training-pipeline.png
│   ├── 18-registered-model.png
│   ├── 19-inference-pipeline.png
│   └── 20-predictions.png
|
└── README.md
```

## 13. Future Improvements

- Compare multiple regression algorithms.
- Improve temporal feature engineering.
- Implement hyperparameter tuning.
- Track experiments using MLflow.
- Automate pipeline execution.
- Deploy the model using an Azure Online Endpoint.
- Build a dashboard for electricity consumption predictions.
- Monitor model performance and data drift.

## 14. Conclusion

This project demonstrates an end-to-end Machine Learning workflow using Microsoft Azure.

Azure Data Factory handles data ingestion and orchestration, Azure Data Lake Storage Gen2 provides structured data storage, and Azure Machine Learning manages model training, evaluation, registration, and inference.

The project demonstrates how Data Engineering and Machine Learning can work together to build a cloud-based predictive solution.
