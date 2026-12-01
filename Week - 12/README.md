
# Week 12 – Automobile Data Visualization, Performance & Pricing Trade-Offs

## Project Overview

This project focuses on analyzing automobile performance, fuel efficiency, technical specifications, and pricing using Python.

The preprocessed Automobile Dataset generated in Week 11 is used to create different statistical visualizations and understand the relationships between vehicle characteristics and automobile prices.

The main objective is to analyze automobile market positioning and identify the trade-offs between engine performance, vehicle weight, fuel efficiency, and pricing.

## Dataset

- Dataset Name: Automobile Dataset
- Source: Kaggle
- Dataset Link: https://www.kaggle.com/datasets/toramky/automobile-dataset
- Input File: automobile_cleaned.csv
- Preprocessing: Completed in Week 11

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Objectives

1. Analyze relationships between horsepower, engine size, curb weight, and fuel efficiency.
2. Compare vehicle prices across different body styles.
3. Examine pricing differences between petrol and diesel vehicles.
4. Understand the relationship between engine characteristics and vehicle prices.
5. Analyze brand-level market positioning.
6. Identify budget, mid-range, and premium automobile segments.
7. Prepare a competitive market positioning report.

## Tasks Performed

### Task 1: Load the Preprocessed Dataset

- Imported Pandas, NumPy, Matplotlib, and Seaborn.
- Loaded automobile_cleaned.csv generated in Week 11.
- Displayed the first five records.
- Examined dataset dimensions.
- Verified numerical and categorical columns.
- Checked the availability of power_to_weight_ratio and combined_mpg.

### Task 2: Horsepower vs. Price Analysis

Visualization: Scatter Plot

- Created a scatter plot using horsepower and price.
- Differentiated petrol and diesel vehicles using colours.
- Identified vehicles with high horsepower and high prices.
- Examined the relationship between engine performance and automobile pricing.
- Identified potential premium vehicles.

### Task 3: Engine Size vs. City MPG Analysis

Visualization: Scatter Plot

- Created a scatter plot comparing engine size and city MPG.
- Differentiated petrol and diesel vehicles.
- Identified vehicles with large engines and low fuel efficiency.
- Examined the relationship between engine size and fuel consumption.
- Identified vehicles providing better city fuel economy.

### Task 4: Price Distribution Across Body Styles

Visualization: Box Plot

- Created a box plot for automobile prices.
- Compared median prices across different body styles.
- Identified body styles with higher price variation.
- Detected unusually expensive or inexpensive vehicles.
- Compared pricing ranges across different body styles.

### Task 5: Fuel Type and Engine Type Pricing Analysis

Visualization: Grouped Bar Chart

- Grouped the dataset by fuel type.
- Calculated average automobile prices for petrol and diesel vehicles.
- Compared pricing patterns across engine types.
- Created a grouped bar chart.
- Identified categories with comparatively higher average prices.

### Task 6: Technical Specification Correlation Heatmap

Visualization: Correlation Heatmap

- Selected relevant numerical columns.
- Calculated the Pearson correlation matrix.
- Created a heatmap using Seaborn.
- Displayed correlation coefficients inside the heatmap.
- Identified strongly positive and negative relationships.
- Examined technical attributes associated with automobile prices.

Numerical Columns Used:

- Engine Size
- Horsepower
- Curb Weight
- Wheel Base
- Length
- Width
- Height
- City MPG
- Highway MPG
- Combined MPG
- Power-to-Weight Ratio
- Price

### Task 7: Brand-Level Market Positioning Analysis

Visualization: Bar Chart

- Grouped vehicles based on manufacturers.
- Calculated average vehicle prices for each manufacturer.
- Calculated average horsepower.
- Calculated average combined MPG.
- Sorted manufacturers based on average price.
- Created a bar chart comparing manufacturer-wise average prices.
- Identified comparatively affordable and expensive manufacturers.

### Task 8: Performance vs. Fuel Efficiency Analysis

Visualization: Bubble Scatter Plot

- Created a bubble scatter plot.
- Compared horsepower and combined MPG.
- Represented vehicle weight using bubble size.
- Differentiated petrol and diesel vehicles using colours.
- Identified vehicles with high performance and better fuel efficiency.
- Identified vehicles with high weight and relatively low fuel economy.

### Task 9: Competitive Market Positioning Report

- Analyzed pricing differences across body styles.
- Examined the relationship between horsepower and price.
- Analyzed engine size and fuel efficiency.
- Identified technical specifications associated with automobile prices.
- Compared manufacturer-wise average prices.
- Examined performance and fuel efficiency trade-offs.
- Identified potential competitive market opportunities.
- Prepared business recommendations based on the analysis.

## Libraries Installation

Install the required Python libraries using:

```bash
pip install pandas numpy matplotlib seaborn
```

## How to Run the Project

1. Complete all Week 11 tasks.
2. Generate the automobile_cleaned.csv file.
3. Place automobile_cleaned.csv in the same working folder as the Week 12 notebook.
4. Import the required Python libraries.
5. Load the preprocessed dataset.
6. Execute Tasks 1 to 9 in order.
7. Generate and analyze the visualizations.
8. Prepare the competitive market positioning report.

## Visualizations Created

1. Horsepower vs. Price – Scatter Plot
2. Engine Size vs. City MPG – Scatter Plot
3. Price Distribution Across Body Styles – Box Plot
4. Fuel Type and Engine Type Pricing – Grouped Bar Chart
5. Technical Specification Correlation – Heatmap
6. Brand-Level Market Positioning – Bar Chart
7. Performance vs. Fuel Efficiency – Bubble Scatter Plot

## Expected Outcomes

- Understanding automobile performance characteristics.
- Identifying relationships between horsepower and price.
- Comparing fuel efficiency across engine sizes.
- Understanding automobile pricing across body styles.
- Analyzing petrol and diesel vehicle pricing.
- Identifying technical specifications associated with price.
- Comparing automobile manufacturers based on market positioning.
- Understanding the trade-offs between performance, vehicle weight, and fuel efficiency.

## Business Applications

The analysis helps automobile manufacturers and business analysts to:

- Understand customer-oriented pricing strategies.
- Compare vehicle performance and fuel efficiency.
- Identify competitive automobile categories.
- Understand manufacturer-level market positioning.
- Make informed product-positioning decisions.

## Conclusion

In this project, the Automobile Dataset was analyzed using Python and various data visualization techniques.

Different visualizations were created to understand the relationships between automobile performance, fuel efficiency, technical specifications, and pricing.

The analysis helps identify pricing patterns, compare automobile manufacturers, and understand performance versus fuel efficiency trade-offs.

Overall, this project provides useful insights into automobile market positioning through data analysis and visualization.

