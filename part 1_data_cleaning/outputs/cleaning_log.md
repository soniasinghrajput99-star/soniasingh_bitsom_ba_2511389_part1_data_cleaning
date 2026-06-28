# Cleaning Log - Part 1 Data Cleaning

## Purpose
This cleaning log documents the decisions made while preparing the retail orders dataset for analysis.

## Issues Found
- Extra spaces and inconsistent formatting in several text fields.
- Mixed date formats in `order_date` and `ship_date`.
- Ship dates earlier than order dates in some records.
- Exact duplicate rows in the raw dataset.
- Duplicate `order_id` values that may contain conflicting information.
- Missing `region` and `ship_mode` values.
- Missing discounts requiring conditional treatment.
- Negative or unusually high discount values.
- Cancelled, refunded, or failed-payment records that should not be included in completed-sales summaries.
- Sales/profit calculation mismatches requiring review.

## Cleaning Actions Performed
- The raw file was preserved as `data/raw_orders.xlsx` and was not overwritten.
- A separate cleaned workbook was created as `data/cleaned_orders.xlsx`.
- Text fields were trimmed and standardized for readability and consistency.
- Missing `region` and `ship_mode` values were replaced with `Unknown` and flagged.
- `order_date` and `ship_date` were standardized into Excel-compatible date fields.
- `shipping_delay_days` was calculated as `ship_date - order_date`.
- Missing discounts were set to 0 only if other sales fields were valid.
- Invalid discounts below 0 or above 0.50 were flagged.
- Cancelled, refunded, failed-payment, and non-completed records were excluded from completed-sales summary calculations.
- Calculated sales, calculated profit, profit margin, order month, order year, and final data quality flags were added.

## Duplicate Handling
Exact duplicate rows were removed from the cleaned file only. Repeated order IDs that remained after exact duplicate removal were flagged as conflicting duplicates and retained for review.

- Original raw rows: 932
- Exact duplicate rows removed: 20
- Records remaining after exact duplicate removal: 912
- Duplicate order ID records flagged for review: 24

## Date Validation
Dates were standardized into a consistent Excel date format. Records where ship date occurred before order date were flagged as Invalid Shipping instead of being corrected manually.

- Invalid shipping records flagged: 93

## Discount Validation
- Missing discount values were imputed as 0 only when the rest of the sales fields were valid.
- Negative discounts and discounts greater than 0.50 were flagged as invalid.
- Invalid discount records: 30
- Missing discount records imputed as 0: 18

## Records Removed
- Only exact full-row duplicate copies were removed from the cleaned workbook.
- No conflicting duplicate order IDs were silently deleted.

## Records Flagged
- Invalid shipping records
- Invalid discount records
- Duplicate order ID records requiring review
- Missing region and missing ship mode records filled as Unknown
- Records excluded from completed-sales summary because of cancelled/refunded/failed/non-completed status

## Assumptions
- A discount greater than 0.50 was considered unusually high and was flagged as invalid.
- Missing discounts were treated as 0 only when quantity, unit price, sales, cost, and profit were valid.
- Invalid records were retained for transparency instead of being manually corrected without source confirmation.

## Limitations
- Duplicate order IDs with conflicting details require business review before permanent correction.
- Date issues were flagged but not manually corrected because the correct dates could not be verified from the dataset alone.
- The completed-sales summaries depend on the available `payment_status` and `order_status` fields.
