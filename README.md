# 🛒 Superstore Sales Analysis — Exploratory Data Analysis (EDA)

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-EDA-green?logo=pandas)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📌 Project Overview

This project performs a complete **Exploratory Data Analysis (EDA)** on the popular **Sample Superstore** retail dataset. The goal is to extract meaningful business insights from sales, profit, and customer data to help drive better decision-making.

---

## 🎯 Objectives

- Analyze **sales and profit trends** over multiple years
- Identify **best and worst performing** product categories and sub-categories
- Understand **regional performance** differences
- Study the **impact of discounts** on profitability
- Analyze **customer segment** behavior

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| Python 3.10 | Core programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| Jupyter Notebook | Development environment |

---

## 📂 Project Structure

```
superstore-sales-analysis/
│
├── Superstore_Sales_Analysis.ipynb   # Main analysis notebook
├── Sample - Superstore.csv           # Dataset (download from Kaggle)
├── README.md                         # Project documentation
│
└── charts/                           # Generated visualizations
    ├── yearly_trend.png
    ├── category_analysis.png
    ├── subcategory_profit.png
    ├── regional_analysis.png
    ├── discount_vs_profit.png
    ├── segment_analysis.png
    └── monthly_heatmap.png
```

---

## 📊 Key Analyses Performed

1. **Yearly Sales & Profit Trend** — Bar charts showing growth year-over-year
2. **Category-wise Analysis** — Technology vs Furniture vs Office Supplies
3. **Sub-Category Profit/Loss** — Identifying which products lose money
4. **Regional Performance** — Sales and profit across West, East, Central, South
5. **Discount vs Profit** — Scatter plot showing correlation
6. **Customer Segment Analysis** — Consumer, Corporate, Home Office
7. **Monthly Sales Heatmap** — Seasonal trends across years
8. **Top Customers & Loss-making Products** — SQL-style aggregation using Pandas

---

## 💡 Key Business Insights

- 📈 **Sales grew consistently** every year — Q4 (Oct–Dec) is the strongest quarter
- 💻 **Technology** is the most profitable category
- 🪑 **Tables and Bookcases** are loss-making sub-categories
- 🏷️ **Discounts above 40%** consistently result in losses — recommend capping at 30%
- 🌎 **West region** leads in both Sales and Profit
- 👔 **Corporate segment** delivers the best profit margin

---

## 🚀 How to Run This Project

### Option 1 — Google Colab (Recommended, No Installation Needed)
1. Open [Google Colab](https://colab.research.google.com/)
2. Click **File → Upload Notebook** and upload `Superstore_Sales_Analysis.ipynb`
3. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
4. Upload the CSV file to Colab using the files panel on the left
5. Click **Runtime → Run All**

### Option 2 — Local Jupyter Notebook
```bash
# Clone the repository
git clone https://github.com/yourusername/superstore-sales-analysis.git
cd superstore-sales-analysis

# Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# Launch Jupyter
jupyter notebook
```

---

## 📥 Dataset

- **Source:** [Kaggle — Sample Superstore Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- **Records:** 9,994 rows × 21 columns
- **Fields:** Order ID, Order Date, Ship Date, Customer Name, Segment, Region, Category, Sub-Category, Sales, Quantity, Discount, Profit

---

## 👤 Author

**Your Name**  
📧 yourname@email.com  
🔗 [LinkedIn](https://linkedin.com/in/yourprofile)  
💻 [GitHub](https://github.com/yourhandle)

---

## ⭐ If you found this project helpful, please give it a star!
