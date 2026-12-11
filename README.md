# DCWP Consumer Complaints Analysis

**Author:** GOKUL.G.S  
**Domain:** Business & Retail Analytics  

## About This Project
This project analyses consumer complaint records from the New York City Department of Consumer and Worker Protection (DCWP) covering 2022 to 2026. Using Python in Jupyter Notebook, I cleaned the raw Excel dataset, handled missing values and outliers, ran Univariate, Bivariate, and Multivariate analysis, and built 14 static and interactive charts to understand complaint trends, resolution times, and customer refunds.

## Files in This Repository
- `data dcwp.xlsx` : Original uncleaned dataset (81,625 rows, 33 columns)
- `DCWP Consumer Complaints Analysis.ipynb` : Complete Jupyter Notebook with data cleaning, feature engineering, EDA, visualizations, and final findings
- `DCWP Consumer Complaints Analysis SRS Document.pdf` : Software Requirements Specification (SRS) explaining the project setup, rules, and requirements
- `README.md` : Project overview and summary

## Tools & Libraries Used
- **Python 3** & **Jupyter Notebook**
- **Pandas** & **NumPy** for data cleaning and grouping
- **OpenPyXL** for reading the Excel dataset
- **Matplotlib** & **Seaborn** for static charts
- **Plotly Express** for interactive charts

## Data Cleaning Summary
- Removed **141** duplicate `Record ID` rows, leaving **81,484** unique complaints.
- Converted `Intake Date` and `Result Date` to proper datetime format and flagged **10,262** rows where `Result Date` appeared earlier than `Intake Date` by setting negative `Resolution_Days` to `NaN`.
- Cleaned `$` and `,` characters from `Refund Amount` and `Contract Cancelled Amount`, keeping blank entries as `NaN` so average refund calculations stay accurate.
- Dropped 4 address columns (`Street2`, `Street3`, `Unit Type`, `Apt/Suite`) that were over 90% empty and standardized placeholder entries in `Business Name`.
- Filtered out **751+** out-of-bounds NYC coordinates and flagged **229** high-value refund settlements using the IQR method (`> $2,057.50`) without deleting valid records.

## Key Findings
- **Top Business Categories:** Misc Non-Food Retail (`6,369`), Tow Truck Company (`6,103`), and Restaurant (`4,090`) received the most complaints.
- **Most Common Issues:** Overcharge (`6,751`), Advertising/Misleading (`6,639`), and Unlicensed activity (`6,599`) were the top three complaint codes.
- **Outcomes & Speed:** Most cases closed as `Closed - Info Not Provided` (`30,686`, median 31 days) or `Referred` (`27,135`, median 2 days), while `Resolved / Completed` cases (`13,382`) had a median resolution time of 6 days.
- **Channels & Boroughs:** Most complaints came through `311` (`57,133`), followed by `Online` (`18,847`). Manhattan had the highest complaint count (`21,245`), while Queens recorded the highest total monetary relief (`$590,501`).
- **Refunds:** Total monetary relief across the dataset reached **$2,524,384**, led by Home Improvement Contractors (`$1,138,690` across 161 cases) and Secondhand Dealer - Auto (`$310,084` across 72 cases).

