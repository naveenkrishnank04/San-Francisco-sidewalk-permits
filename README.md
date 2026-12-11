# San-Francisco-sidewalk-permits
Excel data cleaning and Power BI dashboard analysing San Francisco sidewalk permits

## Overview
This project cleans a San Francisco sidewalk permit dataset in Excel and presents
it in an interactive Power BI report. The report shows where permits are
concentrated, which permit types are most common, how submissions changed over
time, and the profile of the businesses that hold permits.

## Dataset
- File: `Export.csv` from Table and Chairs and Display Merchandise Registrations (Shared Spaces) - Data.gov
- Fields include permit type, address, neighborhood, supervisor district,
  coordinates, sidewalk width, business start date and weekly opening hours.
- Source: https://catalog.data.gov/dataset/table-and-chairs-and-display-merchandise-registrations-shared-spaces

## Tools Used
- Microsoft Excel (data cleaning and preprocessing)
- Power BI Desktop (Power Query, DAX, visualisation)

## Data Cleaning Steps (Excel)
1. Repaired corrupted characters and text encoding.
2. Trimmed extra spaces and fixed casing errors.
3. Removed a stray "0" from one street address.
4. Standardised postal codes to 5 digits and separated ZIP+4.
5. Split `Point` into `Longitude` and `Latitude`.
6. Split `Hours of Operation` into seven columns (Monday to Sunday).
7. Converted text dates into real Excel dates.
8. Merged one duplicate record (293 rows became 292).
9. Recorded every step in the Cleaning Log sheet.

## Power BI Report
- **Overview:** KPI cards, permit type split, top neighborhoods, submissions over time
- **Geography:** map of permits, permits by supervisor district, top neighborhoods table
- **Business Profile:** sidewalk width, business age and opening hours
- **Neighborhood Details (hidden):** drill-through page for a selected neighborhood

Features: DAX measures, Power Query transformations, slicers, bookmarks,
navigation buttons, drill down and drill through.

## Key Insights
- 292 permits: 77% Tables and Chairs, 23% Display Merchandise, 1 both
- Mission and Marina have the most permits (40 each), followed by Chinatown (39)
- Supervisor District 3 has the most permits (78)
- Submissions peaked in autumn 2025 (194 permits in 2025 vs 98 in 2026)
- Average sidewalk width is 13.7 ft and average business age is about 9.5 years
- 98% of businesses open on at least one weekend day

## Repository Contents
| File | Description |
|---|---|
| `Export.csv` | Original dataset |
| `Export Data.pbix` | Power BI report |

## Author
Naveen Krishna | Data Analytics | www.linkedin.com/in/naveenkrishna04
