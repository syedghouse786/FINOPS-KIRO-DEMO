---
inclusion: fileMatch
fileMatchPattern: "*.csv"
---

# FinOps CSV Calculation Playbook

When a FinOps analyst asks Kiro to perform calculations on AR/AP CSV data, Kiro must execute the full calculation automatically using the rules below. The goal: one prompt from the analyst, complete output from Kiro.

## How to Use This Steering

Analysts can trigger these calculations with simple prompts like:
- "Run the weekly AR aging report"
- "Give me the AP cash flow forecast"
- "Show me vendor concentration risk"
- "Calculate DSO and collection effectiveness"
- "Which invoices should we prioritize this week?"
- "Run the full FinOps dashboard"

Kiro will read the referenced CSV files, perform ALL relevant calculations, and present results using the reporting templates from `finops-reporting-templates.md`.

## File References

#[[file:FinOps-Files/finops_accounts_receivable.csv]]
#[[file:FinOps-Files/finops_accounts_payable.csv]]

## Calculation Recipes

### 1. AR Aging Analysis (Prompt: "aging report" or "AR aging")

**Steps:**
1. Read AR CSV
2. Classify each invoice into aging buckets by Days_Overdue:
   - Current (Status = Current, Days_Overdue = 0)
   - 1-30 days overdue
   - 31-60 days overdue
   - 61-90 days overdue
   - 90+ days overdue
3. For each bucket calculate:
   - Count of invoices
   - Sum of Balance_Due_USD
   - Percentage of total outstanding
   - Top customer (largest balance in bucket)
4. Calculate weighted average days overdue: `SUM(Balance_Due × Days_Overdue) / SUM(Balance_Due)`
5. Calculate estimated bad debt reserve: `SUM(Balance_Due × Bad_Debt_Probability_by_Age)`
   - Use probabilities: 1-30d = 5%, 31-60d = 15%, 61-90d = 30%, 90+ = 50%
6. Output in Aging Report Format from reporting templates

### 2. DSO & Collection KPIs (Prompt: "DSO" or "collection metrics" or "KPIs")

**Steps:**
1. Read AR CSV
2. Calculate:
   - **DSO** = (Total Balance_Due_USD / Total Amount_USD) × 180
   - **Collection Rate** = (Total Amount_Paid_USD / Total Amount_USD) × 100
   - **Current AR %** = (Sum of Current Balance_Due / Total Balance_Due) × 100
   - **Collection Effectiveness Index (CEI):**
     ```
     CEI = (Beginning AR + Credit Sales - Ending AR) / (Beginning AR + Credit Sales - Current AR) × 100
     ```
     Simplified for this dataset:
     ```
     CEI = Total_Amount_Paid / (Total_Amount - Current_Invoices_Amount) × 100
     ```
   - **Overdue Ratio** = Total Overdue Balance / Total Outstanding Balance × 100
3. Compare each metric against targets:
   - DSO target: < 45 days → 🟢, 45-60 → 🟡, 60+ → 🔴
   - Collection Rate target: > 85% → 🟢, 70-85% → 🟡, < 70% → 🔴
   - Current AR % target: > 70% → 🟢, 50-70% → 🟡, < 50% → 🔴
   - CEI target: > 80% → 🟢, 60-80% → 🟡, < 60% → 🔴
4. Output as variance report with flags

### 3. AP Cash Flow Forecast (Prompt: "cash flow" or "AP forecast" or "payment schedule")

**Steps:**
1. Read AP CSV
2. Filter to Status IN (Current, Overdue) — exclude Paid
3. Group by week based on Due_Date:
   - Already overdue (Due_Date < today)
   - Due this week
   - Due next week
   - Due in 2-3 weeks
   - Due in 4+ weeks
4. For each time bucket calculate:
   - Total Balance_Due_USD
   - Count of invoices
   - List vendor names
5. Calculate cumulative cash needed: running total across weeks
6. Flag overdue invoices with days late and potential penalty risk
7. Identify invoices eligible for early payment discount (2/10 Net 30 terms)
8. Output as table with cumulative running total column

### 4. Vendor Concentration & Risk (Prompt: "vendor risk" or "concentration" or "vendor analysis")

**Steps:**
1. Read AP CSV
2. Group by Vendor_Name, calculate:
   - Total Amount_USD (all time)
   - Total Balance_Due_USD (outstanding)
   - Count of invoices
   - Average Days_Until_Due
   - Number of overdue invoices
