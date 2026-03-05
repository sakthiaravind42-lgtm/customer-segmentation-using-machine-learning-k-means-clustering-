A machine learning project that segments customers based on their behavioral and demographic data using K-Means Clustering. Includes a real-time interactive Streamlit app for predicting customer segments.
The goal of this project is to group customers into meaningful segments without any labeled data. By understanding these segments, businesses can personalize marketing, improve retention, and maximize revenue.
Features Used

Age
Annual Income
Total Spending (sum of purchases)
Number of Web Purchases
Number of Store Purchases
Number of Web Visits per Month
Recency (days since last purchase)


Tech Stack

Python
Scikit-learn (K-Means Clustering, preprocessing)
Pandas and NumPy (data manipulation)
Matplotlib (Elbow Method visualization)
Streamlit (interactive web app)
Joblib (model and scaler saving)
VS Code with Jupyter Notebook


Key Insights

Used the Elbow Method (WCSS) to find the optimal number of clusters by plotting K from 2 to 9
Applied feature scaling before clustering for accurate results
Saved the trained model and scaler using Joblib for instant predictions without retraining
