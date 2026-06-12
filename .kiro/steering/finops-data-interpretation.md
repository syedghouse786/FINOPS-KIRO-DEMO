---
inclusion: fileMatch
fileMatchPattern: "*.csv"
---

# FinOps Data Interpretation Rules

When analyzing financial data (CSV, Excel, or tabular data), Kiro must follow these interpretation rules and business definitions.

## AR Data Column Definitions

| Column | Description | Format |
|--------|-------------|--------|
| Invoice_ID | Unique invoice identifier | INV-YYYY-NNN |
| Customer_Name | Legal entity name | Text |
| Customer_ID | Internal customer reference | CUST-NNN |
| Invoice_Date | Date invoice was issued | YYYY-MM-DD |
| Due_Date | Payment due date | YYYY-MM-DD |
| Amount_USD | Total invoice amount | Decimal, 2 places |
| Amount_Paid_USD | Amount received to date | Decimal, 2 places |
| Balance_Due_USD | Remaining unpaid amount | Decimal, 2 places |
| Status | Current invoice status | Paid/Overdue/Partial/Current |
| Payment_Terms | Agreed payment terms | Net 15/Net 30/Net 45/Net 60 |
| Days_Overdue | Days past due date (0 if current/paid) | Integer |
| Customer_Tier | Customer classification | Enterprise/Mid-Market/SMB |
| Region | Geographic region | US-East/US-West/EMEA/APAC |
| Sales_Rep | Assigned account representative | Text |
| Notes | Free-text case notes | Text |

## AP Data Column Definitions

| Column | Description | Format |
|--------|-------------|--------|
| Invoice_ID | Unique AP invoice identifier | AP-YYYY-NNN |
| Vendor_Name | Vendor legal entity name | Text |
| Vendor_ID | Internal vendor reference | VND-NNN |
| Days_Until_Due | Days remaining until due (negative = overdue) | Integer |
| Category | Expense category | Text |
| Cost_Center | Internal budget owner | Text |
| Approver | Person responsible for approval | Text |
| PO_Number | Purchase order reference | PO-NNNN |

## Status Definitions

- **Paid:** Full invoice amount received, balance = $0
- **Current:** Invoice issued, not yet past due date
- **Overdue:** Past due date with outstanding balance, no partial payment
- **Partial:** Some payment received but balance remains (Amount_Paid > 0 AND Balance_Due > 0)

## Customer Tier Definitions

- **Enterprise:** Annual contract value > $100,000 OR Fortune 500 company
- **Mid-Market:** Annual contract value $25,000 - $100,000
- **SMB (Small/Medium Business):** Annual contract value < $25,000

## Standard Calculations

**Days Sales Outstanding (DSO):**
```
DSO = (Total Accounts Receivable / Total Credit Sales) × Number of Days
```
For this dataset, use: Total Balance_Due / Total Amount_USD × 180 (6-month period)

**Aging Buckets:**
- Current: Not yet past due (Days_Overdue = 0, Status = Current)
- 1-30 days: Days_Overdue between 1 and 30
- 31-60 days: Days_Overdue between 31 and 60
- 61-90 days: Days_Overdue between 61 and 90
- 90+ days: Days_Overdue > 90

**Collection Rate:**
```
Collection Rate = (Amount_Paid_USD / Amount_USD) × 100
```

**Bad Debt Probability by Age:**
- 1-30 days overdue: ~5% probability of non-collection
- 31-60 days overdue: ~15% probability
- 61-90 days overdue: ~30% probability
- 90+ days overdue: ~50% probability

## Business Rules for Analysis

1. When summarizing data, always provide BOTH count and dollar amounts
2. Always separate "Current" (not yet due) from "Overdue" — never combine them as "unpaid"
3. When a customer has multiple invoices, aggregate their total exposure
4. Flag any single invoice > $100K as "material" regardless of status
5. When calculating totals, exclude Paid invoices from outstanding balance
6. Partial payments should show both the paid portion and remaining balance
7. Round all currency to nearest dollar in summaries, keep cents in detail views
