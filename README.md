📊 Student Performance Data Analysis — Pie Charts (Python)

This project analyzes a small sample of student performance data using Python, Pandas, and Matplotlib.
The main goal is to visualize categorical features such as gender distribution and lunch type distribution using Pie Charts.

📁 Project Overview

In this project, we:

Loaded the data using a Pandas 

Performed basic exploration

Visualized categorical columns using Pie Charts

This project demonstrates the fundamentals of Data Analysis, Visualization, and working with Jupyter Notebook.

🧠 What You’ll Learn

By completing this project, you will learn:


✔ How to plot Pie Charts using Matplotlib
✔ How to explore and analyze categorical data
✔ How to calculate value counts for visualization
✔ How to structure a small data analysis project
📦 Requirements

Make sure you have these Python libraries installed:

pip install pandas matplotlib

📝 Code Used in the Project
1. Import Libraries and Dataset
import pandas as pd
import matplotlib.pyplot as plt

df = pd.read_csv("C:\\Users\\Velocity\\Downloads\\StudentsPerformance.csv")

2. Pie Chart — Gender Distribution
gender_counts = df["gender"].value_counts()

plt.figure(figsize=(6,6))
plt.pie(gender_counts, labels=gender_counts.index, autopct='%1.1f%%', startangle=90)
plt.title("Gender Distribution")
plt.show()

3. Pie Chart — Lunch Type Distribution
lunch_counts = df["lunch"].value_counts()

plt.figure(figsize=(6,6))
plt.pie(lunch_counts, labels=lunch_counts.index, autopct='%1.1f%%', startangle=90)
plt.title("Lunch Type Distribution")
plt.show()

📈 Insights From the Charts
🔹 Gender Distribution

Majority of students in the sample are female.

Males represent a smaller portion of the dataset.

🔹 Lunch Type Distribution

Most students receive standard lunch.

Only one student has free/reduced lunch, indicating financial support.

✅ Conclusion

This project helps you understand:

Handling small datasets

Visualizing categorical data using Pie Charts

Gaining insights through simple yet effective visualizations

You can expand this project by adding:

✔ More charts (bar plots, histograms, box plots)
✔ Correlation analysis
✔ Score comparisons by gender or lunch type
