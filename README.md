# 📱 Apple iPhone Sales Analysis using Python

An end-to-end data analysis project that explores Apple iPhone products listed on Flipkart. This project uses Python for data cleaning, exploratory data analysis (EDA), statistical analysis, and data visualization to uncover insights about pricing, discounts, ratings, and customer reviews.

---

## 📌 Project Overview

The objective of this project is to analyze Flipkart's Apple iPhone product listings and answer important business questions such as:

- Which iPhones have the highest ratings?
- Which iPhone has received the most customer reviews?
- How does price affect customer ratings?
- Do higher discounts lead to more customer engagement?
- Which are the least and most expensive iPhones available?

The analysis is performed using Python along with statistical methods and visualizations.

---

## 📂 Dataset

The dataset contains **62 Apple iPhone listings** collected from Flipkart.

### Features

- Product Name
- Brand
- Sale Price
- MRP
- Discount Percentage
- Number of Ratings
- Number of Reviews
- Star Rating
- RAM
- Product URL

---

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy

---

## 📊 Business Questions Answered

### 1. Top 10 Highest Rated iPhones
Identified the top-rated iPhone models available on Flipkart based on customer ratings.

---

### 2. Ratings of Highest Rated iPhones
Analyzed how many customers rated the highest-rated iPhones.

---

### 3. Most Reviewed iPhone
Found the iPhone with the highest number of customer reviews.

---

### 4. Relationship Between Sale Price and Ratings
Performed Pearson Correlation analysis to understand how sale price influences customer ratings.

**Result**

- Pearson Correlation: **-0.70**
- Strong negative relationship between sale price and number of ratings.

---

### 5. Relationship Between Discount Percentage and Ratings
Analyzed whether discounts increase customer engagement.

**Result**

- Pearson Correlation: **0.68**
- Higher discounts generally receive more customer ratings.

---

### 6. Least & Most Expensive iPhones
Compared the cheapest and most expensive iPhones along with their specifications.

| Category | Model | Sale Price |
|----------|-------|-----------:|
| Least Expensive | Apple iPhone SE (64 GB) | ₹29,999 |
| Most Expensive | Apple iPhone 12 Pro (512 GB) | ₹1,40,900 |

---

# 📈 Visualizations

## Top 10 Highest Rated iPhones

![Top Rated iPhones](top_rated_iphones.png)

---

## Sale Price vs Number of Ratings

![Sale Price vs Ratings](saleprice_vs_ratings.png)

---

## Discount Percentage vs Number of Ratings

![Discount vs Ratings](discount_vs_ratings.png)

---

## 📌 Key Insights

- iPhone 11 Pro Max variants achieved the highest customer rating (**4.7⭐**).
- Apple iPhone SE received the highest number of customer reviews.
- Premium-priced iPhones generally receive fewer ratings.
- Higher discounts are positively associated with customer engagement.
- Budget-friendly iPhones tend to attract significantly more buyers and reviews.

---

## 📁 Project Structure

```
Apple-iPhone-Sales-Analysis/
│
├── apple_products.csv
├── Apple Sales Python Project.ipynb
├── top_rated_iphones.png
├── saleprice_vs_ratings.png
├── discount_vs_ratings.png
├── README.md
```

---

## 🚀 How to Run

1. Clone the repository

```bash
git clone https://github.com/yourusername/Apple-iPhone-Sales-Analysis.git
```

2. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn scipy
```

3. Open the Jupyter Notebook

```bash
jupyter notebook
```

4. Run all cells to reproduce the analysis.

---

## 📚 Libraries Used

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from scipy.stats import pearsonr
```

---

## 🎯 Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Statistical Analysis
- Correlation Analysis
- Business Insight Generation
- Data Visualization
- Python Programming
- Customer Behavior Analysis

---

## ⭐ If you found this project helpful, consider giving it a Star!
