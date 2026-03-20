markdown
# S3 Data Pipeline Project

## 📌 Overview
This project demonstrates how to:
1. Create an S3 bucket using **boto3**.
2. Upload a ZIP file to S3.
3. Extract files from the ZIP (locally or via cloud services).
4. Read data into a DataFrame from S3.
5. Perform null-value analysis column by column by using an user defined function.

# AWS Lambda + Databricks Pipeline for ZIP Extraction and DataFrame Loading

## 📌 Overview
This pipeline automates the process of:
1. Uploading a ZIP file to an S3 bucket.
2. Triggering an AWS Lambda function to unzip the file and store its contents back in S3.
3. Reading the extracted files into Databricks Spark DataFrames.
4. Performing null value checks for data quality.

---

## 🔑 Step 1: Upload ZIP File to S3
- Bucket name: `ritzzz`
- Example path: `s3://ritzzz/compressed/Archive.zip`

---

## 🔑 Step 2: AWS Lambda Function
Lambda is triggered when a new ZIP file is uploaded to the `compressed/` prefix.

### IAM Role Requirements
Attach a policy with at least:
```json
{
  "Effect": "Allow",
  "Action": ["s3:GetObject", "s3:PutObject", "s3:ListBucket"],
  "Resource": [
    "arn:aws:s3:::ritzzz",
    "arn:aws:s3:::ritzzz/*"
  ]
}
