# 📱 Smartphone Market Analysis | Flipkart Web Scraping & EDA

## 📌 Project Overview

This project focuses on analyzing the smartphone market by collecting product information from Flipkart using Python Web Scraping and performing Exploratory Data Analysis (EDA).

The project involves extracting smartphone details, cleaning raw data, analyzing pricing patterns, comparing brands, and identifying relationships between smartphone specifications and prices.

The main objective is to transform raw e-commerce data into meaningful business insights that help buyers make informed purchasing decisions and help sellers understand market trends.

This project was completed as part of the Data Analytics learning journey at Innomatics Research Labs.

## 🎯 Business Problem Statement

Online shopping platforms contain numerous smartphone listings with different brands, prices, ratings, discounts, and specifications.

Comparing these products manually is difficult for customers and makes it challenging for sellers to understand market trends.

This project aims to answer the following business questions:

- Which smartphone brand has the highest number of listings?
- Which brands have the highest average smartphone prices?
- What is the most common smartphone price segment?
- How does RAM influence smartphone pricing?
- Which smartphone brands offer the highest discounts?
- What is the relationship between ratings, storage, battery, and price?
- Which smartphones provide better value for money?

## 🎯 Project Objectives

- Collect smartphone product information from Flipkart using Python Web Scraping.
- Extract product details using Requests and BeautifulSoup.
- Clean and preprocess the collected data using Pandas and Regular Expressions.
- Handle missing values and duplicate product listings.
- Perform Univariate, Bivariate, and Multivariate Analysis.
- Identify smartphone market trends and pricing patterns.
- Generate meaningful business insights and recommendations.

## 🌐 Data Source

- **Website:** Flipkart
- **Data Type:** Smartphone product listings
- **Search Query:** Smart Phones
- **Scraping Rounds:** 10
- **Total Product Cards Fetched:** 240
- **Unique Smartphones Analyzed:** 27
- **Raw Dataset Columns:** 13

## 🛠️ Technologies & Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Requests | Sending HTTP requests |
| BeautifulSoup | HTML parsing and web scraping |
| Regular Expressions | Extracting numerical values |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations and missing values |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Development environment |

## 🔄 Project Workflow

1. Select Flipkart as the data source.
2. Send HTTP requests using Python Requests.
3. Parse HTML content using BeautifulSoup.
4. Identify smartphone product cards.
5. Extract smartphone names, brands, prices, ratings, discounts, and specifications.
6. Scrape product information across 10 rounds.
7. Store the collected information in a CSV file.
8. Remove duplicate product listings.
9. Clean and preprocess the data.
10. Perform Exploratory Data Analysis.
11. Create visualizations and identify business insights.
12. Provide actionable business recommendations.

## 🕸️ Web Scraping Methodology

The project uses Python Requests and BeautifulSoup to collect smartphone information from Flipkart.

The scraping process includes:

- Sending HTTP requests with browser User-Agent headers.
- Parsing HTML content using BeautifulSoup.
- Identifying product cards using CSS selectors.
- Extracting product details and specifications.
- Collecting data across 10 scraping rounds.
- Using random delays of 2–4 seconds between requests.
- Checking HTTP status codes and handling unsuccessful requests.
- Removing duplicate records based on product name and price.

## 📊 Dataset Description

The collected dataset contains smartphone information such as:

| Column | Description |
|---|---|
| Product Name | Full smartphone product name |
| Brand | Smartphone manufacturer |
| Price | Current selling price in INR |
| Rating | Customer rating out of 5 |
| Reviews | Number of customer ratings/reviews |
| Discount | Discount percentage |
| RAM | RAM capacity in GB |
| Storage | Internal storage capacity in GB |
| Battery | Battery capacity in mAh |
| Camera | Camera resolution in megapixels |
| Processor | Smartphone processor information |
| Display | Smartphone display information |

## 🧹 Data Cleaning & Preprocessing

The following preprocessing techniques were applied:

- Removed duplicate smartphone listings.
- Extracted numerical values from price, ratings, and discount columns using Regular Expressions.
- Converted text-based numerical values into appropriate data types.
- Handled missing values in discount and specification columns.
- Extracted RAM and storage capacities.
- Extracted battery capacity and camera megapixels.
- Standardized smartphone brand names.
- Created additional columns for better analysis.

### Data Cleaning Summary

| Process | Result |
|---|---|
| Raw product cards | 240 |
| Duplicate listings removed | 213 |
| Final unique smartphones | 27 |
| Missing discount values | 5 |

### Feature Engineering

Created additional features:

- **MRP:** Original product price where available.
- **Price Band:** Categorization based on different price ranges.
- **Segment:** Budget, Mid-Range, and Premium categories.
- **is_5g:** Identifies whether a smartphone supports 5G.

### Smartphone Price Segments

| Segment | Price Range |
|---|---|
| Budget | Up to ₹15,000 |
| Mid-Range | ₹15,000 – ₹35,000 |
| Premium | Above ₹35,000 |

## 📈 Exploratory Data Analysis (EDA)

