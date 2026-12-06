# HR Analytics Dashboard

An interactive human resources analytics report built with Microsoft Power BI. The dashboard brings together employee and attrition measures and provides breakdowns by department, gender, education, age group, salary band, years at the company, job role, and job satisfaction.

## Project Overview

This project presents HR workforce metrics in a single dashboard. Summary cards give a quick view of the selected data, while charts and a matrix help explore how attrition is distributed across employee groups and job roles.

The report is descriptive: it helps explore patterns in the data, but it does not establish why an employee left or show that a particular factor caused attrition.

## Dashboard Preview

![HR Analytics Dashboard](HR_Analytics_Dashboard.png)

*Power BI dashboard preview.*

The dashboard includes the following views:

- Employee count
- Attrition count and attrition rate
- Average age, average salary, and years at the company
- Attrition by gender
- Attrition by education
- Attrition by age group
- Attrition by salary band
- Attrition by years at the company
- Attrition by job role
- Job role by job satisfaction rating

Department selectors are available at the top of the report. Selecting a department can change the values shown in the dashboard.

## Metrics Shown

The default dashboard view displays these summary values:

| Metric | Displayed value |
|---|---:|
| Employee count | 1.47K |
| Attrition | 237 |
| Attrition rate | 16.1% |
| Average age | 37 |
| Average salary | 6.50K |
| Years at company | 7.0 |

The report also displays attrition counts by category. Values may change when department selectors or other visual selections are applied. The salary value is shown as `6.50K`; the dashboard does not identify a currency or pay period in its current labels.

## Tools

- Microsoft Power BI Desktop
- Power BI report file (`.pbix`)

## Open the Report

1. Download the `.pbix` file from this repository.
2. Open it with Microsoft Power BI Desktop.
3. Use the department selectors and chart selections to explore the report.

GitHub hosts the project files and this documentation. It does not run a `.pbix` report interactively in the browser. To view the report interactively online, it must be published separately through Power BI Service, with appropriate access settings.

