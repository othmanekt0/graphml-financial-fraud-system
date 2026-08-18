# GraphML Financial Fraud Detection System

An end-to-end fraud detection system combining **graph-based modeling, behavioral feature engineering, and machine learning** to identify and investigate suspicious financial transactions.

The project transforms raw transactional data into a **Neo4j financial graph**, extracts graph-inspired and temporal behavioral features, trains an **XGBoost fraud detection model**, and injects the resulting risk predictions back into the graph for investigation and visualization.

---

## 🎯 Objectives

The main objective is to build an end-to-end fraud detection pipeline covering:

- Transaction data extraction and ETL
- Graph modeling with Neo4j
- Account, merchant, device, and transaction relationship modeling
- Graph-based and behavioral feature engineering
- Supervised fraud classification with XGBoost
- Fraud probability and risk scoring
- Machine learning prediction injection into Neo4j
- Interactive fraud investigation through Streamlit

---

## 🏗️ Architecture

```text
                  Raw Kaggle Dataset
                           │
                           ▼
               ┌─────────────────────┐
               │   Data Extraction   │
               │      & Cleaning     │
               └──────────┬──────────┘
                          │
                          ▼
               ┌─────────────────────┐
               │     ETL Pipeline    │
               │   Python / Pandas   │
               └──────────┬──────────┘
                          │
              ┌───────────┴───────────┐
              ▼                       ▼
        accounts.csv            merchants.csv
        devices.csv             transactions.csv
              │                       │
              └───────────┬───────────┘
                          ▼
                  ┌───────────────┐
                  │     Neo4j     │
                  │   Financial   │
                  │     Graph     │
                  └───────┬───────┘
                          │
                          ▼
               Graph & Temporal Features
                          │
                          ▼
               ┌─────────────────────┐
               │       XGBoost       │
               │ Fraud Classification│
               └──────────┬──────────┘
                          │
                          ▼
                Fraud Probability
                   & Risk Score
                          │
                          ▼
               ┌─────────────────────┐
               │  Neo4j Enrichment   │
               │   ML Predictions    │
               └──────────┬──────────┘
                          │
                          ▼
               ┌─────────────────────┐
               │ Streamlit Dashboard │
               │ Fraud Investigation │
               └─────────────────────┘
```

---

## 📊 Data Pipeline

The project uses the publicly available Kaggle Credit Card Fraud Detection dataset.
The original training and testing datasets are merged into a unified dataset and cleaned before graph modeling.

A deterministic transaction identifier is generated using SHA-256 from transaction attributes:
- Credit card number
- Transaction timestamp
- Transaction amount
- Merchant

This identifier provides a stable reference for each transaction throughout the pipeline.

### ETL Outputs
The preprocessing stage produces four graph-ready CSV files:

| File | Description |
| --- | --- |
| `accounts.csv` | Account entities |
| `merchants.csv` | Merchant entities |
| `devices.csv` | Synthetic device entities |
| `transactions.csv` | Transaction records and relationships |

*Note: Synthetic devices are generated because the original dataset does not provide device information. Shared devices are deliberately introduced to simulate relationship patterns that can be useful for fraud investigation.*

---

## 🕸️ Neo4j Graph Model

The financial ecosystem is represented as a graph containing four main node types:
- `(:Account)`
- `(:Transaction)`
- `(:Merchant)`
- `(:Device)`

### Relationships:
- `(Account)-[:MADE]->(Transaction)`
- `(Transaction)-[:TO]->(Merchant)`
- `(Transaction)-[:USING_DEVICE]->(Device)`

This structure makes it possible to investigate relationships that are difficult to capture using a traditional tabular representation. For example, multiple accounts sharing the same device can be identified through graph traversal and used as an additional fraud signal.

---

## 🧮 Feature Engineering

Transaction-level features combine graph context with temporal behavioral information.

### Account Features
- Number of previous transactions
- Historical average transaction amount
- Time since previous transaction
- Number of merchants interacted with
- Number of shared devices

### Device Features
- Number of previous transactions
- Historical average transaction amount
- Number of accounts associated with the device
- Time since previous transaction

