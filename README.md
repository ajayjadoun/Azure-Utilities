# 🚀 Azure Utilities

## 📌 Overview
This repository contains reusable utilities and implementations for Azure Data Engineering services. It helps in building scalable, production-ready data pipelines using Azure tools like ADF, Databricks, ADLS, and Event Hub.

---

## 🏗️ Architecture
Data Source → Ingestion → Storage → Processing → Streaming → Visualization

- Ingestion: ADF / SDK / AzCopy  
- Storage: ADLS Gen2  
- Processing: Databricks (PySpark)  
- Streaming: Event Hub  
- Visualization: Power BI  

---

## ⚙️ Services Covered

### Azure Data Factory (ADF)
- Pipeline orchestration  
- Batch & incremental data loads  

### Azure Databricks
- PySpark transformations  
- Delta Lake (Bronze, Silver, Gold architecture)  

### Azure Data Lake Storage (ADLS Gen2)
- Centralized storage  
- Handles structured & unstructured data  

### Azure Event Hub
- Real-time data streaming  
- Event-driven pipelines  

### AzCopy & Azure SDK
- High-performance data upload  
- Parallel processing using threading  

---

## 📂 Project Structure

Azure-Utilities/
│
├── data_ingestion/
│   ├── adf/
│   ├── sdk/
│   └── azcopy/
│
├── data_processing/
│   ├── pyspark/
│   └── delta/
│
├── streaming/
│   └── eventhub/
│
├── config/
│   └── config.yaml
│
├── logs/
│
└── README.md

---

## 🔄 Data Flow

1. Data is ingested using ADF / SDK / AzCopy  
2. Stored in ADLS (Raw Layer)  
3. Processed in Databricks using PySpark  
4. Stored as Delta Tables  
5. Streamed to Event Hub (if required)  
6. Visualized in Power BI  

---

## 🚀 Features

- Parallel data ingestion (multi-threading)  
- Incremental & full load support  
- Delta Lake optimization  
- Scalable architecture  
- Batch + Streaming support  
- Config-driven pipelines  

---

## 📊 Performance Example

- Total Data Processed: 167.6 GB  
- Processing Time: ~31 minutes  
- Parallel Threads: 12  
- Tool Used: AzCopy + Python Threading  

---

## 🛠️ Setup

### Prerequisites
- Azure Subscription  
- Databricks Workspace  
- ADLS Gen2  
- Python 3.x  

---

### Installation

git clone https://github.com/your-username/Azure-Utilities.git  
cd Azure-Utilities  
pip install -r requirements.txt  

---

### Configuration (config.yaml)

storage_account: "<your_storage_account>"  
container: "<your_container>"  
threads: 12  
write_mode: "overwrite"  

---

## ▶️ Usage

### Run Upload Script
python data_ingestion/sdk/upload.py  

### Run Databricks Job
df = spark.read.format("delta").load("/mnt/bronze")  

---

## 📈 Optimization Techniques

- Z-Ordering  
- Partitioning  
- File size optimization using coalesce()  
- Parallel ingestion using threading  

---

## 🤝 Contribution

Feel free to contribute by improving code, adding new Azure services, or enhancing documentation.

---

## 📬 Contact

Ajay Singh Jadoun  
ajay.dataengineer.ai@gmail.com  

---

## ⭐ Note
This repository is designed for learning and real-world Azure Data Engineering implementations.
