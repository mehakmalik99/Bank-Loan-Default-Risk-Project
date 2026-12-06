# Bank-Loan-Default-Risk-Project [Power BI]
Power BI hackathon project on bank loan default risk. Built a data model of 4 tables, 20+ DAX measures, and calculated columns like Risk Category. Interactive 2-page dashboard. Found Cash Out loans had the highest default rate (87%).

# Bank Loan Default Risk Dashboard

A Power BI project made in a hackathon. I built it alone. It studies which bank loans default and why.

## Dashboard Preview
![Data Model](data_model.png)
![Page 1](dashboard_page1.png)
![Page 2](dashboard_page2.png)

## What I Built
- Data model with 4 tables: LOAN, PAYMENT_HISTORY, EMPLOYMENT, CREDIT_HISTORY, plus a Date table
- 20+ DAX measures like Default Rate, Total Exposure, Expected Loss, Defaults YTD, and Default Rate MoM Change
- Calculated columns like FICO Band, DTI Band, LTV Band, Income Band, and Risk Category
- 2-page interactive dashboard with KPI cards, a gauge, line chart, donut chart, column chart, and a month slicer

## Key Findings
- 129 out of 500 loans defaulted, so the default rate is 25.8%
- Cash Out loans had the highest default rate at 87%. Purchase loans had 18% and Refinance loans had 1%
- Customers who defaulted had a lower average credit score (613) than those who did not (751)
- Customers who defaulted had a higher average debt-to-income ratio (48.5) than those who did not (32.7)
- Loans with an interest rate of 6.75% and above had 80% or more defaults

## Tools Used
Power BI Desktop, DAX, Data Modeling

## File
HACKTHON.pbix: open it in Power BI Desktop
