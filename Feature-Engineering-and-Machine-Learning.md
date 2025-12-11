After you merge zeek files into a .zip file, import it into [ml_model_01.ipynb](https://github.com/bryanmilesk2020/cis3370-fall25-BM-JB/blob/main/notebooks/ml_model_01.ipynb). Make sure to have google colab open and open the code in a jupyter notebook.

The aforementioned jupyter notebook will generate a CSV file called "sessions_for_elastic.csv" that you feed into elasticsearch in order to visualize the information. Below is a run-down of the script...

# ** Overview of the Encrypted Traffic Analysis Notebook**
This Jupyter notebook performs encrypted network traffic analysis using Zeek logs and a machine learning classifier.
The goal is to detect malicious TLS/SSL sessions without decrypting any traffic, using only metadata and flow‑level statistics.

This workflow supports your final IDS project by preparing a clean dataset, extracting meaningful features, training a predictive model, and exporting results for Elasticsearch + Kibana.

## **1. Importing and Loading Zeek Logs**
Zeek generates several log files (e.g., conn.log, ssl.log, x509.log).
These logs contain structured metadata in tab‑separated formats.

The notebook:

Uses Pandas to read the logs into DataFrames

Normalizes field names

Merges the logs together on the connection UID (unique flow ID)

Purpose:
Turn raw Zeek logs into a single table where each row represents one network session with all available metadata combined.

## **2. Cleaning and Pre‑Processing the Data**
Zeek logs can contain missing fields, nested structures, and values stored as strings.
The notebook performs:

Dropping unneeded fields (debugging data, unused Zeek metadata)

Converting strings → numeric values (e.g., durations, packet sizes)

Filling missing values with safe defaults

Parsing timestamps into proper datetime formats

One‑hot encoding categorical variables (cipher suites, TLS versions, etc.)

Purpose:
Make the dataset machine‑learning‑ready so algorithms won’t break due to missing or non‑numeric values.

## **3. Feature Engineering**
Encrypted traffic analysis relies on metadata, not payloads.

The notebook extracts features such as:

Flow duration

Total bytes sent/received

Packet counts

TLS version used

Cipher suite offered

Certificate validity periods

JA3 / JA3S fingerprints (if included)

Number of server name indicators (SNI)

Ratio of bytes sent/received

Purpose:
Transform raw Zeek metadata into meaningful indicators of “benign vs. malicious” TLS behavior.

## **4. Training a Machine Learning Model**
The notebook trains a Random Forest Classifier using Scikit‑Learn.

Steps include:

Splitting data into train/test sets

Training on engineered features

Predicting malicious vs. benign sessions

Evaluating accuracy, precision, recall, and confusion matrix

Random Forest is chosen because:

It handles mixed feature types well

Works with noisy data

Provides feature importance for your dashboard later

## **5. Generating Predictions**
For every encrypted session, the notebook outputs:

prediction → benign or malicious

prediction_probability → model confidence

Cleaned metadata for Elasticsearch ingestion

This allows Kibana dashboards to highlight suspicious activity clearly.

## **6. Exporting Results for Elasticsearch**
The final step saves the model output into CSV files:

sessions_for_elastic.csv
Base dataset after merging + cleaning

sessions_for_elastic_pre.csv
Dataset after preprocessing and feature engineering

sessions_for_elastic_final.csv
Final dataset including model predictions
(this is the one uploaded into Elasticsearch)

These CSVs are formatted so Elasticsearch can ingest them cleanly using Kibana’s “Upload File” feature.

## **7. Use in Kibana Dashboard**
Once uploaded into Elasticsearch, Kibana can visualize:

Most common malicious IPs

Malicious TLS cipher suites

Session durations over time

Prediction confidence

Feature importance heatmaps

Benign vs malicious session counts

Suspicious certificates or SNI patterns

These visualizations make up your final IDS dashboard.

## **Summary**
This notebook automates the full workflow of an encrypted traffic IDS:

Load Zeek logs → combine them

Clean & preprocess TLS metadata

Engineer ML‑friendly features

Train a Random Forest classifier

Predict malicious vs benign encrypted flows

Export formatted CSVs

Send them to Elasticsearch → visualize in Kibana

It turns raw Zeek telemetry into a complete machine‑learning‑driven detection pipeline suitable for academic and professional IDS use.

