
# Air Quality Analysis and Visualization Using Excel and Power BI

## Project Overview
This project focuses on analysing air quality data in Indian cities using Microsoft Excel and Power BI. The aim is to understand air pollution patterns, compare air quality across cities, and visualize AQI trends.

## Project Objectives
- Analyse air quality data across different cities.
- Clean and preprocess the dataset using Excel.
- Handle missing values and check duplicate records.
- Compare pollutant levels across cities.
- Visualize AQI trends using Power BI.
- Identify important patterns and insights from the data.

## Project Workflow

The project was completed in the following stages:

### Step 1: Dataset Collection
- Selected the Air Quality Data in India dataset.
- Downloaded the original `city_day.csv` file.
- The dataset contains 29,531 records and 16 original columns.
- Imported the dataset into Microsoft Excel.

### Step 2: Data Cleaning and Preprocessing Using Excel
- Created a separate worksheet named `Cleaned_Data` to work on the copied dataset.
- Checked for duplicate records. No duplicates were found.
- Formatted the Date column correctly.
- Added two new columns:
  - Month – Extracted the month name from the Date column.
  - Year – Extracted the year from the Date column.
- Checked missing values in the dataset.
- Handled missing values in numerical pollutant columns using median imputation.
- Replaced missing Xylene values with "Unknown".
- Kept missing AQI values blank because calculating AQI requires the appropriate pollutant sub-index methodology.
- Replaced missing AQI_Bucket values with "Unknown".
- Converted the cleaned data into an Excel Table.
- Saved the cleaned workbook as `Air_Quality_Cleaned_Data.xlsx`.

### Step 3: Data Import and Transformation Using Power BI
- Opened Microsoft Power BI Desktop.
- Imported the cleaned Excel workbook.
- Selected the `Airquality_Data` table.
- Opened Power Query Editor using Transform Data.
- Checked and verified column data types:
  - Date – Date
  - Month – Text
  - Year – Whole Number
  - Pollutant columns – Decimal Number
  - AQI – Decimal Number
  - AQI_Bucket – Text
- Applied the transformations using Close & Apply.

### Step 4: Dashboard Creation Using Power BI
Created the following visualizations:

1. Average AQI – Displays the overall average Air Quality Index.
2. Maximum AQI – Displays the highest AQI value.
3. Minimum AQI – Displays the lowest AQI value.
4. Average AQI by City – Compares average AQI across cities.
5. Monthly Average AQI Trend – Shows changes in average AQI across months.
6. Number of Days by AQI Category – Displays the distribution of records across AQI categories using a donut chart.
7. Average Pollutant Levels by City – Compares PM2.5, PM10, NO2, SO2 and CO across cities.
8. Year-wise Average AQI Trend – Shows average AQI across different years.
9. Average AQI by Month and City – Compares monthly average AQI across cities.

Added the main dashboard heading: **Air Quality Analysis Dashboard**.

### Step 5: Report Export and Project Documentation
- Saved the Power BI dashboard as `Air_Quality_Analysis.pbix`.
- Exported the dashboard as a PDF report.
- Captured a screenshot of the completed dashboard.
- Created a GitHub repository.
- Uploaded the original dataset, cleaned Excel workbook, Power BI file and PDF report.
- Added project documentation and a dashboard preview to the README file.

## Skills Demonstrated
- Microsoft Excel
- Data Cleaning and Preprocessing
- Missing Value Handling
- Data Transformation
- Power BI
- Data Visualization
- Dashboard Development
- GitHub Documentation and Project Management

## Dataset
**Dataset:** Air Quality Data in India (2015–2020)

**Original file:** `city_day.csv`

The dataset contains city, date, pollutant measurements, AQI values, and AQI categories.

## Tools Used
- Microsoft Excel – Data cleaning and preprocessing.
- Microsoft Power BI – Data visualization and dashboard creation.

## Data Preprocessing
The following steps were performed in Excel:
- Checked and removed duplicate records, if any.
- Added Month and Year columns.
- Handled missing pollutant values using median values.
- Replaced missing Xylene and AQI_Bucket values with "Unknown".
- Kept missing AQI values blank.
- Checked column formats and data types.

## Power BI Visualizations
The dashboard includes:
1. Average AQI
2. Maximum AQI
3. Minimum AQI
4. Average AQI by City
5. Monthly Average AQI Trend
6. Number of Days by AQI Category
7. Average Pollutant Levels by City
8. Year-wise Average AQI Trend
9. Average AQI by Month and City

## Key Insights
The dashboard helps analyse:
- Overall average, maximum and minimum AQI.
- Differences in air quality across cities.
- Monthly and yearly changes in AQI.
- Distribution of records across AQI categories.
- Differences in pollutant levels across cities.

## Project Files
- `city_day.csv` – Original dataset.
- `Air_Quality_Cleaned_Data.xlsx` – Cleaned dataset.
- `Air_Quality_Analysis.pbix` – Power BI dashboard.
- `images/` – Dashboard screenshots.
- `cleaned data/` – Cleaned dataset documentation.
- `Power BI/` – Power BI documentation.
- `raw data/` – Original dataset documentation.

## Conclusion
This project demonstrates how Excel and Power BI can be used together to clean, analyse and visualize air quality data. The dashboard makes it easier to understand pollution patterns and compare air quality across cities and over time.
