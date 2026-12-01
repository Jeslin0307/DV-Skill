# Week 11 – Automobile Data Understanding, Cleaning & Technical Preparation

## Project Overview

The Automobile Dataset contains technical specifications, engine characteristics, fuel consumption details, and pricing information about different automobile models.

The main objective of this project is to understand, clean, and prepare the Automobile Dataset for further statistical analysis using Python.

## Dataset

- Dataset Name: Automobile Dataset
- Source: Kaggle
- Link: https://www.kaggle.com/datasets/toramky/automobile-dataset

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Objectives

1. Understand the structure and characteristics of the Automobile Dataset.
2. Identify missing values and invalid character markers.
3. Replace non-standard missing values with proper null values.
4. Handle missing numerical values using category-wise medians.
5. Convert technical specification columns into suitable numerical data types.
6. Create new features such as Power-to-Weight Ratio and Combined MPG.
7. Generate statistical summaries based on vehicle body styles and engine locations.

## Tasks Performed

### Task 1: Import Libraries and Load the Dataset
- Imported the required Python libraries.
- Loaded the Automobile Dataset using Pandas.
- Displayed the first five and last five records.
- Identified dataset dimensions and column names.

### Task 2: Understand Dataset Structure
- Examined dataset information using `df.info()`.
- Generated statistical summaries using `df.describe()`.
- Identified categorical and numerical columns.

### Task 3: Detect and Replace Non-Standard Missing Values
- Identified invalid character markers such as `?`.
- Replaced them with NumPy NaN values.
- Calculated missing values in each column.

### Task 4: Handle Missing Values Using Category Medians
- Identified missing values in horsepower, peak-rpm, bore, stroke, and price.
- Grouped vehicles based on manufacturer.
- Filled missing values using category-wise median.
- Used overall median as a fallback.

### Task 5: Convert Columns into Numerical Data Types
Converted the following columns into appropriate numerical data types:

- Horsepower – Integer
- Peak RPM – Float
- Price – Float
- Bore – Float
- Stroke – Float

### Task 6: Feature Engineering – Power-to-Weight Ratio

Created a new feature named `power_to_weight_ratio`.

Formula:

Power-to-Weight Ratio = (Horsepower / Curb Weight) × 1000

This feature helps compare the relative engine power of different vehicles.

### Task 7: Feature Engineering – Combined Fuel Consumption

Created a new feature named `combined_mpg`.

Formula:

Combined MPG = (City MPG + Highway MPG) / 2

This feature represents the average fuel efficiency of automobiles.

### Task 8: Statistical Summary Across Body Styles
- Grouped vehicles based on body style.
- Calculated average horsepower.
- Calculated average engine size.
- Calculated average curb weight.
- Calculated average price.
- Calculated average combined MPG.

### Task 9: Statistical Summary Across Engine Locations
- Grouped vehicles based on engine location.
- Calculated average horsepower.
- Calculated average engine size.
- Calculated average curb weight.
- Calculated average price.
- Compared different engine locations.

### Task 10: Final Data Validation and Export
- Checked remaining missing values.
- Verified numerical data types.
- Checked duplicate records.
- Validated newly created features.
- Exported the cleaned dataset as `automobile_cleaned.csv`.

## Libraries Installation

Install the required libraries using:

```bash
pip install pandas numpy matplotlib seaborn
