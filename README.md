# Predictive Analytics & Forecasting Dashboard 📊🔮

This project is the third installment in a series of advanced Business Intelligence solutions developed in **Power BI**. Moving beyond historical reporting, this assignment focuses on **predictive analytics and forecasting**, leveraging historical transactional data to project future trends, anticipate seasonality, and support proactive business decision-making.

## 👤 Author & Group Information
* **Name:** German Eduardo Meins Aguila
* **Student ID:** NF1028738
* **Group:** 5
*(Note: This project was developed as part of Assignment 3).*

---

## 📂 Project Structure

### Power BI & Visuals
* **`Group5_Assn3.pbix`**: The master Power BI Desktop file containing the complete data model, advanced time-series DAX measures, forecasting parameters, and the predictive report.
* **`Dashboard_predictive.png`**: A snapshot of the primary predictive analytics and forecasting view.

### Datasets (Star Schema Model)
The underlying architecture relies on a highly optimized **Star Schema**, which is particularly critical for accurate time-series analysis and forecasting:
* **Fact Table:** `FactOrders.csv` (Core historical transactional data: Sales, Quantity, Discount, Profit).
* **Dimension Tables:** * `DimDate.csv` (Continuous time intelligence bridging - essential for trend projections).
  * `DimCustomer.csv` (Customer segments and geography).
  * `DimProduct.csv` (Product categories and sub-categories).
  * `DimRegion.csv` (Regional mappings).

---

## 🚀 Key Dashboards & Features

### 1. Predictive Analytics Dashboard
This dashboard shifts the analytical focus from descriptive (what happened) to predictive (what is likely to happen).
* **Sales & Profit Forecasting:** Utilizes Power BI's built-in forecasting algorithms to project future revenue and profit margins based on historical seasonality and trends.
* **Trend Analysis:** Identifies growth trajectories across specific product categories and regional markets.
* **Strategic Planning:** Equips stakeholders and leadership with forward-looking insights necessary for inventory management, resource allocation, and target setting.

![Predictive Dashboard](Dashboard/Dashboard_predictive.png)
---

## 📋 Requirements & Setup

To explore the predictive models and interactive features:

1. Download and install the latest version of [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Free).
2. Clone this repository to your local machine:
   ```bash
   git clone <your-gitlab-repository-url>