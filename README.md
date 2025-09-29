# aws-mini-etl-pipeline

## 📌 Project Overview
This project demonstrates a **mini ETL pipeline on AWS** using a small CSV dataset.  
The pipeline ingests raw data into **S3**, catalogs it with **AWS Glue**, queries it via **Amazon Athena**, and visualizes insights using **Amazon QuickSight**.  

This end-to-end workflow mimics a **data lake → catalog → query → BI** pipeline, commonly used in real-world analytics.

---

## ⚙️ Architecture
1. **Amazon S3** – Stores the raw CSV file (`covid_cases.csv`).  
2. **AWS Glue Crawler** – Automatically detects schema and catalogs the dataset into the Glue Data Catalog.  
3. **Amazon Athena** – Runs SQL queries directly on the cataloged S3 data.  
4. **Amazon QuickSight** – Builds interactive dashboards for visualization.  

---

## 🗂️ Dataset
A small sample COVID-19 dataset was used.

## ⚙️ Implementation Steps

### Phase 1 – Data Ingestion (S3)
1. Log in to the **AWS Console** and open the **S3 service**.
2. Create a new bucket named **`new_bucket`** (use your own unique name if this is taken).
3. Inside the bucket, create a folder called **`raw-data/`**.
4. Upload a CSV file into the `raw-data/` folder.

---

### Phase 2 – Data Cataloging (Glue)
1. Open the **AWS Glue** service from the AWS Console.
2. Create a new database named **`new_db`**.
3. Create a new crawler named **`new_crawler`**.
   - Data source: point it to `raw-data/`
   - IAM role: create or select a role with S3 + Glue permissions.
   - Target: select the database **`new_db`**.
4. Run the crawler to detect the schema and create a table in the Data Catalog (the table will appear as **`raw_data`**).

---

### Phase 3 – Querying (Athena)
1. Open the **Athena** service in the AWS Console.
2. Go to **Settings** and set the query results location to:  
   `s3:new-results/`
3. In the query editor:
   - Select the database **`new_db`**.
   - Select the table **`raw_data`**.
4. Run sample queries to check the structured data.


### Phase 4 – Visualization (QuickSight)

1. Open the **Amazon QuickSight** service from the AWS Console.
2. Create a new **data source**.
   - Workgroup: **primary**
3. Create a new **dataset**:
4. Select the x-axis and y-axis for visualization.