### Merchant Features
- Number of previous transactions
- Historical average transaction amount
- Number of accounts interacting with the merchant
- Time since previous transaction

These features allow the model to compare a transaction with the historical behavior of the associated account, device, and merchant.

---

## 🤖 Machine Learning

An XGBoost classifier is trained to identify fraudulent transactions. The target variable is `is_fraud`.

Non-predictive identifiers and metadata are excluded from the feature matrix:
- `transaction_id`
- `timestamp`
- `account_id`
- `device_id`
- `merchant_id`

### Class Imbalance
Fraudulent transactions represent only a small percentage of the dataset. The model therefore uses XGBoost's `scale_pos_weight` parameter to give greater importance to the minority fraud class.

### Train-Test Split
The dataset is divided using an 80/20 stratified train-test split:
- **80%** training data
- **20%** testing data

Stratification preserves the fraud ratio across both datasets.

### Model Configuration
- `n_estimators = 500`
- `max_depth = 6`
- `learning_rate = 0.1`
- `subsample = 0.8`
- `colsample_bytree = 0.8`

---

## 📈 Model Performance

The trained model achieved:

| Metric | Result |
| --- | --- |
| **ROC-AUC** | 0.9899 |
| **Fraud Recall** | 88% |
| **Fraud Precision** | 28% |
| **Fraudulent Transactions Detected** | 1,697 / 1,930 |

The results demonstrate strong discrimination between fraudulent and legitimate transactions despite the highly imbalanced dataset. The model prioritizes fraud recall, which is particularly important in financial fraud detection where undetected fraudulent activity can have significant consequences.

*Note: Accuracy is not used as the primary performance indicator because the dataset is highly imbalanced. ROC-AUC, precision, recall, and the confusion matrix provide a more meaningful evaluation.*

---

## 🔎 Feature Importance

The most influential features included:

| Feature | Importance |
| --- | --- |
| **Transaction amount** | 0.487 |
| **Merchant historical average amount** | 0.141 |
| **Time since last account transaction** | 0.086 |

These results indicate that transaction value and deviations from historical behavioral patterns are important signals for identifying suspicious activity.

---

## 🔄 ML Prediction Injection

After training, the model generates a fraud probability for every transaction. Predictions are written back to the corresponding Neo4j Transaction nodes.

Each transaction is enriched with:
- `predicted_fraud_proba`
- `predicted_fraud_label`

A probability threshold of 0.8 is used to determine the final fraud label. This creates a closed-loop architecture:

```text
Graph Data ➔ Feature Engineering ➔ Machine Learning ➔ Fraud Prediction ➔ Neo4j Graph Enrichment ➔ Fraud Investigation
```

This integration allows machine learning predictions to be combined with graph relationships during fraud investigation.

---

## 📊 Interactive Fraud Monitoring Dashboard

A Streamlit dashboard was developed as the analytical layer of the system. The dashboard connects to the Neo4j graph and provides an interface for exploring enriched transaction data and investigating suspicious activity.

The dashboard is designed to support:
- Fraud monitoring
- Transaction exploration
- Risk analysis
- Suspicious account investigation
- Graph-based fraud analysis
- Transaction simulation
- Exploration of suspicious relationships

The combination of Neo4j and Streamlit allows users to move from a model-generated fraud signal toward contextual investigation of the entities and relationships surrounding a transaction.

---

## 🔍 Fraud Investigation

One of the main advantages of the project is the combination of machine learning predictions and graph context. A suspicious transaction can be investigated through its relationships:

```text
Account ──[MADE]──> Transaction ──[TO]──> Merchant
                           │
                    [USING_DEVICE]
                           ▼
                        Device
```

This makes it possible to investigate patterns such as:
- Multiple accounts using the same device
- Accounts repeatedly interacting with specific merchants
- Unusual transaction amounts
- Abnormal transaction frequency
- Sudden behavioral changes
- Connections between multiple suspicious transactions

The graph therefore provides contextual information that complements the fraud probability produced by the machine learning model.

---

## 🛠️ Technology Stack

