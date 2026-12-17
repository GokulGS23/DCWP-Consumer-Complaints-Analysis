# DCWP Consumer Complaints Analysis

**Author:** GOKUL.G.S  
**Domain:** Business & Retail Analytics  

## About This Project
This project looks at New York City Department of Consumer and Worker Protection (DCWP) consumer complaint records from 2022 to 2026. Using Python in Jupyter Notebook, I cleaned the raw Excel dataset, handled missing values and outliers, performed univariate, bivariate, and multivariate analysis, and created 14 static and interactive charts to study complaint trends, resolution times, and customer refunds.

## Files in This Repository
- `data dcwp.xlsx` - Original uncleaned dataset (81,625 rows, 33 columns)
- `DCWP Consumer Complaints Analysis.ipynb` - Complete Jupyter Notebook with cleaning, feature engineering, EDA, visualizations, and final findings
- `DCWP Consumer Complaints Analysis SRS Document.pdf` - Software Requirements Specification (SRS) covering project setup, data rules, and requirements
- `README.md` - Project overview and summary

## Tools & Libraries Used
- Python 3 & Jupyter Notebook
- Pandas & NumPy
- Matplotlib & Seaborn
- Plotly Express

## Data Cleaning Summary
- Removed 141 duplicate `Record ID` rows, leaving 81,484 unique complaints.
- Converted `Intake Date` and `Result Date` to datetime format and set negative `Resolution_Days` to `NaN` for 10,262 rows where `Result Date` appeared earlier than `Intake Date`.
- Removed `$` and `,` symbols from `Refund Amount` and `Contract Cancelled Amount`, converted them to numeric values, and filled missing entries with `0`.
- Dropped 4 address columns (`Street2`, `Street3`, `Unit Type`, `Apt/Suite`) that were over 90% empty and standardized placeholder entries in `Business Name`.
- Cleaned 751+ out-of-bounds NYC coordinates and flagged 229 high-value refund settlements (`> $2,057.50`) using the IQR method on positive refunds without deleting valid records.

## Key Findings
- **Top Business Categories:** Misc Non-Food Retail (`6,369`), Tow Truck Company (`6,103`), and Restaurant (`4,090`) recorded the most complaints.
- **Most Common Issues:** Overcharge (`6,751`), Advertising/Misleading (`6,639`), and Unlicensed activity (`6,599`) were the top three complaint codes.
- **Outcomes & Resolution Time:** Most cases closed as `Closed - Info Not Provided` (`30,686`, median 31 days) or `Referred` (`27,135`, median 2 days). `Resolved / Completed` cases (`13,382`) had a median resolution time of 6 days.
- **Channels & Boroughs:** Most complaints were submitted through `311` (`57,133`), followed by `Online` (`18,847`). Manhattan had the highest complaint count (`21,245`), while Queens recorded the highest total monetary relief (`$590,501`).
- **Refunds:** Total monetary relief reached `$2,524,384`, led by Home Improvement Contractors (`$1,138,690` across 161 cases) and Secondhand Dealer - Auto (`$310,084` across 72 cases).


  