Performed three levels of analysis to understand smartphone market trends.

### 1. Univariate Analysis

- Smartphone price distribution.
- Brand-wise smartphone listings.
- RAM and storage distribution.
- Customer rating distribution.
- Discount distribution.
- Identification of outliers using boxplots.

### 2. Bivariate Analysis

- Average price by smartphone brand.
- RAM vs. Price.
- Storage vs. Price.
- Battery vs. Price.
- Discount percentage by brand.
- Rating vs. Price.

### 3. Multivariate Analysis

- Correlation heatmap.
- Relationship between smartphone specifications and prices.
- Comparison of Budget, Mid-Range, and Premium segments.
- Price and specification comparisons across different brands.

## 🔍 Key Findings & Business Insights

The analysis was performed on 27 unique smartphones.

| Analysis | Key Finding |
|---|---|
| Average Price | ₹31,666 |
| Median Price | ₹16,999 |
| Average Rating | 4.25 |
| Most Listed Brand | Motorola (7 smartphones) |
| Highest Average Price Brand | Google (₹89,999) |
| Highest Rated Smartphone | Samsung Galaxy S25 (4.6) |
| Most Common RAM | 4 GB |
| Most Common Storage | 128 GB |
| Highest Average Discount | Motorola (44%) |
| 5G Smartphones | 48% |

### Important Business Insights

**1. Smartphone Pricing**

The median smartphone price is ₹16,999, while the average price is ₹31,666. Premium smartphones from Google and Samsung increase the overall average.

**2. Brand Distribution**

Motorola has the highest number of listings, with 7 out of 27 smartphones.

**3. Price Segment Analysis**

Budget and Mid-Range smartphones each account for 37% of the collected listings, while Premium smartphones account for 26%.

**4. RAM and Price Relationship**

RAM has a strong positive correlation with smartphone price (0.90). Smartphones with higher RAM generally have higher prices in the collected dataset.

**5. Storage and Price Relationship**

Storage also has a positive relationship with smartphone price, with a Spearman correlation of 0.83.

**6. Customer Ratings**

Smartphone ratings range from 3.7 to 4.6, with an average rating of 4.25.

**7. Discount Analysis**

Motorola offers the highest average discount at 44%, followed by Samsung at 40.8% and Vivo at 38.3%.

**8. Battery Analysis**

Moto g06 power provides approximately 583 mAh of battery capacity per ₹1,000, making it a notable option in terms of battery value.

## 💡 Business Recommendations

### For Buyers

- Consider Mid-Range smartphones between ₹15,000 and ₹35,000 for value.
- Compare RAM, storage, and battery specifications before purchasing.
- Compare battery capacity relative to price.
- Monitor discounts offered by Motorola and Samsung.

### For Sellers & Smartphone Brands

- Focus on the Budget and Mid-Range price segments.
- Highlight RAM and battery specifications in product listings.
- Use discounts strategically to attract customers.
- Analyze competitor pricing and customer ratings.

### For Online Marketplaces

- Introduce filters based on RAM, battery capacity, and price.
- Display customer review counts alongside ratings.
- Group different colour variants of the same smartphone.
- Improve product recommendations based on customer budgets.

## ⚠️ Challenges Faced

- **Changing Website Structure:** Flipkart HTML and CSS class names can change frequently.
- **Scraping Limitations:** Handling unsuccessful HTTP requests and possible blocking.
- **Unstructured Data:** Extracting numerical values from text containing currency symbols, commas, and percentages.
- **Duplicate Listings:** Removing repeated products and colour variants.
- **Missing Values:** Handling missing discounts and smartphone specifications.
- **Small Dataset:** The final analysis contains only 27 unique smartphones, so the findings are indicative rather than representative of the entire smartphone market.

## 🚀 Future Improvements

- Collect smartphone data from additional e-commerce platforms such as Amazon and Croma.
- Scrape more product listings to increase the dataset size.
- Track smartphone prices over time.
- Perform sentiment analysis on customer reviews.
- Develop a Machine Learning model to predict smartphone prices.
- Build an interactive dashboard using Power BI or Streamlit.

## 📂 Repository Structure

```text
Smartphone-Market-Analysis/
│
├── Smartphone Market Analysis Project.ipynb
│
├── flipkart_phones_raw.csv
│
├── Smartphone_Market_Analysis.pptx
│
└── README.md
```

## ⚙️ How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/<your-username>/Smartphone-Market-Analysis.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Smartphone-Market-Analysis
```

### Step 3: Install Required Libraries

```bash
pip install requests beautifulsoup4 pandas numpy matplotlib seaborn jupyter
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Open the Notebook

Open `Smartphone Market Analysis Project.ipynb` and execute the cells sequentially.

**Note:** Flipkart may change its website structure, which can affect the scraping process. The saved raw CSV file can be used for further data cleaning and EDA without scraping the website again.

## 👩‍💻 Author

**N. Srija**

B.Tech | Aspiring Data Analyst

---

⭐ If you find this project interesting, feel free to explore the repository and share your feedback!
