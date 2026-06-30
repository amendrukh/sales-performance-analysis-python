# Sales Performance Analysis with Python

## Project Overview

This project analyzes sales data for a company operating in the global market and selling products through both offline stores and online channels.

The dataset consists of three tables:

* `events.csv` — sales transactions over several years
* `products.csv` — product categories and product codes
* `countries.csv` — countries, regions and country codes

The main goal of the project is to clean the data, analyze sales performance, and identify valuable business insights.

## Project Stages

### 1. Data Overview

At this stage, I explored the structure of the dataset, reviewed the columns, and described their meaning.
I also identified the key fields used to connect the three tables into one analytical dataset.

### 2. Data Cleaning

The data cleaning stage included:

* checking missing values in each table;
* analyzing the share and possible reasons for missing data;
* handling missing values by filling or removing them where appropriate;
* checking and correcting data types;
* identifying and removing duplicates;
* cleaning text values from extra spaces, inconsistent letter cases, or similar symbols;
* detecting anomalies and analyzing possible reasons for them.

### 3. Data Analysis and Visualization

After cleaning the data, I joined the three tables into one dataframe and prepared it for analysis.

The analysis focused on key business metrics, such as:

* total number of orders;
* total revenue;
* total cost;
* total profit;
* number of countries covered;
* product performance;
* sales channel performance.

The project includes sales analysis by:

* product categories;
* countries and regions;
* online and offline sales channels.

I also analyzed the time between order date and shipping date by product category, country and region.

Additional analysis was performed to understand whether profit depends on shipping time.
The project also explores sales trends over time by product category, country and region, as well as sales patterns by day of the week.

### 4. Reporting

The final report was prepared in a Jupyter Notebook / Google Colab format and includes code, charts, explanations and business conclusions.

## Tools Used

* Python
* Pandas
* NumPy
* Matplotlib / Seaborn
* Jupyter Notebook / Google Colab

## Result

The analysis helps understand sales performance across products, countries, regions and sales channels.
It also highlights trends, profitable segments, delivery patterns and potential areas for business improvement.

