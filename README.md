# 🛒 E-Commerce Sales Forecasting — ML Pipeline & Web App

## **Project Overview**

This project demonstrates a complete, end-to-end **machine learning pipeline** for forecasting product sales in an e-commerce setting.  
It includes **in-depth EDA, feature engineering, model training/tuning, and a deployed Streamlit web app** for interactive predictions.


## **Key Features**

- 📊 **Comprehensive EDA:** Outlier detection, feature analysis, and business insights.
- 🧑‍💻 **Feature Engineering:** RFM, time-based, and product-level features.
- 🤖 **Modeling:** XGBoost/LightGBM with hyperparameter tuning and robust evaluation.
- 🌐 **Interactive Web App:** User-friendly Streamlit app for real-time sales forecasting.
- 📝 **Clean Code & Documentation:** Modular, reproducible, and well-commented.
- 🚦 **Professional UX:** Clear limitations, tips, and personal branding.

---

## **Project Structure**

```
ecommerce-sales-forecasting/
│
├── app/                        # Streamlit web app
│   ├── app.py
│   ├── requirements.txt
│   └── sales_forecaster_xgb_v1.0.pkl
│
├── data/
│   └── processed/
│       ├── online_retail_cleaned.parquet
│       └── Online Retail.xlsx
│
├── models/
│   ├── tuning_results/
│   └── sales_forecaster_xgb_v1.0.pkl
│
├── notebooks/
│   ├── ecommerce-sales-forecasting.ipynb
│   ├── SUMMAR.md
│   └── requirements.txt
│
├── visuals/
│   ├── analysis phase (from raw data)/
│   ├── cleaned_data_visualization/
│   ├── screenshots/
│   └── trained_model/
│   
│
├── requirements.txt            # (Optional) Full project requirements
```

---

## **How to Run Locally**

### **1. Clone the Repository**
```cd ecommerce-sales-forecasting
```

### **2. Set Up Environment**

- **For the Streamlit App:**
    ```bash
    cd app
    pip install -r requirements.txt
    streamlit run app.py
    ```

- **For the Notebook:**
    ```bash
    cd notebooks
    pip install -r requirements.txt
    jupyter notebook
    ```

### **3. (Optional) Full Project Environment**
```bash
pip install -r requirements.txt
```

---

## **Screenshots**

**Notebook Processes**

<img src="visuals/screenshots/notebook/project-process.png" width="400"/> <br>

**Model Evaluation (Actual vs Predicted)**

<img src="visuals/screenshots/notebook/actual-vs-predicted.png" width="400"/> <br>

**Streamlit App — Input Form**

<img src="visuals/screenshots/app/page_1.png" width="400"/> <br>

**Streamlit App — Prediction Result**

<img src="visuals/screenshots/app/page_2.png" width="400"/>

---

## **Model Limitations & Notes**

- Trained on 2010-2011 e-commerce data (mostly UK sales).
- May be less accurate for other countries or recent years.
- Does not account for promotions, holidays, or external events.
- Best for products/customers similar to the training data.

---
