# 📊 Sales Data Analysis Project

## 📌 Overview
This project performs **Exploratory Data Analysis (EDA)** on a sales dataset to uncover trends, patterns, and business insights.  
The analysis includes **data cleaning, visualization, and aggregation** to support decision-making.

---

## 📁 Dataset
- **File used:** `sales_data_sample.csv`  
- **Contains information about:**
  - Sales transactions  
  - Product lines  
  - Customers  
  - Countries  
  - Deal sizes  
  - Time (Year, Month)  

---

## ⚙️ Technologies Used
- **Python 🐍**
- **Pandas** – Data manipulation  
- **NumPy** – Numerical operations  
- **Matplotlib & Seaborn** – Data visualization  
- **Power BI** – Interactive dashboard & reporting  

---

## 🔍 Steps Performed

### 1. Data Loading
- Imported dataset using Pandas  
- Previewed data using `.head()`, `.info()`, `.shape()`  

### 2. Data Cleaning
- Removed unnecessary columns:  
  - `ADDRESSLINE2`, `STATE`, `TERRITORY`  
- Handled missing values:  
  - Dropped rows with missing `POSTALCODE`  
- Converted `SALES` column to integer format  

### 3. Exploratory Data Analysis (EDA)
#### 📊 Statistical Analysis
- Mean, median, and mode of sales calculated  
- Distribution visualized using:  
  - Histogram  
  - Boxplot  

#### 📉 Raw vs Aggregated Visualization
- Raw plots (year/month vs sales) were misleading  
- Aggregated data using `groupby()` provided meaningful insights  

#### 📈 Key Visualizations
- Sales distribution (Histogram & Boxplot)  
- Sales by Product Line  
- Sales by Year  
- Sales by Month  
- Top 10 Countries by Sales  
- Sales by Deal Size (Pie Chart)  
- Top Customers  

---

## 📊 Key Insights & Findings

### 🧾 Sales Distribution
- Sales data is **right-skewed**, indicating a few high-value transactions  
- Presence of **outliers** in sales values  

### 📦 Product Performance
- Certain product lines contribute significantly more revenue  
- Indicates **high-performing product categories**  

### 📅 Time-Based Trends
- Sales vary across years and months  
- Some months show **seasonal peaks** in sales  

### 🌍 Geographic Insights
- A few countries dominate total sales  
- Suggests **market concentration** in specific regions  

### 💰 Deal Size Analysis
- Majority of revenue comes from specific deal sizes  
- Helps identify **most profitable deal segments**  

### 👥 Customer Insights
- Top customers contribute a large portion of total revenue  
- Indicates **customer concentration risk**  

---

## 📊 Power BI Dashboard

An interactive **Power BI dashboard** has been created to complement the Python-based analysis.  
It provides:
- 📈 Dynamic charts and filters for exploring sales trends  
- 🌍 Geographic maps to visualize country-level performance  
- 🧑‍🤝‍🧑 Customer-level insights with drill-down capability  
- 📅 Time-based slicers for seasonal trend analysis  

👉 This dashboard makes the insights more **accessible and actionable** for business stakeholders.

---

## 📸 Dashboard Screenshots

### Sales Overview
![Sales Dashboard]("C:\Users\nishc\OneDrive\Pictures\Screenshots\Screenshot 2026-04-04 004215.png")

### Country-Level Sales
![Country Sales Visualization](iTurn0image61)

### Product Line Performance
![Product Line Chart](iTurn0image33)

---

## 🚀 Conclusion
The analysis reveals that sales are not evenly distributed across products, regions, or customers.  
A small number of:
- Product lines  
- Countries  
- Customers  

contribute significantly to overall revenue.

**Key takeaways:**
- 📌 Focus on high-performing product lines to maximize profit  
- 📌 Expand in top-performing countries for growth opportunities  
- 📌 Reduce dependency on a few major customers  
- 📌 Leverage seasonal trends for better sales planning  

👉 Aggregated analysis (`groupby`) proved far more effective than raw data visualization in deriving meaningful business insights.

---

## ▶️ How to Run
```bash
pip install pandas numpy matplotlib seaborn
jupyter notebook sales_analysis.ipynb