
<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/d41368e5-9ce9-4a47-bb2b-f97e57ebdfb1" />

# 📱 Mobile Phone Data Analysis Using Web Scraping and Machine Learning

An end-to-end Data Science project that demonstrates **web scraping, data cleaning, exploratory data analysis (EDA), feature engineering, and machine learning** to analyze mobile phone data collected from Flipkart. The project extracts product information, prepares the data for analysis, and builds a Linear Regression model to predict mobile phone prices. :contentReference[oaicite:0]{index=0}

---

## 📖 Project Overview

This project showcases the complete data science workflow by collecting mobile phone data from Flipkart using web scraping techniques. The extracted data was cleaned, transformed, and analyzed to uncover pricing patterns, customer rating trends, and review insights. Finally, a Linear Regression model was developed to predict mobile phone prices based on the available features. :contentReference[oaicite:1]{index=1}

---

## 🎯 Problem Statement

Build a machine learning-ready dataset by scraping mobile phone information from an e-commerce platform and analyze the data to generate business insights and predictive models. :contentReference[oaicite:2]{index=2}

---

## 🚀 Project Objectives

- Scrape **500+ mobile phone records** from Flipkart.
- Extract product details including:
  - Mobile Name
  - Price
  - Rating
  - Customer Reviews
  - Product Description
- Store the scraped data in CSV format.
- Perform data cleaning and preprocessing.
- Conduct Exploratory Data Analysis (EDA).
- Analyze pricing and customer review patterns.
- Apply Feature Engineering techniques.
- Train and evaluate a Machine Learning model. :contentReference[oaicite:3]{index=3}

---

## 📂 Dataset

**Source:** Flipkart

### Dataset Features

| Feature | Description |
|---------|-------------|
| Mobile Name | Smartphone Name |
| Price | Selling Price |
| Rating | Customer Rating |
| Reviews | Number of Customer Reviews |
| Description | Product Specifications |

**Total Records:** **552**  
**Total Columns:** **5** :contentReference[oaicite:4]{index=4}

---

## 🛠️ Technologies Used

### Programming Language
- Python

### Libraries
- Requests
- BeautifulSoup (bs4)
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

### Development Environment
- Jupyter Notebook :contentReference[oaicite:5]{index=5}

---

## 📊 Project Workflow

### 1️⃣ Web Scraping

- Collected mobile phone data from Flipkart using **Requests** and **BeautifulSoup**.
- Extracted product titles, prices, ratings, reviews, and descriptions.
- Stored the extracted data in a structured Pandas DataFrame. :contentReference[oaicite:6]{index=6}

---

### 2️⃣ Data Cleaning

Performed multiple preprocessing steps:

- Checked for missing values
- Removed unwanted symbols from price and review columns
- Converted data into appropriate data types
- Validated dataset quality

Example:

```
₹49,999 → 49999
4.3 out of 5 → 4.3
864 Ratings & 77 Reviews → 77
```

:contentReference[oaicite:7]{index=7}

---

### 3️⃣ Exploratory Data Analysis (EDA)

Performed data visualization and statistical analysis to identify:

- Highest-rated mobile phones
- Products with the maximum reviews
- Price vs Rating relationship
- Customer engagement trends

Key Insights:

- Collected data for **552 smartphones**
- Highest customer rating observed: **4.6**
- Maximum customer reviews: **9,248** :contentReference[oaicite:8]{index=8}

---

### 4️⃣ Feature Engineering

Applied preprocessing techniques including:

- Price Bucketing using `pd.cut()`
- One-Hot Encoding
- Feature Scaling
- Train-Test Split (80:20)

These steps prepared the dataset for machine learning algorithms. :contentReference[oaicite:9]{index=9}

---

### 5️⃣ Machine Learning

Built a **Linear Regression** model using Scikit-learn to predict mobile phone prices.

#### Model Evaluation

| Metric | Value |
|---------|-------|
| R² Score | **0.8066** |

The model explains approximately **80.66%** of the variance in the target variable, demonstrating good predictive performance. :contentReference[oaicite:10]{index=10}

---

## 📈 Key Findings

- Successfully scraped **552** mobile phone records from Flipkart.
- Cleaned and transformed raw web data into a structured dataset.
- Performed exploratory data analysis to identify pricing and customer behavior trends.
- Implemented feature engineering using price bucketing and One-Hot Encoding.
- Applied feature scaling and train-test split for model preparation.
- Developed a Linear Regression model achieving an **R² Score of 0.8066**.
- Prepared the dataset for future machine learning applications. :contentReference[oaicite:11]{index=11}

---

## 📁 Project Structure

```
Mobile-Phone-Web-Scraping/
│
├── Dataset/
├── notebooks/
├── images/
├── outputs/
├── Mobile_Data_Analysis.ipynb
├── requirements.txt
├── README.md
└── LICENSE
```

---

## 🔮 Future Enhancements

- Perform Sentiment Analysis on customer reviews.
- Build Product Recommendation Systems.
- Compare multiple regression algorithms (Random Forest, XGBoost, etc.).
- Deploy the project using **Streamlit** or **Flask**.
- Automate web scraping using scheduling tools. :contentReference[oaicite:12]{index=12}

---

## 👨‍💻 Author

**Pragada Ramesh**

📧 Email: pragadaramesh.analyst@gmail.com

💼 LinkedIn: https://www.linkedin.com/in/pragada-ramesh-7b55a21b3

💻 GitHub: https://github.com/Pragada1997

---

## ⭐ Support

If you found this project useful, consider **starring ⭐ this repository**. It helps others discover the project and motivates further development.

---

### 📌 Skills Demonstrated

- Web Scraping
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Data Visualization
- Machine Learning
- Linear Regression
- Model Evaluation
- Python Programming
- Pandas
- NumPy
- BeautifulSoup
- Scikit-learn


The ML project is based on selenium python library to fetch the data from the browser and getting insights from that.