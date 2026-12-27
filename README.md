# Expense Management Dashboard (Power BI)

An interactive 3-page **Power BI** analytics solution for monitoring organizational spend, approval bottlenecks, vendor/employee concentration, manager-level pending queues, and payment ageing.

> **Built with:** Microsoft Power BI Desktop · Power Query 

---

## Dashboard Preview

Upload screenshots of your three report pages to a `docs/` folder to display them directly here:

## Executive Summary
<img width="1216" height="732" alt="image" src="https://github.com/user-attachments/assets/e893f71b-ef6d-41aa-ac6f-c1395266af23" />

## Expense Analysis
 <img width="1213" height="729" alt="image" src="https://github.com/user-attachments/assets/c1879513-9305-4931-8310-0c6a434c6169" />

## Management Dashboard
 <img width="1189" height="733" alt="image" src="https://github.com/user-attachments/assets/04604fc5-7c09-4384-993f-dc98168084e7" />

---

## Executive Snapshot

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Total Expenses** | `373K` (`373,100`) | Across `20` recorded transactions |
| **Average Expense** | `18.66K` | Report average (`18,655.00` in detailed table) |
| **Approved Expense** | `180K` (`48.16%`) | Cleared spend |
| **Pending Expense** | `175K` (`47.01%`) | Nearly matches approved volume—key follow-up area |
| **Rejected Expense** | `18K` (`4.82%`) | Declined claims |

### Key Takeaways
- **Department concentration:** **IT** (`140.7K`), **Finance** (`74.0K`), and **Sales** (`70.2K`) account for the majority of spend, ahead of Procurement (`38.9K`), HR (`37.7K`), and Operations (`11.6K`).
- **Category drivers:** **Travel** (`108.5K`) and **Software** (`83.0K`) lead expense categories, followed by Hardware (`42.0K`) and Training (`33.5K`).
- **Monthly trajectory:** Spend rose from **January** (`141.7K`) to **February** (`196.2K`) before dropping to **March** (`35.2K`).
- **Geographic footprint:** **Hyderabad** (`77,000`), **Delhi** (`59,300`), **Bangalore** (`55,000`), and **Gurugram** (`48,000`) are the highest-spend locations.
- **Approval backlog:** Pending queues are heaviest under **Vikram Shah** (`63,700`) and **Raj Mehta** (`57,700`), with **Kavita Nair** (`32,000`) and **Amit Kumar** (`22,000`) next.

---

## Page-by-Page Breakdown

### 1. Executive Summary
- **Slicers:** `Year`, `Month`, `Department`, `Location`, `Manager`
- **KPI Cards:** Total Expenses, Total Transactions, Average Expenses, Approved Expense, Pending Expense, Rejected Expense
- **Visuals:** Monthly Expense Trend, Expenses by Status, Expense by Department, Expenses by Category, and Location-wise Expense Table

### 2. Expense Analysis
- **Top 10 Employees by Expense:** Ranked bar chart (`48.0K` down to `18.0K`, including tied values)
- **Top 10 Vendors by Expense:** Ranked area chart (`48.0K` down to `18.0K`)
- **Expense Analysis Data:** Granular table covering `Location`, `Department`, `ExpenseCategory`, `Sum of Amount` (`373,100`), and `Average_Expenses` (`18,655.00`)

### 3. Management Dashboard
- **Pending Expense by Manager:** Manager-level bar comparison of pending approvals
- **Ageing Analysis:** Donut view (`175K` center total) tracking `Above 30 Days` (`175,400`), `Above 60 Days` (`148,500`), and `Above 90 Days` (`28,000`)
- **Employee Management Data:** Transaction table with `Department`, `EmployeeName`, `Ageing`, `Location`, `Amount`, `PaymentStatus`, and `Status`

---

## Repository Structure

```text
Expense-management-dashboard/
├── Arockiya_victor_manager-financedata_CX-209.pbix
├── Data_Employee Expense & Finance Analytics.xlsx
├── Dashboard_Requirement-Employee_Expense_and_Finance_Analytics.xlsx
├── docs/
│   ├── executive-summary.png
│   ├── expense-analysis.png
│   └── management-dashboard.png
└── README.md
