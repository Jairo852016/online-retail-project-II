# Online Retail II – Machine Learning Workflow

## Problem Description

The **Online Retail II** dataset (UCI Machine Learning Repository) contains transactional records from a UK-based online retailer that sells all-occasion gifts.  
It covers all transactions between **2009-12-01** and **2011-12-09**, with nearly **1M records**. Each record includes invoice number, product code and description, quantity, invoice datetime, unit price, customer ID, and customer country.

### Objective

Apply **machine learning techniques** to analyze customer behavior and sales performance, following the structure defined in **Taller II – Maestría en Ciencia de Datos**:

1. **Data Preparation (Parte 0)**  
   - Download and load Online Retail II into pandas.  
   - Clean data: handle missing values, drop duplicates, filter canceled invoices and invalid rows.  
   - Create a `Revenue = Quantity × Price` field.  
   - Store cleaned data in SQLite and Excel for reproducibility.

2. **Customer Classification (Parte 1)**  
   - Compute **RFM (Recency, Frequency, Monetary)** features per customer.  
   - Define two categories: **Normal** vs **Premium** customers (top quantile by Monetary or combined z-score of RFM).  
   - Train supervised models (e.g. Logistic Regression) to classify customers.  
   - Evaluate with **Precision, Recall, F1, ROC-AUC**. Logistic Regression achieved >98% accuracy in test.

3. **Customer Segmentation (Parte 2)**  
   - Apply **K-Means clustering**, select k using silhouette score.  
   - Apply **Mean Shift clustering** with bandwidth tuning, compare number of clusters.  
   - Summarize and visualize cluster characteristics (average recency, frequency, monetary).  
   - Compare overlap between methods (contingency tables, heatmaps).

4. **Sales Prediction (Parte 3)**  
   - Aggregate **Revenue by month and country** (or week for more samples).  
   - Create predictive features:  
     - Calendar: month, quarter, year, is quarter-end  
     - Lags (1,2,3,…), rolling means/std (shifted to avoid leakage)  
     - Product category mix, top countries contribution  
   - Split data into train/test respecting time order.  
   - Train predictive models:  
     - **Linear Regression (log-transformed target)**  
     - **Random Forest Regressor**  
   - Evaluate with **MAE, MAPE, R²**. Random Forest consistently outperformed baseline and linear regression.

---

## Deliverables

- **Clean data**: `online_retail_II_clean.db` (SQLite) and processed CSV/Excel files.  
- **Notebooks**:  
  - `01_clean.ipynb` – Data preparation  
  - `02_eda.ipynb` – Exploratory Data Analysis  
  - `03_visualization.ipynb` – Plots (monthly sales, top countries/products)  
  - `04_customer_classification_RFM.ipynb` – Classification (Normal vs Premium)  
  - `05_customer_segmentation.ipynb` – K-Means & MeanShift clustering  
  - `06_sales_forecasting.ipynb` – Sales prediction models  
- **Reports**: PNG images of all plots (EDA, classification, clustering, forecasting).  
- **README.md** (this document).

---

## Project Structure
```
online-retail-project-II/
├─ data/                  # raw and processed data (.xlsx, .csv)
├─ db/                    # SQLite database with cleaned transactions
├─ notebooks/             # Jupyter notebooks (Parte 0–3)
├─ reports/               # saved charts and summaries
└─ README.md
```

---

## Quick Start
```bash
# Create a virtual environment
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run notebooks step by step
jupyter notebook
```

---

## License
For academic purposes within the **Maestría en Ciencia de Datos – Universidad Yachay Tech**.  
