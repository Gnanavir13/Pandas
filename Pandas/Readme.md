# 📦 E-Commerce Data Analysis Project
Online Retail Dataset – Comprehensive Pandas Analysis

This project performs a complete end-to-end analysis of the Online Retail Dataset using Pandas and NumPy.
The workflow covers data exploration, cleaning, feature engineering, filtering, grouping, time-series analysis, customer and product insights, advanced transformations, NumPy operations, and exporting reports.

## 📊 Dataset Information

Dataset: Online Retail Dataset
Contains: Invoice details, product descriptions, quantities, prices, dates, and customer IDs.

## 🎯 Project Structure

The project is divided into 130 tasks across multiple modules (PART A → PART S), each addressing a specific aspect of data analysis.

## 🚀 Getting Started

### Prerequisites

```bash
Python 3.6+
Jupyter Notebook or JupyterLab
NumPy library
```

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Gnanavir13/numpy-student-marks-management.git
cd numpy-student-marks-management
```

2. Install dependencies:
```bash
pip install numpy jupyter
```

### Running the Notebook

**Option 1: Jupyter Notebook**
```bash
jupyter notebook student_marks_system.ipynb
```

**Option 2: JupyterLab**
```bash
jupyter lab student_marks_system.ipynb
```

**Option 3: Google Colab**
1. Upload the `.ipynb` file to Google Drive
2. Open with Google Colab
3. Run all cells (Runtime → Run all)

**Option 4: VS Code**
1. Install Python and Jupyter extensions
2. Open the `.ipynb` file
3. Select Python kernel and run cells

### 🧩 PART A: Initial Data Exploration

Includes operations such as:
Loading the dataset
Viewing first/last 15 rows
Random sampling
Understanding shape, dtypes, and column names
Generating statistical summaries

# Key functions: head(), tail(), info(), sample(), describe()

# 🧹 PART B: Data Quality Assessment

Tasks analyze the dataset for potential issues:

Missing values in each column

Missing CustomerID counts

Duplicate rows

Invalid Quantity/UnitPrice values

Cancelled invoices (InvoiceNo starting with "C")

Leading/trailing spaces in Description

Tools used: .isnull(), .duplicated(), boolean filtering, .str.startswith(), .str.strip()

# 🧼 PART C: Data Cleaning

Includes all essential cleaning steps:

Removing missing CustomerID rows

Filling missing product names

Dropping duplicates

Removing invalid Quantity and UnitPrice entries

Removing cancelled invoices

Renaming Description → ProductName

Fixing date/time type

Converting CustomerID to integer

Resetting index after cleaning

# 🏗️ PART D: Feature Creation

New derived columns include:

TotalPrice

Year, Month, Day, Hour

DayOfWeek

Quarter

RevenueCategory (Low/Medium/High)

OrderSize (Small/Medium/Large)

NameLength (length of ProductName)

Tools: .dt, np.where(), pd.cut(), .apply()

# 🔤 PART E: Text Data Processing

Covers string manipulation tasks:

Uppercasing product names

Removing extra spaces

Finding names containing “BAG”

Identifying products starting with “WHITE”

Identifying products ending with “HOLDER”

Replacing country names ("United Kingdom" → "UK", "EIRE" → "Ireland")

Tools: .str.upper(), .str.contains(), .replace(), .str.startswith(), .str.endswith()

# 🔍 PART F: Data Selection and Filtering

Includes:

Selecting specific columns

Country-specific filtering (e.g., Germany, France)

Range-based filtering for Quantity/UnitPrice

Weekend transactions

Top/Bottom N selections

Percentile-based selections (95th percentile)

Tools: boolean conditions, .nlargest(), .nsmallest(), .quantile()

# 🔃 PART G: Sorting

Sorting operations include:

Sorting by InvoiceDate

Sorting by TotalPrice

Multi-column sorting (Country ascending, TotalPrice descending)

# 📈 PART H: Aggregations & Summary Statistics

Covers:

Total revenue

Average transaction value

Maximum/minimum transaction

Unique customers/products/countries

Average quantity per transaction

Most frequent product

Functions: groupby(), .agg(), .nunique()

# 🌍 PART I: Country-wise Analysis

Includes:

Total revenue by country

Top 10 countries

Transaction counts

Average transaction value

Total quantity sold

Country with most unique customers

# 🕒 PART J: Time-based Analysis

Time-oriented insights include:

Monthly revenue

Highest-revenue month

Quarterly revenue

Day-of-week transactions

Highest weekday average revenue

Hourly revenue patterns

Comparison of 2010 vs 2011

Month-over-month growth

Tools: .dt, groupby(), .pct_change()

# 🧑‍🤝‍🧑 PART K: Customer Analysis

Includes customer-level metrics:

Total spending

Top 20 spenders

Transactions per customer

Average order value

One-time purchasers

High-value customers (>£10,000)

Average days between purchases

Tools: .diff(), .rank(), groupby()

# 📦 PART L: Product Analysis

Product-level insights include:

Top 20 products by revenue

Top 20 by quantity sold

Average price per product

Products sold in more than 10 countries

Most expensive & cheapest products

# 🧮 PART M: Advanced Grouping 

Multi-level grouping tasks:

Revenue by Country × Year

Average value by Country × Quarter

Transaction count by Country × Month

Revenue by DayOfWeek × Hour

Aggregated statistics per country

# 📊 PART N: Summary Reports

Pivot tables created:

Monthly sales per country

Country × Quarter average quantity

Country × RevenueCategory transaction count

Tool: pivot_table()

# 🔁 PART O: Data Transformation

Transformations include:

Percentage of monthly revenue

Customer ranking by spending

Cumulative revenue over time

Tools: .transform(), .rank(), .cumsum()

# 🔗 PART P: Combining Analysis

Covers dataset merging and splitting:

Splitting into 2010/2011 data

Concatenating vertically

Splitting UK vs Non-UK data

Concatenating horizontally

# 🧾 PART Q: External Data Integration

Two additional datasets created:

Customer Information Dataset

Includes: CustomerID, CustomerName, MembershipLevel, JoinDate

Product Category Dataset

Includes: StockCode, Category (Home, Gift, Kitchen, etc.)

Merged to analyze:

Revenue by membership level

Popular product categories by country

Tool: merge()

# 🔢 PART R: NumPy Operations

NumPy-based tasks include:

Extracting arrays

Element-wise multiplication

Random ID generation

Linspace values

Zero matrices

Filtering

Percentiles

Correlation matrix

Normalization

Splitting arrays

Tools: np.array, np.where, np.percentile, np.array_split

# 📤 PART S: Export & Documentation

Export operations include:

Saving dataset as CSV

Saving dataset as Excel

Creating multi-sheet Excel report:

Cleaned Data

Country Summary

Monthly Trends

Top 50 Customers

Exporting pivot table

Creating insights summary text file

Tools:
to_csv(), to_excel(), ExcelWriter, open()

# 📝 Overall Summary

This project demonstrates:

Full data cleaning workflow

Feature engineering techniques

Real-world retail analytics

Deep customer and product insights

Time-series analysis

Advanced Pandas & NumPy usage

Reporting and export automation

## 🎓 How to Use This Notebook

1. **Sequential Learning**: Run cells in order from top to bottom
2. **Interactive Exploration**: Modify values and re-run cells to see different results
3. **Experimentation**: Add new cells to test your own NumPy operations
4. **Documentation**: Each section is well-documented with explanations
5. **Practice**: Try changing student names, marks, or adding more subjects


### How to Contribute
1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👨‍💻 Author

Gnanavi R
- GitHub: [Gnanavir13](https://github.com/Gnanavir13)
- LinkedIn:(www.linkedin.com/in/gnanavi-gowda-82ba97227 )
- Email:gnanavir68@gmail.com

# 🙏 Acknowledgments

Pandas documentation and community

NumPy community for foundational numerical tools

Jupyter Project for the interactive development environment

Open-source contributors who make data analysis tools accessible

Educational resources on data cleaning, EDA, and retail analytics

# 📚 Additional Resources

Pandas Official Documentation

NumPy Official Documentation

Jupyter Notebook Documentation

Python Data Science Handbook

Real Python – Pandas Tutorials

Kaggle: Pandas Course

Matplotlib Documentation

# 🐛 Troubleshooting
Import Issues

Verify Pandas installation:

pip install pandas


Upgrade NumPy and Pandas:

pip install --upgrade numpy pandas


Check Python version compatibility (Python 3.7+ recommended)

Kernel or Notebook Issues

Restart the kernel:
Kernel → Restart & Clear Output

If notebook freezes, interrupt execution:
Kernel → Interrupt

For persistent issues, install Jupyter again:

pip install --upgrade jupyter

File Loading Issues

Ensure correct file path for CSV or Excel

Use absolute paths if running from a different working directory

Check encoding issues using:

df = pd.read_csv('file.csv', encoding='latin1')

Performance Issues

Use .info() to inspect memory usage

Convert columns to optimized dtypes (e.g., category)

Use chunking for large CSV files:

pd.read_csv('file.csv', chunksize=50000)


# ⭐ If this project is helpful, consider starring the repository!

📧 Questions or suggestions? Open an issue or connect through GitHub Discussions.