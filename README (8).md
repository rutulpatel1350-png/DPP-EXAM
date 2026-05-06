# Customer Purchase Propensity Analysis

API link - "https://dummyjson.com/users"

## 📌 Project Overview
This project focuses on **Customer Purchase Propensity Analysis** using Python and Data Science techniques.  
The main goal of this project is to analyze customer behavior, clean and preprocess data, perform feature engineering, and prepare the dataset for Machine Learning models.

The project combines data from:
- CSV Files
- JSON Files
- SQL Database
- API Data

After merging all datasets, different preprocessing and visualization techniques are applied to understand customer purchasing patterns.

---

# 🎯 Project Objective

The objective of this project is to:

- Understand customer purchasing behavior
- Analyze customer income, age, and transaction details
- Perform data cleaning and preprocessing
- Detect and handle missing values
- Detect outliers
- Apply feature engineering techniques
- Encode categorical data
- Scale numerical features
- Prepare final clean dataset for Machine Learning

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SQLite3
- Requests API
- Scikit-learn
- SciPy

---

# 📂 Dataset Sources

The project uses multiple data sources:

| Source Type | Description |
|---|---|
| CSV File | Customer information |
| JSON File | Transaction data |
| SQL Database | Product-related information |
| API Data | External user information |

---

# 📊 Project Workflow

## Step 1: Import Libraries
All required libraries are imported for:
- Data analysis
- Visualization
- Feature engineering
- Data preprocessing

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

---

## Step 2: Load Datasets

### CSV File
Customer data is loaded using Pandas.

```python
customers_df = pd.read_csv("customers.csv")
```

### JSON File
Transaction data is loaded from JSON.

```python
transactions_df = pd.read_json("transactions.json")
```

### SQL Database
SQL data is fetched using SQLite.

```python
conn = sqlite3.connect(':memory:')
```

### API Data
External user data is fetched using API requests.

```python
response = requests.get("https://dummyjson.com/users?limit=10")
```

---

## Step 3: Merge Datasets

Different datasets are merged using `customer_id`.

```python
df = pd.merge(customers_df, transactions_df, on='customer_id', how='left')
```

---

# 📈 Data Visualization

The following visualizations are created:

- Distribution plots
- Income analysis
- Age analysis
- Purchase comparison
- Correlation heatmap

Example:

```python
sns.heatmap(corr, annot=True)
```

---

# 🧹 Data Preprocessing

## Missing Value Handling

Techniques used:
- SimpleImputer
- KNNImputer
- IterativeImputer

```python
from sklearn.impute import SimpleImputer
```

---

## Outlier Detection

Outliers are detected using:
- Z-Score Method
- Statistical techniques

```python
from scipy import stats
```

---

# ⚙️ Feature Engineering

Feature engineering techniques used:

- Log Transformation
- Date Feature Extraction
- Interaction Features
- Income Grouping

Example:

```python
df['income_log'] = np.log1p(df['income'])
```

---

# 🔤 Encoding Techniques

Different encoding techniques are applied:

| Encoding Type | Purpose |
|---|---|
| Label Encoding | Binary categorical values |
| Ordinal Encoding | Ordered categories |

---

# 📏 Feature Scaling

Scaling techniques used:

- StandardScaler
- MinMaxScaler
- RobustScaler
- Normalizer

Example:

```python
from sklearn.preprocessing import StandardScaler
```

---

# ✅ Final Output

The final dataset contains:
- Cleaned data
- Engineered features
- Encoded categorical variables
- Scaled numerical columns

This dataset is ready for:
- Machine Learning
- Prediction models
- Business analytics

---

# 📌 Key Learnings

Through this project, we learned:

- Data cleaning
- Data preprocessing
- Feature engineering
- Visualization techniques
- Encoding methods
- Scaling methods
- Data merging from multiple sources

---

# 📷 Visualizations Included

- Histograms
- Boxplots
- Correlation Heatmaps
- Comparison Charts

---

# 🚀 Future Improvements

Possible future improvements:

- Build Machine Learning model
- Customer segmentation
- Purchase prediction system
- Dashboard creation
- Deployment using Flask or Streamlit

---

# 👨‍💻 Author

**Sujeet Sarvaiya**

Data Science & AI/ML Student

---

# 📄 Conclusion

This project demonstrates a complete Data Analysis workflow starting from raw data collection to preprocessing and feature engineering. It helps understand customer purchase behavior and prepares high-quality data for predictive analytics and Machine Learning applications.

