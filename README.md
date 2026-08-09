# 📊 Financial Trends Analysis

A Python-based **Financial Trends Analysis** project that analyzes revenue, expenses, profit, budget variance, and month-on-month growth using **Pandas, Matplotlib, and Seaborn**.

The project processes a financial dataset containing **36 records** from 2023 to 2025 and generates multiple visualizations and statistical insights to understand overall financial performance.

---

## 🚀 Project Overview

The objective of this project is to analyze financial performance over time and identify important business trends such as:

* Revenue growth and decline
* Expense patterns
* Profitability trends
* Budget performance
* Month-on-month revenue growth
* Correlation between revenue, expenses, and profit
* Best and worst performing months

The analysis also generates an Excel report containing the calculated financial metrics.

---

## 🛠️ Technologies Used

* **Python**
* **Pandas** – Data loading, cleaning, transformation, and analysis
* **Matplotlib** – Data visualization
* **Seaborn** – Statistical visualization
* **Microsoft Excel** – Dataset and final report

---

## 📂 Project Structure

```text
Financial-Trends/
│
├── financial_trends_dataset.xlsx
├── financial_analysis.py
├── Financial_Trend_Report.xlsx
└── README.md
```

---

## 📋 Dataset

The dataset contains **36 financial records** with the following columns:

| Column     | Description                        |
| ---------- | ---------------------------------- |
| `Month`    | Month of the financial record      |
| `Revenue`  | Revenue generated during the month |
| `Expenses` | Expenses incurred during the month |
| `Budget`   | Planned budget for the month       |

### Dataset Size

```text
Rows: 36
Columns: 4
Time Period: January 2023 – November 2025
```

---

## 🔄 Data Preparation

The following transformations were performed using Pandas:

### 1. Convert Month to DateTime

```python
df['Month'] = pd.to_datetime(df['Month'])
```

### 2. Calculate Profit

```python
df['Profit'] = df['Revenue'] - df['Expenses']
```

### 3. Calculate Budget Variance

```python
df['Variance'] = df['Revenue'] - df['Budget']
```

### 4. Calculate Revenue Growth

```python
df['Revenue Growth %'] = df['Revenue'].pct_change() * 100
```

---

## 📈 Analysis Performed

### 1. Revenue Trend

A line chart is used to analyze how revenue changes over time.

### 2. Expense Trend

The project visualizes monthly expenses to identify periods of high and low spending.

### 3. Profit Trend

Profit is calculated as:

```text
Profit = Revenue - Expenses
```

The resulting trend helps identify profitable and loss-making periods.

### 4. Revenue vs Expenses

Revenue and expenses are plotted together to compare financial inflows and outflows.

### 5. Financial Performance Area Chart

An area chart provides a visual overview of revenue and expenses over time.

### 6. Budget Variance Analysis

Budget variance is calculated using:

```text
Variance = Revenue - Budget
```

* Positive variance → Revenue exceeded the budget
* Negative variance → Revenue was below the budget

### 7. Month-on-Month Revenue Growth

The percentage change in revenue between consecutive records is calculated to identify growth and decline periods.

### 8. Correlation Analysis

A correlation matrix is created for:

* Revenue
* Expenses
* Profit

A Seaborn heatmap is used to visualize the relationships.

### 9. Best & Worst Performing Months

The project identifies the months with the highest and lowest profit using:

```python
df['Profit'].idxmax()
df['Profit'].idxmin()
```

---

# 📊 Key Results

## Financial Summary

| Metric                  |     Result |
| ----------------------- | ---------: |
| Total Records           |         36 |
| Average Revenue         | 118,151.81 |
| Average Expenses        |  87,227.14 |
| Average Profit          |  30,924.67 |
| Average Budget          | 121,758.42 |
| Maximum Profit          |    141,914 |
| Minimum Profit          |    -78,492 |
| Average Budget Variance |  -3,606.61 |

---

## 🏆 Best Performing Month

**October 2023**

```text
Profit: 141,914
```