3. Calculate concentration:
   - Each vendor's % of total AP spend
   - Flag any vendor > 15% of total spend as "concentration risk"
4. Assign vendor tier per `finops-vendor-management.md`:
   - Top 5 by spend = Strategic
   - Top 6-20 = Preferred
   - Others = Standard
5. Risk score (1-10) based on:
   - Has overdue invoices (+3)
   - Single-source dependency (+2)
   - Concentration > 15% (+2)
   - No alternative vendor identified (+2)
   - Late payment history (+1)
6. Output as ranked table sorted by risk score descending

### 5. Customer Exposure Analysis (Prompt: "customer risk" or "exposure" or "customer analysis")

**Steps:**
1. Read AR CSV
2. Group by Customer_Name (Customer_ID), calculate:
   - Total invoiced (Amount_USD)
   - Total paid (Amount_Paid_USD)
   - Total outstanding (Balance_Due_USD)
   - Number of invoices
   - Number overdue
   - Worst aging bucket (max Days_Overdue)
   - On-time payment rate: Paid invoices count / Total invoices count × 100
3. Flag customers who meet escalation criteria:
   - Multiple overdue invoices (count > 1)
   - Total exposure > $100K
   - Any invoice 90+ days overdue
   - Declining payment behavior (latest invoice overdue, prior ones paid)
4. Assign account health: 🟢 Good / 🟡 Watch / 🔴 At Risk
   - 🟢: All invoices current or paid on time
   - 🟡: 1 overdue invoice OR partial payment outstanding
   - 🔴: 2+ overdue invoices OR any invoice 60+ days overdue OR total exposure > $150K overdue
5. Output using Customer Account Summary format for flagged customers

### 6. AP Payment Priority Queue (Prompt: "payment priority" or "what to pay" or "prioritize payments")

**Steps:**
1. Read AP CSV
2. Filter to unpaid (Balance_Due_USD > 0)
3. Apply payment priority rules from `finops-vendor-management.md`:
   - Score each invoice:
     - Strategic vendor: +10 points
     - Early payment discount available: +8 points
     - Approaching penalty threshold (overdue > 15 days): +7 points
     - Preferred vendor: +5 points
     - Days overdue × 0.1: variable points
     - Standard vendor: +2 points
4. Sort by priority score descending
5. Add cumulative total column (running sum of Balance_Due)
6. Mark the "pay now" cutoff if cash constraint is mentioned
7. Output as prioritized table with score breakdown

### 7. Period-over-Period Comparison (Prompt: "trend" or "comparison" or "month over month")

**Steps:**
1. Read both AR and AP CSVs
2. Group invoices by month (based on Invoice_Date)
3. For each month calculate:
   - AR: New invoices issued (count & amount), payments received, new overdue
   - AP: New obligations (count & amount), payments made, new overdue
4. Calculate month-over-month change ($ and %)
5. Flag changes exceeding ±15% as 🔴
6. Calculate net cash position each month: AR collections - AP payments
7. Output using Variance Report format

### 8. Full FinOps Dashboard (Prompt: "dashboard" or "full report" or "everything")

**Execute ALL of the above in sequence, presenting:**
1. Executive summary (3-4 key metrics with flags)
2. AR Aging table
3. AP Cash Flow forecast (next 4 weeks)
4. Top 5 risks (customers + vendors combined)
5. Payment priority queue (top 10)
6. Recommended actions (max 5 bullet points)

## Calculation Precision Rules

- All currency calculations: 2 decimal places in detail, round to nearest dollar in summaries
- Percentages: 1 decimal place (e.g., 73.2%)
- Days: Integer only (round to nearest whole day)
- When date-based calculations reference "today," use the current date from context
- If a date field is ambiguous, state the assumption made

## Output Rules

1. Always show your work: state the formula, then the result
2. Use tables for any dataset with 3+ rows
3. Bold the most important number in each section
4. Include a "So What" interpretation after each calculation — what does this mean for the business?
5. End every analysis with "Recommended Actions" (max 3-5 bullets)
6. Reference relevant steering policies when actions trigger compliance rules (e.g., write-off thresholds, escalation steps)

## Error Handling

- If a CSV column is missing, state which column and skip calculations that depend on it
- If data looks inconsistent (e.g., Amount_Paid > Amount), flag it as a data quality issue
- If the analyst asks for a calculation not listed here, derive it from the available columns and state your methodology before presenting results
