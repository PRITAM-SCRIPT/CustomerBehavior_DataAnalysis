Customer Shopping Behavior Analysis

1) Overview

This project focuses on analyzing customer shopping behavior using transactional data of 3,900 purchases across multiple product categories. The analysis was performed using Python, SQL, PostgreSQL/MySQL, and Power BI to uncover valuable business insights related to customer spending, product performance, subscriptions, discounts, and purchasing patterns. 

The project demonstrates:

* Data Cleaning & Preprocessing
* Exploratory Data Analysis (EDA)
* SQL-based Business Analysis
* Interactive Dashboard Development
* Business Insight Generation


2) Dataset Information

The dataset contains customer shopping transaction details with:

* Rows:3,900
* Columns:18

3) Key Features

* Customer Demographics:

  * Age
  * Gender
  * Location
  * Subscription Status

* Purchase Information:

  * Item Purchased
  * Category
  * Purchase Amount
  * Season
  * Color
  * Size

* Shopping Behavior:

  * Discount Applied
  * Promo Code Used
  * Previous Purchases
  * Frequency of Purchases
  * Review Rating
  * Shipping Type

4) Data Quality

* Missing values found in the `Review Rating` column
* Missing values handled using median imputation by category
* Column names standardized into snake_case format 



5) Tools & Technologies Used

| Tool/Technology    | Purpose                         |
| ------------------ | ------------------------------- |
| Python             | Data Cleaning & EDA             |
| Pandas             | Data Manipulation               |
| PostgreSQL / MySQL | SQL Queries & Business Analysis |
| Power BI           | Dashboard & Visualization       |
| Gamma              | Presentation Creation           |
| Jupyter Notebook   | Development Environment         |



6) Project Workflow

 1. Data Loading

* Imported dataset using Pandas
* Performed initial inspection using:

  * `df.info()`
  * `df.describe()`

 2. Data Cleaning

* Handled missing values
* Renamed columns into snake_case
* Removed redundant columns
* Checked data consistency

 3. Feature Engineering

Created additional useful features:

* `age_group`
* `purchase_frequency_days`

 4. Database Integration

* Connected Python with PostgreSQL/MySQL
* Loaded cleaned dataset into SQL database

 5. SQL Analysis

Performed multiple business-focused SQL queries including:

* Revenue by Gender
* High-Spending Discount Users
* Top Rated Products
* Shipping Type Comparison
* Subscriber vs Non-Subscriber Analysis
* Customer Segmentation
* Revenue by Age Group
* Top Products by Category 



7) Power BI Dashboard

An interactive Power BI dashboard was created to visualize key insights including:

* Total Customers
* Average Purchase Amount
* Average Review Rating
* Revenue by Category
* Sales by Category
* Revenue by Age Group
* Subscription Distribution

 Dashboard Features

* Interactive Filters
* Category-wise Analysis
* Gender-based Insights
* Subscription Insights
* Shipping Type Analysis 


8) Business Recommendations

* Improve subscription benefits to increase subscriber retention.
* Introduce loyalty reward programs for repeat buyers.
* Optimize discount strategies to maintain profitability.
* Promote highly rated products in marketing campaigns.
* Target high-revenue customer age groups with personalized campaigns. 

---

9) Project Structure

```bash
Customer-Shopping-Behavior-Analysis/
│
├── dataset/
├── notebooks/
├── sql_queries/
├── powerbi_dashboard/
├── reports/
├── presentation/
├── README.md
```

---

10) How to Run the Project

 1. Clone Repository

```bash
git clone <repository-link>
```

 2. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn sqlalchemy psycopg2
```

 3. Run Python Notebook

```bash
jupyter notebook
```

 4. Connect Database

* Configure PostgreSQL/MySQL connection
* Import cleaned dataset

 5. Run SQL Queries

Execute SQL scripts from the `sql_queries` folder.

 6. Open Power BI Dashboard

* Open `.pbix` file in Power BI Desktop
* Refresh dataset connection if required

---

 Future Improvements

* Add Machine Learning for customer prediction
* Deploy dashboard online
* Build automated ETL pipelines
* Integrate real-time analytics

---

 Author

Pritam Waghoskar
Data Analytics Project
