# Hotel Booking Data Analysis – Data Visualization (Week 14)

## Project Overview

This project focuses on analyzing hotel booking data through data visualization and statistical analysis using Python. The main objective is to understand booking cancellation patterns, monthly hotel arrival trends, average daily rate fluctuations, and the relationship between booking lead time and cancellation status.

The project uses Pandas, Matplotlib, and Seaborn to perform data analysis and create meaningful visualizations from the cleaned hotel booking dataset.

## Objectives

- Analyze booking cancellation rates across different market segments.
- Compare cancellation percentages between City Hotels and Resort Hotels.
- Identify monthly hotel arrival trends.
- Analyze monthly Average Daily Rate (ADR) fluctuations.
- Visualize the distribution of lead time based on cancellation status.
- Calculate median lead time for cancelled and non-cancelled bookings.
- Identify peak and lowest hotel arrival months.
- Find the highest and lowest ADR values for each hotel type.

## Project Structure

```text
Hotel-Booking-Data-Analysis/
│
├── hotel_booking_data_dv_week_14.py
│
├── Hotel_Booking_Data_DV_Week_14.ipynb
│
├── cleaned_hotel_bookings.csv
│
└── README.md
```

## Dataset Information

**Dataset Name:** Cleaned Hotel Bookings Dataset

The project uses the cleaned hotel booking dataset generated in Week 13.

| Dataset Details | Information |
|---|---|
| Dataset File | cleaned_hotel_bookings.csv |
| Total Records | 87,396 |
| Total Columns | 34 |
| File Format | CSV |

### Important Dataset Columns

| Column | Description |
|---|---|
| hotel | Type of hotel |
| is_canceled | Booking cancellation status |
| lead_time | Number of days between booking and arrival |
| arrival_date_year | Arrival year |
| arrival_date_month | Arrival month |
| market_segment | Market segment of the booking |
| adr | Average Daily Rate |
| reservation_status | Final reservation status |
| total_stay_duration | Total duration of the guest's stay |
| total_guests | Total number of guests |

## Technologies Used

- **Python** – Programming language.
- **Pandas** – Data manipulation and analysis.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical data visualization.
- **Jupyter Notebook** – Interactive coding and analysis.
- **Google Colab** – Cloud-based notebook environment.

## Project Workflow

### 1. Importing Libraries

Imported the required Python libraries:

- Pandas
- Matplotlib
- Seaborn

### 2. Loading the Dataset

Loaded the cleaned hotel booking dataset using Pandas `read_csv()`.

```python
df = pd.read_csv("cleaned_hotel_bookings.csv")
```

### 3. Cancellation Rate by Market Segment

Analyzed the booking cancellation percentage for different market segments and hotel types.

Used:

- `groupby()` to group records by market segment and hotel.
- `mean()` to calculate cancellation percentages.
- `unstack()` to organize the results.
- Bar chart to compare cancellation rates.

```python
cancel = df.groupby(
    ['market_segment', 'hotel']
)['is_canceled'].mean() * 100

cancel.unstack().plot(kind='bar', figsize=(9,5))
```

### 4. Monthly Arrival Trends

Converted arrival year and month into a datetime format and analyzed the number of hotel arrivals for each month.

Created a line chart to compare monthly arrival trends between City Hotels and Resort Hotels.

### 5. Monthly ADR Fluctuations

Analyzed monthly Average Daily Rate (ADR) for both hotel types.

Used `groupby()` to calculate the average ADR for each arrival month and hotel type.

Created a line chart to understand monthly changes in hotel pricing.

### 6. Lead Time Distribution

Used a Seaborn boxplot to visualize the distribution of booking lead time based on cancellation status.

This analysis helps understand how booking lead time differs between cancelled and non-cancelled reservations.

### 7. Median Lead Time Analysis

Calculated the median lead time for both cancellation categories using `groupby()` and `median()`.

### 8. Identifying Important Trends

Calculated the following:

- Cancellation rate by market segment.
- Peak arrival month.
- Lowest arrival month.
- Highest ADR.
- Lowest ADR.

## Key Analysis Results

The following results were obtained from the executed notebook:

### Median Lead Time

| Cancellation Status | Median Lead Time |
|---|---:|
| Not Cancelled (0) | 38 Days |
| Cancelled (1) | 80 Days |

### Peak and Lowest Arrival Months

| Analysis | Result |
|---|---|
| Peak Arrival Month | May 2017 |
| Lowest Arrival Month | November 2015 |

### Highest Average Daily Rate

| Hotel Type | Highest ADR |
|---|---:|
| City Hotel | 142.99 |
| Resort Hotel | 208.36 |

### Lowest Average Daily Rate

| Hotel Type | Lowest ADR |
|---|---:|
| City Hotel | 66.81 |
| Resort Hotel | 45.77 |

### Cancellation Rate by Market Segment

| Market Segment | City Hotel (%) | Resort Hotel (%) |
|---|---:|---:|
| Aviation | 19.82 | - |
| Complementary | 11.11 | 16.40 |
| Corporate | 11.85 | 12.39 |
| Direct | 16.41 | 13.21 |
| Groups | 33.78 | 19.29 |
| Offline TA/TO | 17.34 | 12.12 |
| Online TA | 36.06 | 33.85 |
| Undefined | 100.00 | - |

Note: A dash indicates that the corresponding category is not present in the dataset results.

## Visualizations

The project includes the following visualizations:

1. Cancellation Rate by Market Segment – Bar Chart
2. Monthly Arrival Trends – Line Chart
3. Monthly ADR Fluctuations – Line Chart
4. Lead Time Distribution – Boxplot

These visualizations help identify booking patterns, seasonal trends, pricing changes, and cancellation behavior.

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
pip install pandas matplotlib seaborn jupyter
```

### Step 4: Run the Python File

Make sure `cleaned_hotel_bookings.csv` is available in the project directory.

Update the dataset path if necessary:

```python
df = pd.read_csv("cleaned_hotel_bookings.csv")
```

Run the Python script:

```bash
python hotel_booking_data_dv_week_14.py
```

### Step 5: Run the Jupyter Notebook

```bash
jupyter notebook Hotel_Booking_Data_DV_Week_14.ipynb
```

Alternatively, upload the notebook and cleaned dataset to Google Colab and execute the cells.

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Analyzing hotel booking cancellation patterns.
- Using Pandas GroupBy operations.
- Calculating cancellation percentages.
- Working with datetime conversion.
- Analyzing monthly arrival trends.
- Understanding Average Daily Rate fluctuations.
- Creating bar charts and line charts using Matplotlib.
- Creating boxplots using Seaborn.
- Calculating median values.
- Extracting meaningful insights from real-world datasets.

## Future Improvements

- Create interactive dashboards using Plotly.
- Perform detailed seasonal booking analysis.
- Analyze customer booking behavior.
- Compare cancellation trends across different customer types.
- Develop machine learning models to predict booking cancellations.
- Build an interactive hotel booking analytics dashboard.

