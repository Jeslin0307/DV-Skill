# Hotel Booking Data Analysis – Data Visualization (Week 13)

## Project Overview

This project focuses on exploring, cleaning, and analyzing hotel booking data using Python. The main objective is to understand hotel reservation patterns, booking cancellations, customer behavior, and other important booking-related insights through data analysis.

The project uses **Pandas, NumPy, Matplotlib, and Seaborn** to perform data exploration, data cleaning, feature engineering, statistical analysis, and outlier detection.

## Objectives

- Load and explore the hotel booking dataset.
- Understand the dataset structure, columns, and data types.
- Perform descriptive statistical analysis.
- Identify and handle missing values.
- Remove duplicate records.
- Create new features from existing columns.
- Analyze booking cancellation patterns.
- Compare cancellation rates between hotel types.
- Calculate average booking lead time.
- Identify outliers using the IQR method.
- Export the cleaned dataset for further analysis.

## Project Structure

```text
Hotel-Booking-Data-Analysis/
│
├── hotel_booking_data_dv_week_13.py
│
├── Hotel_Booking_Data_DV_Week_13.ipynb
│
├── hotel_bookings.csv
│
├── cleaned_hotel_bookings.csv
│
└── README.md
```

*Note: `cleaned_hotel_bookings.csv` is generated when the Python script or notebook is executed.*

## Dataset Information

**Dataset Name:** Hotel Bookings Dataset

The original dataset contains hotel reservation information from two types of hotels:

- Resort Hotel
- City Hotel

| Dataset Details | Information |
|---|---|
| Total Records | 119,390 |
| Total Columns | 32 |
| File Format | CSV |
| Dataset File | `hotel_bookings.csv` |

### Important Dataset Columns

| Column | Description |
|---|---|
| hotel | Type of hotel |
| is_canceled | Booking cancellation status |
| lead_time | Number of days between booking and arrival |
| arrival_date_year | Arrival year |
| arrival_date_month | Arrival month |
| adults | Number of adults |
| children | Number of children |
| babies | Number of babies |
| country | Customer country |
| market_segment | Market segment |
| is_repeated_guest | Whether the guest is a repeated guest |
| previous_cancellations | Previous booking cancellations |
| adr | Average Daily Rate |
| customer_type | Type of customer |
| reservation_status | Final reservation status |

## Technologies Used

- **Python** – Programming language.
- **Pandas** – Data manipulation and analysis.
- **NumPy** – Numerical operations.
- **Matplotlib** – Data visualization library.
- **Seaborn** – Statistical visualization library.
- **Jupyter Notebook** – Interactive coding and analysis.
- **Google Colab** – Cloud-based notebook environment.

## Project Workflow

### 1. Importing Libraries

Imported the required Python libraries:

- Pandas
- NumPy
- Matplotlib
- Seaborn

### 2. Loading the Dataset

Loaded the hotel booking dataset using Pandas `read_csv()`.

### 3. Data Exploration

Performed initial data exploration using:

- `head()` – Displays the first five records.
- `tail()` – Displays the last five records.
- `shape` – Displays the number of rows and columns.
- `columns` – Displays column names.
- `dtypes` – Displays data types.
- `describe()` – Generates descriptive statistics.

### 4. Data Analysis

Analyzed:

- Booking cancellation status.
- Repeated guest status.
- Lead time statistics.
- Missing values in the dataset.

### 5. Data Cleaning

Performed the following cleaning operations:

- Replaced missing values in the `country` column with `Unknown`.
- Replaced missing values in the `agent` column with `0`.
- Replaced missing values in the `company` column with `0`.
- Removed duplicate records using `drop_duplicates()`.

### 6. Feature Engineering

Created two new columns:

**Total Stay Duration**

```python
df['total_stay_duration'] = (
    df['stays_in_weekend_nights'] +
    df['stays_in_week_nights']
)
```

**Total Guests**

```python
df['total_guests'] = (
    df['adults'] +
    df['children'] +
    df['babies']
)
```

### 7. Booking Cancellation Analysis

Calculated:

- Total reservations.
- Cancelled bookings.
- Non-cancelled bookings.
- Overall cancellation percentage.

Also analyzed cancellation percentages for different hotel types using `groupby()`.

### 8. Hotel-wise Lead Time Analysis

Calculated the average booking lead time for each hotel type.

### 9. Outlier Detection

Applied the **Interquartile Range (IQR)** method to identify potential outliers in:

- `lead_time`
- `adr`

The method uses Q1, Q3, and IQR to calculate lower and upper bounds.

### 10. Exporting Cleaned Dataset

Saved the processed dataset into:

```text
cleaned_hotel_bookings.csv
```

## Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Hotel-Booking-Data-Analysis.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Hotel-Booking-Data-Analysis
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Step 4: Run the Python File

Make sure the CSV dataset is in the correct location.

Update the dataset path in the Python file if necessary:

```python
df = pd.read_csv("hotel_bookings.csv")
```

Run:

```bash
python hotel_booking_data_dv_week_13.py
```

### Step 5: Run the Jupyter Notebook

```bash
jupyter notebook Hotel_Booking_Data_DV_Week_13.ipynb
```

Alternatively, upload the notebook and dataset to Google Colab and execute the cells.

## Output

After successful execution, the project generates:

- Dataset exploration results.
- Descriptive statistical information.
- Missing value information.
- Cleaned hotel booking records.
- Booking cancellation statistics.
- Hotel-wise cancellation percentages.
- Average lead time analysis.
- Outlier detection results.
- `cleaned_hotel_bookings.csv`

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Working with real-world datasets.
- Data exploration using Pandas.
- Handling missing values.
- Removing duplicate records.
- Creating new columns using feature engineering.
- Performing statistical analysis.
- Using GroupBy operations.
- Analyzing hotel booking cancellations.
- Applying the IQR method for outlier detection.
- Exporting cleaned datasets.

## Future Improvements

- Create interactive dashboards.
- Add more visualizations using Matplotlib and Seaborn.
- Perform deeper customer behavior analysis.
- Analyze monthly and yearly booking trends.
- Build predictive models for booking cancellations.


