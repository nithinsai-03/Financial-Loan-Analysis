# Loan-Analysis
A data analysis project on a US bank’s financial loan dataset (38K+ records, 24 columns) using Python, Pandas, and Matplotlib. Computed key KPIs such as total funded amount, amount received, and DTI, and visualized lending trends, borrower behavior, and loan performance through insightful charts.



# 💼 Financial Loan Data Analysis (Python)

## 🧠 Project Overview
This project focuses on analyzing a **Financial Loan Dataset** containing over **38,000 records and 24 columns** from a US-based bank.  
The main goal is to derive actionable insights into **loan performance, borrower behavior, and lending trends** using **Python** for data cleaning, KPI computation, and visualization.

---

## 🎯 Objectives
- Analyze and visualize **key performance indicators (KPIs)** related to lending and repayment activity.  
- Understand borrower characteristics such as employment length, home ownership, and loan purpose.  
- Identify **good vs bad loans** to assess loan portfolio health.  
- Present findings through interactive and visually rich dashboards using Matplotlib and Seaborn.

---

## 📊 Key KPIs Computed
| KPI | Description |
|------|-------------|
| **Total Loan Applications** | Number of total loan applications received |
| **Month-to-Date (MTD) Loan Applications** | Loan applications received during the current month |
| **Total Funded Amount** | Total funds disbursed as loans |
| **MTD Funded Amount** | Funds disbursed in the current month |
| **Total Amount Received** | Total repayments collected from borrowers |
| **MTD Amount Received** | Repayments collected in the current month |
| **Average Interest Rate** | Average interest rate across all loans |
| **Average Debt-to-Income (DTI)** | Average borrower debt-to-income ratio |

---

## 🟢 Good Loan vs 🔴 Bad Loan Analysis
| Category | Metrics Evaluated |
|---------------|-------------------|
| **Good Loan** | % of total applications, funded amount, and amount received |
| **Bad Loan**  | % of total applications, funded amount, and amount received |

This classification provides insights into loan quality and borrower reliability.

---

## 📈 Visualizations
Visualizations were created using **Matplotlib** to better understand patterns in the data.

| Chart Type | Description |
|-------------|-------------|
| 📅 **Monthly Trend (Line/Area Chart)** | Loan funding and repayment trends over time |
| 👔 **Employment Length (Bar Chart)** | Lending metrics across borrower employment lengths |
| 💳 **Loan Purpose Breakdown (Horizontal Bar Chart)** | Loan disbursement by purpose |
| 🏠 **Total funded amount (Pie chart)** | relationship between loan term analysis and total fund |

---

## ⚙️ Tools & Libraries Used
- **Python 3**
- **pandas** → Data cleaning, transformation, and KPI calculation  
- **matplotlib** → Visualizations and trend analysis  
- **seaborn** → Enhanced plots and visual styling  
- **numpy** → Numerical computations  

---

## 📂 Dataset Details
- **Total Rows:** ~38,000  
- **Total Columns:** 24  
- **Key Fields:**  
  `id`, `loan_amount`, `funded_amount`, `total_payment`, `int_rate`,  
  `dti`, `term`, `emp_length`, `purpose`, `state`, `issue_date`, `loan_status`, `home_ownership`

---

## 🧮 Sample Insights
- Loan funding and repayments **peak in Q4**, showing strong seasonality.  
- Borrowers with **10+ years of employment** tend to receive higher loan amounts.  
- **Debt consolidation** is the most common loan purpose.  
- Borrowers with **high DTI** and **shorter job tenure** are more likely to default.  

---

## 🏁 Outcome
- Built an **end-to-end financial analytics dashboard** using Python.  
- Delivered **data-driven insights** on lending performance and borrower patterns.  
- Enhanced expertise in **data wrangling, KPI design, and visualization storytelling**.

---

## 🚀 How to Run the Project
```bash
# Clone the repository
git clone https://github.com/yourusername/financial-loan-analysis.git

# Navigate into the project directory
cd financial-loan-analysis

# Install required libraries
pip install -r req.txt

# Run the Jupyter Notebook or Python script
jupyter notebook financial_loan_analysis.ipynb
