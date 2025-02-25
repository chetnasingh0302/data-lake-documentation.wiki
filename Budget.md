# 🚀 Budget-Friendly Data Lake Architecture (Under ₹3,00,000/year)

## 💰 Budget Breakdown (₹25,000/month)

| **Category**              | **Recommended Tools**                    | **Estimated Monthly Cost (₹)** |
|---------------------------|----------------------------------------|------------------------------|
| **Storage**               | AWS S3 / Azure Blob (100-500GB)        | **₹2,000 - ₹5,000** |
| **Compute (ETL & Processing)** | AWS Glue, Apache Spark on EMR (Spot Instances) | **₹5,000 - ₹8,000** |
| **Data Ingestion**        | Airbyte (Free Tier) + Kafka (Basic Cluster) | **₹2,000 - ₹4,000** |
| **Data Warehouse**        | BigQuery (Pay-per-query) / Snowflake | **₹4,000 - ₹7,000** |
| **BI & Analytics**        | Metabase (Open Source), Grafana | **₹0 - ₹1,500** |
| **ML & AI (Optional)**    | AWS SageMaker Free Tier / Feast | **₹0 - ₹2,000** |
| **Security & Governance** | AWS IAM, dbt (Free Tier) | **₹0 - ₹1,500** |
| **Monitoring & Observability** | Prometheus + Grafana + AWS CloudWatch | **₹500 - ₹2,000** |

---

## 🚀 Total Estimated Budget (Under ₹3,00,000/year)
✅ **Minimum Setup Cost:** **₹15,000/month (~₹1.8 Lakh/year)**  
✅ **Maximum Setup Cost:** **₹25,000/month (~₹3.0 Lakh/year)**  

---

## 📉 Cost Optimization Strategies
- **Use Free Tiers & Open-Source Tools** (Airbyte, Metabase, Superset)
- **Optimize Storage Costs** (S3 Glacier for infrequent access)
- **Use Spot Instances for Compute** (AWS EMR, Databricks on-demand)
- **Monitor & Control Query Costs** in BigQuery/Snowflake
- **Use Pay-per-Query Pricing** Instead of Flat-Rate Compute

---

## 🛠️ Recommended Lean Data Lake Stack
✅ **Storage:** AWS S3 Standard (for raw data) + Glacier (for archive)  
✅ **Ingestion:** Airbyte (Free Tier) + Kafka (Basic)  
✅ **Processing:** Apache Spark (on AWS EMR with Spot Instances)  
✅ **Warehouse:** Google BigQuery (Serverless, Pay-per-Query)  
✅ **BI & Dashboards:** Metabase + Grafana (Free)  
✅ **Security & Governance:** AWS IAM + dbt (Free Tier)  

---
