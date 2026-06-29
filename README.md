# 📊 Titanic Data Visualization with Matplotlib & Seaborn

## Project Overview

This project focuses on **exploratory data visualization** using **Matplotlib** and **Seaborn** to analyze the Titanic dataset. The goal is to transform raw numerical and categorical data into clear, meaningful visualizations that help uncover patterns, trends, relationships, and potential outliers.

The notebook demonstrates how to choose the appropriate chart type for different kinds of data and how to present findings effectively through well-labeled, easy-to-read visualizations.

---

## Dataset

**Dataset:** Titanic Passenger Dataset

The dataset contains demographic and travel information for passengers aboard the RMS Titanic, including:

* Passenger ID
* Survival Status
* Passenger Class
* Name
* Gender
* Age
* Fare
* Cabin
* Port of Embarkation
* Family Information

**Dataset Source:**

https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv

---

## Project Objectives

The objectives of this project are to:

* Explore numerical and categorical data through visualization.
* Understand when to use different chart types.
* Create professional, readable plots using Matplotlib and Seaborn.
* Identify patterns, distributions, correlations, and outliers.
* Practice data storytelling by interpreting each visualization in plain English.

---

## Technologies Used

* Python 3
* Pandas
* Matplotlib
* Seaborn
* Jupyter Notebook / Google Colab

---

## Visualizations Created

### 📈 1. Histogram – Passenger Age Distribution

A histogram was used to visualize how passenger ages are distributed across the dataset.

**Insights:**

* Most passengers were between 20 and 40 years old.
* Children and elderly passengers represented a smaller portion of the dataset.
* The distribution is slightly right-skewed.

---

### 📊 2. Bar Chart – Average Fare by Passenger Class

A bar chart compares the average fare paid by passengers in each ticket class.

**Insights:**

* First-class passengers paid the highest average fares.
* Third-class passengers paid the lowest fares.
* Ticket prices varied significantly across passenger classes.

---

### 📦 3. Boxplot – Fare Distribution

A boxplot summarizes the distribution of passenger fares and highlights potential outliers.

**Insights:**

* Most fares are concentrated in the lower range.
* Several high-priced tickets appear as outliers.
* The fare distribution is positively skewed.

---

### 🔥 4. Correlation Heatmap

A correlation heatmap visualizes relationships among all numerical features in the dataset.

**Insights:**

* Highlights positive and negative correlations.
* Helps identify variables that move together.
* Useful for feature selection and exploratory analysis.

---

### 📉 5. Line Plot – Average Fare by Passenger Age

A line plot illustrates how the average fare changes across passenger ages.

**Insights:**

* Average fares fluctuate across age groups.
* No strong linear relationship exists between age and fare.
* Provides a clear view of overall trends.

---

## Skills Demonstrated

This project demonstrates practical experience with:

* Exploratory Data Analysis (EDA)
* Data Visualization
* Matplotlib
* Seaborn
* Histogram Creation
* Bar Charts
* Boxplots
* Heatmaps
* Line Charts
* Correlation Analysis
* Data Interpretation
* Data Storytelling

---

## Key Python Libraries

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
``

## Conclusion

This project demonstrates the importance of visual analytics in data science. Using Matplotlib and Seaborn, raw Titanic passenger data was transformed into informative visualizations that reveal key insights about age distribution, ticket fares, passenger classes, and relationships among numerical variables. The project emphasizes not only creating charts but also interpreting them effectively to support data-driven decision-making.

---

## Author

**Mehreen Fatima**
