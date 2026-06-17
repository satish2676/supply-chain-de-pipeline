# supply-chain-DE-pipeline
End-to-End Supply Chain Data Pipeline using AWS S3, PySpark and Snowflake
# 🏭 End-to-End Supply Chain Data Pipeline

## Overview
A complete Data Engineering pipeline that processes 
supply chain order data from raw CSV to cloud 
data warehouse using AWS S3, PySpark, and Snowflake.

## Architecture
Raw CSV → AWS S3 → PySpark (Colab) → Snowflake

## Tools & Technologies
| Tool | Purpose |
|------|---------|
| AWS S3 | Cloud data storage (raw + processed) |
| Python + boto3 | S3 connection & file operations |
| PySpark | Data cleaning & transformation |
| Pandas | DataFrame operations |
| Snowflake | Cloud data warehouse |
| Google Colab | Execution environment |

## Pipeline Steps
1. Upload raw CSV to AWS S3 (raw-data/)
2. Connect to S3 using boto3
3. Load into PySpark DataFrame via Pandas
4. Clean data: deduplication, null handling,
   column standardization
5. Save cleaned CSV back to S3 (processed-data/)
6. Load into Snowflake data warehouse
7. Run SQL analytics on Snowflake

## Dataset
- 500 supply chain orders
- 12 columns: ORDER_ID, PO_NUMBER, COMMODITY,
  ORDER_QTY, DISPATCH_QTY, STATUS, LOCATION etc.

## Key Results
- 500 rows processed successfully
- Zero duplicates, nulls handled automatically
- Data available in Snowflake for SQL analytics

## How to Run
1. Clone this repo
2. Install requirements: pip install -r requirements.txt
3. Add your AWS and Snowflake credentials
4. Run notebook cells in order

## Author
Satish Gandham | Data Engineer
GitHub: satish2676
