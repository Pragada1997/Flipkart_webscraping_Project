📱 Flipkart Mobile Phone Data Analysis using Web Scraping and Machine Learning
📌 Project Overview

This project demonstrates an end-to-end Data Science workflow by collecting mobile phone data from Flipkart through web scraping and performing data preprocessing, exploratory data analysis (EDA), feature engineering, and machine learning preprocessing.

The project focuses on mobile phones priced under ₹50,000 and analyzes customer ratings, reviews, and pricing trends. The processed dataset is then prepared for machine learning using One-Hot Encoding, Feature Scaling, and Train-Test Split techniques.

🎯 Objectives
Scrape at least 500 mobile phone records from Flipkart
Extract:
Mobile Name
Price
Rating
Description
Reviews
Store the data in a Pandas DataFrame
Export the cleaned data into a CSV file
Perform data cleaning and preprocessing
Visualize ratings and review trends
Perform price-based analysis
Apply price bucketing using pd.cut()
Encode categorical variables using One-Hot Encoding
Scale numerical features
Prepare the dataset for machine learning using Train-Test Split

📂 Dataset Information

Source: Flipkart

Dataset Size:

Total Records: 552
Total Columns: 5
Dataset Columns
Column Name	Description
Mobile_names	Mobile Phone Name
Mobile_price	Selling Price
Mobile_Ratings	Product Rating
Mobile_Description	Product Features
Mobile_Reviews	Customer Reviews Count

🛠️ Technologies Used
Programming Language
Python
Libraries
Requests
BeautifulSoup (bs4)
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn

🔍 Project Workflow

1. Web Scraping
Scraped mobile phone data from Flipkart
Collected more than 500+ records
Stored extracted information in a structured DataFrame
2. Data Cleaning
Checked for missing values
Removed special characters
Converted data types:
Price → Integer
Rating → Float
Reviews → Integer
3. Exploratory Data Analysis (EDA)
Identified highest-rated mobile phones
Analyzed products with maximum reviews
Studied relationships between price and ratings
Visualized customer rating trends
4. Feature Engineering
Created price categories using pd.cut()
Applied One-Hot Encoding to categorical features
Performed Feature Scaling using StandardScaler
5. Machine Learning Preprocessing
Train-Test Split:
Training Data: 80%
Testing Data: 20%

Dataset Shapes:

X_train: (441, 5)
X_test: (111, 5)
y_train: (441,)
y_test: (111,)

📊 Key Findings
Total mobile records collected: 552
Highest mobile rating: 4.6
Maximum reviews: 9,248 reviews
Most products belong to the Affordable Price category.
Model R² Score: 0.8066

🤖 Model Performance

The Linear Regression model achieved an R² Score of 0.8066, indicating that approximately 80.66% of the variance in the target variable is explained by the model.

This demonstrates good predictive performance and shows that the selected features significantly contribute to the prediction.

🚀 Future Enhancements
Build mobile rating prediction models
Perform sentiment analysis on customer reviews
Develop recommendation systems
Create an interactive dashboard using Streamlit
Automate web scraping using scheduling tools


📌 Conclusion

This project successfully demonstrates the complete Data Science pipeline from web scraping to machine learning preprocessing. The model achieved an R² score of 0.8066, indicating strong predictive capability and making it a reliable solution for analyzing mobile phone trends on Flipkart.
