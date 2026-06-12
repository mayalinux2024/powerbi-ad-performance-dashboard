# Ad Performance Dashboard (Power BI)
Interactive Power BI dashboard for analyzing digital advertising performance using KPI cards, DAX measures, trend analysis, and interactive slicers.

## Overview

This project is an interactive Power BI dashboard designed to analyze digital advertising performance across multiple countries and devices.

The dashboard provides key business metrics, trend analysis, and interactive filtering capabilities that allow users to explore advertising performance and identify revenue-driving segments.

The project demonstrates core Power BI skills including:

* Data import and transformation
* Power Query data preparation
* DAX measures and calculations
* KPI dashboard design
* Interactive filtering with slicers
* Data visualization and reporting

---

## Tools Used

* Power BI Desktop
* Power Query
* DAX (Data Analysis Expressions)
* Microsoft Excel
* GitHub

---

## Dataset

The dataset contains advertising performance data with the following fields:

| Column      | Description                  |
| ----------- | ---------------------------- |
| Date        | Advertising date             |
| Country     | Country code                 |
| Device      | Device type (Mobile/Desktop) |
| Impressions | Number of ad impressions     |
| Clicks      | Number of ad clicks          |
| Cost        | Advertising spend            |
| Revenue     | Generated revenue            |

---

## Data Preparation

The dataset was cleaned and prepared using Power Query.

Data preparation steps included:

* Renaming columns
* Correcting data types
* Converting numeric fields
* Formatting date fields
* Validating dataset structure

---

## DAX Measures

### Total Revenue

```DAX
Total Revenue = SUM(ad_impressions[revenue])
```

### Total Cost

```DAX
Total Cost = SUM(ad_impressions[cost])
```

### Profit

```DAX
Profit = SUM(ad_impressions[revenue]) - SUM(ad_impressions[cost])
```

### CTR

```DAX
CTR = DIVIDE(
    SUM(ad_impressions[clicks]),
    SUM(ad_impressions[impressions])
)
```

### CPC

```DAX
CPC = DIVIDE(
    SUM(ad_impressions[cost]),
    SUM(ad_impressions[clicks])
)
```

### ROI

```DAX
ROI = DIVIDE([Profit], SUM(ad_impressions[cost]))
```

---

## Dashboard Features

### KPI Cards

* Total Revenue
* Total Cost
* CTR
* CPC

### Visualizations

#### Revenue Trend Over Time

Line chart showing revenue performance by date.

#### Revenue by Country

Bar chart comparing revenue across countries.

#### Revenue by Device

Column chart comparing revenue by device type.

### Interactive Filters

Users can dynamically filter dashboard results by:

* Country
* Device
* Date

---

## Dashboard Screenshots

### Dashboard Overview

![Dashboard Overview](screenshots/dashboard_overview.png)

### Interactive Filtering

![Dashboard Filtered](screenshots/dashboard_filtered.png)

### Data Model

![Model View](screenshots/model_view.png)

### Power Query Data Preparation

![Power Query](screenshots/power_query.png)

---

## Key Insights

* Revenue trends can be monitored over time through the line chart visualization.
* Performance can be compared across countries to identify stronger markets.
* Device-level analysis helps evaluate mobile versus desktop performance.
* Interactive slicers allow fast segmentation and exploratory analysis.

---

## Learning Outcomes

This project demonstrates practical experience with:

* Data modeling in Power BI
* KPI development
* DAX calculations
* Data transformation with Power Query
* Interactive dashboard design
* Business performance reporting

---

## Author
Maya Elfeky

Created as part of a Data Analytics portfolio project to demonstrate Power BI reporting and dashboard development skills.
