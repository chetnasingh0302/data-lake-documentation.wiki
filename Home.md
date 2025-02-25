Overview

A Data Lake is a centralized repository designed to store, process, and analyze vast amounts of structured, semi-structured, and unstructured data. Unlike traditional data warehouses, data lakes allow organizations to store raw data in its native format until needed.

# Famous Tools for Each Layer  

## 1. Data Sources:  
- **Databases:** MySQL, PostgreSQL, MongoDB, Snowflake  
- **Applications:** Salesforce, SAP, Workday (API-based connectors)  
- **IoT Devices:** AWS IoT Core, Google IoT  
- **Web/Mobile:** Firebase, Segment  
- **Third-party APIs:** Custom integrations, Zapier  
- **Streams:** Apache Kafka, AWS Kinesis  

## 2. Data Ingestion Layer:  
- **Batch Processing (ETL):** Apache NiFi, Apache Airflow, AWS Glue  
- **Stream Processing:** Kafka Streams, Apache Flink, Apache Pulsar  
- **Change Data Capture (CDC):** Debezium, Fivetran  
- **API Gateway:** Apollo GraphQL, Kong Gateway  

## 3. Storage Layer:  
- **Landing Zone:** AWS S3, Azure Blob Storage  
- **Trusted Zone:** Parquet, ORC, Delta Lake  
- **Refined Zone:** Iceberg, Hudi, Delta Lake  
- **Archive Zone:** AWS Glacier, Google Coldline  

## 4. Processing Layer:  
- **Batch Processing:** Apache Spark, Databricks  
- **Stream Processing:** Apache Flink, Spark Streaming  
- **Machine Learning:** MLflow, Spark ML, TensorFlow  
- **Data Quality & Governance:** Great Expectations, dbt, Apache Atlas  

## 5. Serving Layer:  
- **Data Warehouse:** Snowflake, BigQuery, Redshift  
- **OLAP/Semantic Layer:** Apache Superset, Looker  
- **Search Index:** Elasticsearch, OpenSearch  
- **Feature Store:** Feast, Tecton  
- **APIs:** GraphQL, REST, FastAPI  

## 6. Consumption Layer:  
- **BI Tools:** Tableau, Power BI, Looker  
- **Dashboards:** Grafana, Metabase  
- **Notebooks:** Jupyter, Databricks  
- **ML Applications:** SageMaker, Custom ML models  
- **Data Apps:** Streamlit, Dash  
- **Export:** CSV, Excel  

## 7. Monitoring & Observability:  
- Prometheus, Grafana, OpenLineage, Marquez  

