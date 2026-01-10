# News Virality Prediction with PySpark

This project predicts the **virality of news articles** using sentiment analysis and article metadata. It leverages **PySpark**, **TextBlob**, and **Spark MLlib** for large-scale data processing and machine learning.

## Features
- **News Data Collection:** Fetches news articles via [NewsAPI](https://newsapi.org/) with English language filtering.
- **Streaming Simulation:** Uses Kafka-like generator to simulate streaming data ingestion.
- **Data Processing:** Handles missing values, feature engineering (title length, sentiment), and label creation (`viral` vs `non-viral`).
- **Machine Learning:** Trains a **Random Forest Classifier** using PySpark MLlib.
- **Evaluation:** Computes **accuracy** and **AUC (ROC)**; visualizes predicted virality vs sentiment.
- **Scalable:** Supports PySpark for large datasets and can be integrated with streaming pipelines.

## Requirements
```bash
pip install pandas requests kafka-python pymongo mysql-connector-python findspark pyspark textblob langdetect cloudpickle
