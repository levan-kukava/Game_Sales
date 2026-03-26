# Video Game Sales Analysis (1980 - 2024)

A comprehensive data analysis project exploring global video game sales trends, platform performance, and genre distributions. This project utilizes Python for data engineering and Power BI for interactive data visualization.

## 📊 Project Overview
This repository contains a full pipeline for analyzing video game market data:
* **Data Cleaning:** Handling missing values and formatting dates/scores for over 10,000 records.
* **Exploratory Data Analysis (EDA):** Aggregating sales by region (North America, Japan, PAL, and Others).
* **Targeted Analysis:** Deep-dive into specific platforms (PlayStation 3) and genre popularity.
* **Dashboarding:** Interactive Power BI reports for business intelligence.

## 📁 Repository Structure
* **`index.ipynb`**: Jupyter Notebook containing Python scripts for data cleaning, filtering (specifically for PS3 data), and exporting results.
* **`Data/`**:
    * `Video_Games_Sales_(1980-2024)_Raw.csv`: The initial raw dataset.
    * `Cleaned_Data.csv`: The processed and structured dataset.
    * `Summery_Of_Total_Sales_Of_PS3_Games_By_Genre.xlsx`: Aggregated sales data exported for reporting.
* **`Data.pbix`**: Power BI Desktop file containing interactive dashboards and visualizations.
* **`Data.pdf`**: A static export of the final visual analysis and key performance indicators (KPIs).

## 🚀 Key Insights
* **Market Leaders:** Action and Shooter genres consistently dominate global sales, with titles like *Grand Theft Auto V* and *Call of Duty* setting historical records.
* **PS3 Performance:** On the PlayStation 3 platform, the "Action" genre leads with **191.66 million** units sold, followed closely by "Shooter" (**189.53M**) and "Sports" (**153.41M**).
* **Regional Trends:** Visualizations within the Power BI dashboard highlight significant differences in genre preference between the Japanese and North American markets.

## 🛠️ Technology Stack
* **Language:** Python (Pandas library)
* **Environment:** Jupyter Notebook
* **Visualization:** Power BI, Microsoft Excel
* **Data Source:** Video Game Sales Dataset (1980-2024)

## 📋 How to Run
1.  **Data Processing:** Open `index.ipynb` in a Jupyter environment to view the cleaning and aggregation logic.
2.  **Visualization:** Open `Data.pbix` in Power BI Desktop to explore the interactive charts.
3.  **Quick View:** Refer to `Data.pdf` for a summarized report of the findings.