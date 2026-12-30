# Country-Wise-Netflix-Content-Analysis

##  Project Overview

This project focuses on analyzing Netflix content availability across different countries using Python. The objective is to identify the countries associated with the highest number of movies and TV shows and understand the geographical distribution of Netflix content through data analysis and visualization.

This project was completed as part of the **Data Analysis Using Python Internship Program at Auspify Technologies**.

##  Objectives

- Analyze Netflix content distribution across different countries.
- Extract and clean country information from the dataset.
- Calculate country-wise content counts.
- Identify the top 10 countries based on content availability.
- Visualize country-wise content distribution.
- Generate meaningful insights from the analysis.

##  Technologies Used

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization
- **Jupyter Notebook** – Development environment

##  Dataset

The project uses the Netflix Movies and TV Shows dataset.

The dataset contains information such as:
- Show ID
- Title
- Type
- Director
- Cast
- Country
- Date Added
- Release Year
- Rating
- Duration
- Listed In
- Description

##  Project Workflow

### 1. Data Loading
- Imported the required Python libraries.
- Loaded the cleaned Netflix dataset using Pandas.
- Examined the dataset structure and columns.

### 2. Country Data Extraction and Cleaning
- Identified missing country values.
- Handled records with missing country information.
- Split multiple country names into individual entries.
- Used the `explode()` function to separate countries into individual rows.
- Removed unnecessary spaces using `strip()`.

### 3. Country-Wise Content Analysis
- Grouped the dataset based on country.
- Calculated the number of content titles associated with each country.
- Sorted the results in descending order.
- Identified the top 10 countries.

### 4. Data Visualization
Created visualizations to understand country-wise Netflix content distribution:

- **Bar Chart:** Compares the number of Netflix titles across the top 10 countries.
- **Pie Chart:** Represents the percentage distribution of content among the top 10 countries.

### 5. Business Insights
- Identified countries with the highest content counts.
- Compared content availability across countries.
- Interpreted geographical content distribution using visualizations.

## 📊 Visualizations

The project includes:

1. Top 10 Countries by Netflix Content – Bar Chart.
2. Netflix Content Distribution by Top 10 Countries – Pie Chart.


##  Key Learnings

Through this project, I gained practical experience in:

- Data cleaning and preprocessing.
- Handling missing values.
- Working with multiple values in a single column.
- Pandas `groupby()` and `explode()` operations.
- Data aggregation and ranking.
- Creating meaningful data visualizations.
- Interpreting data and generating business insights.

##  Conclusion

This project demonstrates how Python can be used to analyze geographical content distribution and identify country-wise patterns in Netflix data. It helped strengthen my understanding of data manipulation, aggregation, visualization, and analytical thinking.

---

**Internship:** Data Analysis Using Python  
**Organization:** Auspify Technologies  
**Task:** Task 3 – Country-Wise Netflix Content Analysis

#Python #DataAnalysis #Pandas #DataVisualization #Netflix #Matplotlib #Seaborn
