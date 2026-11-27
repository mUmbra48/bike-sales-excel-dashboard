# Bike Sales Dashboard (Excel Project)

An Excel data analysis project that cleans a bike-buyers dataset, summarizes it with pivot tables, and presents the results in an interactive dashboard. The goal is to understand which customer traits are linked to buying a bike.

## Project files

| File | Description |
| --- | --- |
| `Excel_Project_Dataset.xlsx` | The full workbook: raw data, cleaned data, pivot tables and dashboard |

## Workbook structure

| Sheet | Purpose |
| --- | --- |
| `bike_buyers` | Original raw data (1,026 rows, 13 columns) |
| `Working Sheet` | Cleaned data (1,000 rows) plus an added `Age Brackets` column |
| `Pivot Table` | Pivot tables and charts that feed the dashboard |
| `Dashboard` | Final dashboard with charts and slicers |

## Dataset columns

| Column | Description |
| --- | --- |
| ID | Unique customer ID |
| Marital Status | Married or Single |
| Gender | Male or Female |
| Income | Annual income in dollars |
| Children | Number of children |
| Education | Highest education level (Partial High School to Graduate Degree) |
| Occupation | Clerical, Manual, Skilled Manual, Professional or Management |
| Home Owner | Yes or No |
| Cars | Number of cars owned |
| Commute Distance | 0-1, 1-2, 2-5, 5-10 or 10+ miles |
| Region | North America, Europe or Pacific |
| Age | Customer age in years |
| Age Brackets | Derived column: Adolescent, Middle Age or Old |
| Purchased Bike | Target variable: Yes or No |

## Data cleaning steps

1. Copied the raw data to a separate `Working Sheet` so the original stays untouched.
2. Removed 26 duplicate rows (1,026 down to 1,000 records).
3. Replaced abbreviations with full labels: `M`/`S` became Married/Single and `M`/`F` became Male/Female.
4. Renamed `10+ Miles` to `More Than 10 Miles` for clearer chart labels.
5. Created an `Age Brackets` column with a nested IF formula:

```excel
=IF(L2>54,"Old",IF(L2>=31,"Middle Age",IF(L2<31,"Adolescent","Invalid")))
```

| Bracket | Age range |
| --- | --- |
| Adolescent | Under 31 |
| Middle Age | 31 to 54 |
| Old | 55 and over |

## Analysis and dashboard

The dashboard uses pivot tables, pivot charts and slicers to answer:

- **Average income by gender and purchase outcome:** does higher income relate to buying a bike?
- **Purchases by age bracket:** which age group buys the most?
- **Purchases by commute distance:** does a shorter or longer commute change the likelihood of buying?
- **Slicers** for Marital Status, Education and Region let you filter all charts at once.

## How to use

1. Download `Excel_Project_Dataset.xlsx`.
2. Open it in Microsoft Excel (2016 or later recommended, since slicers need a modern version).
3. Go to the `Dashboard` sheet and click the slicers to filter the charts.
4. Use **Data > Refresh All** if you change the data on the `Working Sheet`.

## Tools and skills used

- Microsoft Excel
- Data cleaning (duplicates, standardizing labels)
- Nested IF formulas
- Pivot tables and pivot charts
- Slicers and dashboard design

## Author

Max. Master's student in Data Analytics.