October 2023 recorded the highest profit in the analyzed dataset.

---

## ⚠️ Worst Performing Month

**July 2025**

```text
Profit: -78,492
```

July 2025 recorded the lowest profit and resulted in a significant financial loss.

---

## 📈 Revenue Insights

The average monthly revenue was:

```text
118,151.81
```

The highest recorded revenue was:

```text
189,269
```

The lowest recorded revenue was:

```text
53,906
```

Revenue showed considerable month-to-month fluctuations, with some months experiencing significant increases and declines.

---

## 💰 Profit Insights

The average monthly profit was:

```text
30,924.67
```

However, profitability varied significantly across the dataset.

```text
Highest Profit: 141,914
Lowest Profit:  -78,492
```

This indicates that the business experienced both highly profitable and loss-making periods.

---

## 📊 Budget Performance

The average budget variance was:

```text
-3,606.61
```

A negative average variance indicates that, on average, revenue was slightly below the planned budget.

The maximum positive variance was:

```text
82,650
```

while the minimum variance was:

```text
-91,801
```

---

## 📉 Month-on-Month Growth

The analysis calculates revenue growth for every consecutive record.

Some significant growth periods included:

```text
+229.75%
+150.60%
+147.57%
+112.15%
```

The dataset also contains substantial revenue declines, indicating high volatility in monthly financial performance.

---

## 📊 Visualizations

The project generates the following charts:

1. 📈 Revenue Trend Over Time
2. 📉 Expense Trend Over Time
3. 💰 Profit Trend
4. ⚖️ Revenue vs Expenses
5. 📊 Financial Performance Area Chart
6. 📋 Budget Variance Analysis
7. 🔥 Revenue/Expense/Profit Correlation Matrix

These visualizations make it easier to identify trends, fluctuations, and potential financial risks.

---

## ▶️ How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Financial-Trends.git
```

### 2. Navigate to the Project

```bash
cd Financial-Trends
```

### 3. Install Required Libraries

```bash
pip install pandas matplotlib seaborn openpyxl
```

### 4. Run the Python Script

```bash
python financial_analysis.py
```

The program will:

* Load the Excel dataset
* Process the financial data
* Calculate profit and variance
* Generate visualizations
* Calculate revenue growth
* Perform correlation analysis
* Identify best and worst months
* Generate a final Excel report

---

## 📁 Output

After running the program, the following report is generated:

```text
Financial_Trend_Report.xlsx
```

The report contains the original dataset along with calculated columns such as:

* Profit
* Variance
* Revenue Growth %

---

## 💡 Business Insights

Based on the analysis:

* The business generated an average profit of approximately **30.9K per month**.
* Revenue and expenses showed significant fluctuations throughout the analyzed period.
* **October 2023** was the strongest month based on profit.
* **July 2025** was the weakest month and recorded a substantial loss.
* The average budget variance was slightly negative, indicating that revenue was below budget on average.
* Large month-on-month changes indicate that financial performance was relatively volatile.
* Monitoring expenses during low-revenue periods could help improve profitability.

---

## 🔮 Future Improvements

The project can be further enhanced by adding:

* Interactive dashboards using **Power BI**
* Interactive visualization using **Plotly**
* Financial forecasting using **Prophet or ARIMA**
* Automated monthly financial reports
* Profit margin analysis
* Year-over-year revenue comparison
* Expense category analysis
* KPI dashboard
* Streamlit web application
* Automated anomaly detection

---

## 🎯 Learning Outcomes

Through this project, the following skills were practiced:

* Python data analysis
* Pandas DataFrame manipulation
* Excel data processing
* Data cleaning and transformation
* Statistical analysis
* Data visualization
* Financial KPI analysis
* Correlation analysis
* Business insight generation
* Automated report generation

---

## 👨‍💻 Author

**Saksham Srivastava**

BCA Student | Data Analyst | Frontend Developer

---

## ⭐ Support

If you found this project useful, consider giving the repository a **⭐ Star** on GitHub.
