# Nile Store Data Cleaning

An Excel data cleaning project. I cleaned a messy practice sales file and logged every change.

**Note:** the data is practice data, not real company work. I am still learning.

## Result
- 559 raw rows became 521 clean rows
- 24 changes written in a Change_Log
- Workbook: `Nile_Store_Portfolio_EN.xlsx` (8 sheets)

## What I fixed
| Problem | Count | Fix |
|---|---|---|
| Day/month swapped dates | 147 | Rebuilt from the raw file |
| Duplicate orders | 20 | Removed |
| Quantities changed by mistake | 20 | Restored from raw |
| Missing Customer IDs | 10 | Filled with XLOOKUP |
| Wrong SKUs | 9 | Corrected |
| Impossible quantities | 7 | Recalculated from Total |
| Test rows | 4 | Removed |

## How I worked
1. Keep the raw sheet untouched.
2. Clean in a copy.
3. Write every change in the Change_Log.
4. Compare the result with the raw file at the end.

## Lesson
After any change to a whole column, compare it with the original. This is how I found the 147 swapped dates.

## Tools
Excel (XLOOKUP, Data Validation) and a Change_Log. Learning next: Pivot Tables, Power Query, SQL, Power BI.

## Live page
See the portfolio page (GitHub Pages) for the dashboard and my profile.

Contact: samaannady67@gmail.com
## Certificates
- Credit certificate: Introductory Program on Credit in Banks, Egyptian Banking Institute (EBI), December 2026. File: certificates/
- شهادة الائتمان: البرنامج التعريفي عن الائتمان في البنوك، المعهد المصرفي المصري (EBI)، ديسمبر 2026. الملف في فولدر certificates/
