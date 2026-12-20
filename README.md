# excel-employee-data-analysis
Excel data analysis project on 100 employee records: text functions, formatting, and aggregate formulas (SUMIFS, AVERAGEIFS, COUNTIFS, MAXIFS).
# Employee Data Analysis (Excel)

An Excel assignment where I cleaned and analysed a dataset of 100 employee records using formatting, text functions, and aggregate formulas.

## Dataset
Employee ID, Full Name, Department, Job Title, Gender, Salary, Experience (Years), City.

## What I did

### 1. Formatting
- Bolded the headers and gave the header row a background colour
- Added borders to the table
- Formatted the Salary column as currency (₦)

### 2. Text functions
- Split Full Name into First Name and Last Name (`TEXTSPLIT`)
- Generated company emails in the format `firstname.lastname@dame.com`
  using `=LOWER(I2&"."&J2&"@dame.com")`
- Counted name length with `LEN`
- Converted department names with `UPPER`, `LOWER` and `PROPER`
- Removed extra spaces with `TRIM`

### 3. Aggregate functions
| Task | Function |
|------|----------|
| Total salary | `SUM` |
| Average salary | `AVERAGE` |
| Number of employees | `COUNTA` |
| Total salary, Sales department | `SUMIF` |
| Average salary, HR department | `AVERAGEIF` |
| Total salary, Lagos staff with 3+ years' experience | `SUMIFS` |
| Average salary, female staff in Lagos | `AVERAGEIFS` |
| Number of male staff in Lagos | `COUNTIFS` |
| Highest salary, IT department | `MAXIFS` |

## Skills demonstrated
Data cleaning, text manipulation, conditional aggregation, spreadsheet formatting.

## File
`Employee_Data_Analysis.xlsx`: the completed workbook.

## Tools
Microsoft Excel
![Preview](../../datapic.png)
