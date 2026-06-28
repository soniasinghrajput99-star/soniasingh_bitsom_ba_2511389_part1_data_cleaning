# Part 1: Business Data Cleaning, Validation & Excel Reporting

## Student Details
- Student Name: Sonia Singh
- Student ID: bitsom_ba_2511389
- Repository Name: `soniasingh_bitsom_ba_2511389_part1_data_cleaning`

## Problem Summary
This repository contains my completed Part 1 business data cleaning and reporting work. The business scenario assumes that a retail company exported order-level sales data from multiple systems. The goal was to preserve the raw file, clean inconsistent fields, validate dates and discounts, handle duplicates, create calculated fields, and prepare Excel summary reports for business review.

## Dataset Description
- Raw dataset file: `data/raw_orders.xlsx`
- Cleaned dataset file: `data/cleaned_orders.xlsx`
- Level of detail: Order-level retail sales transactions
- Key fields used: order ID, order date, ship date, customer details, product/category fields, ship mode, quantity, unit price, discount, sales, cost, profit, payment status, and order status

## Tools Used
- Microsoft Excel workbook format
- Excel formulas for calculated fields and validation flags
- Pivot-style Excel summary tables for business reporting
- Markdown for documentation

## Cleaning Steps Performed
1. Preserved the original dataset as `raw_orders.xlsx` without editing it.
2. Removed exact duplicate rows from the cleaned working file only.
3. Cleaned text fields by trimming spaces, standardizing case, and removing unwanted characters where applicable.
4. Standardized `order_date` and `ship_date` into a consistent date format.
5. Created `shipping_delay_days` and flagged records where `ship_date` was earlier than `order_date`.
6. Filled missing `region` and `ship_mode` as `Unknown` and documented these changes.
7. Created `cleaned_discount`, treating missing discounts as zero only when the other sales fields were valid.
8. Flagged negative discounts and discounts greater than 0.50 as invalid.
9. Created calculated fields: `calculated_sales`, `calculated_profit`, `profit_margin`, `shipping_delay_days`, `order_month`, `order_year`, and `data_quality_flag`.
10. Excluded cancelled, failed, and refunded records from completed-sales summary reporting.

## Business Rules Applied
- Raw file was not overwritten.
- Missing region and ship mode were filled as `Unknown` and flagged.
- Missing discount was treated as 0 only when quantity, unit price, sales, cost, and profit were valid.
- Discount values below 0 or above 0.50 were flagged as invalid.
- Cancelled, failed, and refunded records were excluded from completed-sales summaries.
- Ship dates before order dates were flagged as invalid shipping records.
- Exact duplicate rows were removed; repeated order IDs with possible conflicts were retained and flagged for review.

## Summary of Data Quality Issues Found
- Original raw rows: 932
- Exact duplicate rows removed: 20
- Rows remaining in cleaned file: 912
- Duplicate order ID records flagged for review: 24
- Invalid shipping records: 93
- Invalid discount records: 30
- Missing discounts imputed as 0: 18
- Region values filled as Unknown: 25
- Ship mode values filled as Unknown: 21

## Summary of Pivot Reports
The `outputs/pivot_summary.xlsx` workbook includes:
- Sales and profit by region
- Sales and profit by category and sub-category
- Order count by ship mode
- Profit margin by customer segment
- Refunded, cancelled, and failed orders by region
- Monthly sales trend

At least two summaries include sorting and/or filtering. Completed-sales summaries were filtered to include completed and paid records while excluding invalid records.

## Key Business Insights
- The `West` region had the highest completed and valid sales in the regional summary.
- `Furniture` appeared as a high-performing category in the category/sub-category review.
- Non-completed, failed, cancelled, and refunded records were separated from completed-sales reporting to avoid overstating business performance.
- Data quality checks showed that date sequence issues and discount issues should be reviewed before using this dataset for final business decisions.

## Assumptions Made
- Discounts above 0.50 were treated as unusually high and were flagged as invalid because the assignment did not provide a separate allowed maximum.
- Missing discounts were imputed as 0 only when the rest of the sales calculation fields appeared valid.
- Records with data quality warnings were retained but clearly labeled.
- Invalid records were retained in the cleaned file for transparency but excluded from completed-sales summary reporting.

## Known Limitations
- Some conflicting duplicate order IDs require business or system-owner review before final correction.
- Date parsing was standardized based on recognizable Excel-compatible date patterns.
- The cleaning process flags questionable records but does not manually alter business-critical values without evidence.

## Screenshots Included
- `screenshots/raw_data_preview.png`
- `screenshots/cleaned_data_preview.png`
- `screenshots/pivot_summary_1.png`
- `screenshots/pivot_summary_2.png`

## Repository Structure
```text
soniasingh_bitsom_ba_2511389_part1_data_cleaning/
├── data/
│   ├── raw_orders.xlsx
│   └── cleaned_orders.xlsx
├── outputs/
│   ├── data_quality_report.xlsx
│   ├── pivot_summary.xlsx
│   └── cleaning_log.md
├── screenshots/
│   ├── raw_data_preview.png
│   ├── cleaned_data_preview.png
│   ├── pivot_summary_1.png
│   └── pivot_summary_2.png
└── README.md
```
