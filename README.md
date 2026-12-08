# Udemy Courses Analysis (Power BI)

A one-page Power BI dashboard that analyses Udemy courses by subject, level, subscribers, reviews, duration and month.

**File:** `Udemy_V2.pbix`  |  **Page:** Udemy (1400 x 900)  |  **Open with:** Power BI Desktop (free)

## What it shows

| Visual | Type | Fields |
|---|---|---|
| Total Courses, Paid Courses, Free Courses | Cards | `Courses[Total_Courses]`, `Courses[Paid_Courses]`, `Courses[Free Courses]` |
| Average Duration (Hours) by subject | Column chart | `subject` x `Average Course Duration` |
| Subscribers by level | Bar chart | `level` x `Total Subscribers` |
| Courses by Month Name | Line chart | `Month Name` x `Total Courses` |
| Courses by level | Column chart | `level` x `Total Courses` |
| Courses by subject | Column chart | `subject` x `Total Courses` |
| Courses by Source File | Bar chart | `Source File` x `Total Courses` |
| Subscribers by subject | Column chart and pie chart | `subject` x `Total Subscribers` |
| Reviews by level | Pie chart | `level` x `Total Reviews` |
| Year | Slicer | `Courses[Year]` |

## Data

- Source: the Udemy course data sheets, loaded **from a folder** (one file per sheet) and combined into a single `Courses` table. The `Source File` column shows which file each row came from.
- Main fields: subject, level, Year, Month Name, subscribers, reviews, duration, paid / free flag.

## Cleaning steps (Power Query)

1. Get Data > Folder, combine the files, short query name.
2. Set column formats (dates, numbers, text), Trim / Proper on text.
3. Check Column quality and Column profile for empty values, errors and outliers.
4. Remove duplicate course IDs, replace wrong values, remove extra columns, then re-check formats.

## How to use

1. Open the `.pbix` in Power BI Desktop.
2. If asked, point the Folder source to the folder that holds the Udemy data files (Home > Transform data > Data source settings).
3. Click **Refresh**, then use the **Year** slicer to filter every visual.

## Known points to check

- Most charts have no title, so add titles before sharing.
- The Year slicer may include a blank value, and the month line chart may include a (Blank) month. Clean those rows or filter them out.
- Subscriber and review totals are very large (in the billions in the screenshot), so check for outliers or a unit problem.