| Category | Technologies |
| --- | --- |
| **Programming Language** | Python |
| **Data Processing** | Pandas, NumPy |
| **Data Source** | Kaggle |
| **Graph Database** | Neo4j |
| **Graph Query Language** | Cypher |
| **Machine Learning** | XGBoost, Scikit-learn |
| **Visualization** | Streamlit, Matplotlib |
| **Model Persistence** | Joblib |
| **Data Processing Approach** | ETL / Feature Engineering |

---

## 📁 Repository Structure

```text
graphml-financial-fraud-system/
│
├── graphml_financial_fraud_system.ipynb
└── README.md
```

The notebook contains the complete project workflow, including:
- Data extraction
- Data consolidation
- Data cleaning
- Transaction ID generation
- ETL processing
- Neo4j graph modeling
- Graph feature engineering
- Temporal feature engineering
- Machine learning
- Model evaluation
- Fraud prediction
- Neo4j graph enrichment
- Streamlit dashboard integration

---

## 🚀 Getting Started

### 1. Clone the repository:
```bash
git clone https://github.com/othmanekt0/graphml-financial-fraud-system.git
cd graphml-financial-fraud-system
```

### 2. Open the main notebook:
Open `graphml_financial_fraud_system.ipynb` to see the documented workflow and implementation details.

### Main Python Dependencies:
- `pandas`
- `numpy`
- `scikit-learn`
- `xgboost`
- `neo4j`
- `joblib`
- `streamlit`
- `matplotlib`
- `kagglehub`

*Note: Some stages of the pipeline require a locally running Neo4j instance.*

---

## 🗄️ Neo4j Requirements

The graph modeling and graph-based feature extraction stages require Neo4j. The graph should contain the following labels:
- `Account`
- `Transaction`
- `Merchant`
- `Device`

With the following relationships:
- `(:Account)-[:MADE]->(:Transaction)`
- `(:Transaction)-[:TO]->(:Merchant)`
- `(:Transaction)-[:USING_DEVICE]->(:Device)`

Neo4j uniqueness constraints are used for:
- `account_id`
- `transaction_id`
- `merchant_id`
- `device_id`

This ensures reliable entity identification and protects the graph against duplicate nodes.

---

## 📦 Generated Artifacts

The complete workflow generates or uses several artifacts:
- `unified_fraud_data.csv`
- `accounts.csv`
- `merchants.csv`
- `devices.csv`
- `transactions.csv`
- `transactions_features.csv`
- `fraud_model_xgb.pkl`

The `transactions_features.csv` dataset contains the engineered transaction-level features used by the machine learning stage. The trained `fraud_model_xgb.pkl` file contains the serialized XGBoost model.

---

## 🔐 Data & Security

- The project uses a simulated financial transaction dataset and does not rely on real customer financial information.
- Sensitive database credentials and private connection information are not included in the repository.
- The Neo4j-dependent portions of the workflow are documented in the notebook and require a local database environment for execution.

---

## 🧠 Key Technical Concepts

This project combines several areas of modern data and AI engineering:

### Data Engineering
- ETL pipelines
- Data cleaning & standardization
- Entity restructuring & referential integrity
- Deterministic identifiers
- Batch processing

### Graph Analytics
- Neo4j & Cypher
- Graph data modeling
- Relationship & entity connectivity analysis
- Shared-device analysis

### Machine Learning
- Supervised classification
- XGBoost
- Imbalanced learning
- Probability scoring & risk propagation
- Feature importance & model persistence

### Fraud Analytics
- Behavioral anomaly detection
- Transaction velocity & frequency analysis
- Historical transaction behavior comparison

---

## 🗺️ Future Improvements

Potential extensions include:
- Graph Neural Networks (GNNs)
- Graph embeddings
- Community detection for fraud rings
- Real-time transaction scoring & streaming fraud detection with Kafka
- Advanced anomaly detection & graph-based risk propagation
- Automated fraud investigation & real-time dashboard updates
- Production-oriented deployment architecture

---

## 👨‍💻 Project Info

**GraphML Financial Fraud Detection System**  
An end-to-end Data Engineering + Graph Analytics + Machine Learning project combining transactional data processing, graph modeling, behavioral analytics, supervised learning, and interactive fraud investigation.
