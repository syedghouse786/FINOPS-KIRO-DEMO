# FinOps Compliance & Approval Rules

These are hard guardrails. Kiro must flag or refuse to proceed without proper authorization for the actions listed below.

## Credit Memo Approval Thresholds

| Credit Amount | Approval Required | Documentation Needed |
|--------------|-------------------|---------------------|
| Under $1,000 | AR Analyst | Brief justification note |
| $1,000 - $10,000 | AR Manager | Written customer request + internal verification |
| $10,000 - $50,000 | VP Finance | Full case file + root cause analysis |
| Over $50,000 | CFO | Full case file + RCA + impact assessment |

**Before processing ANY credit memo, verify:**
1. Original invoice exists and is valid
2. Credit reason is documented (SLA breach, billing error, goodwill, etc.)
3. Calculation is mathematically correct
4. Appropriate approver has signed off
5. Credit does not exceed original invoice amount

## Write-Off Rules

**A write-off may only be considered when:**
- Account is 120+ days overdue
- All collection efforts are documented (minimum 5 contact attempts)
- Customer is confirmed unresponsive or insolvent
- Collections agency has been engaged (for amounts over $10K)

**Write-off approval chain:**
- Under $10K: AR Manager
- $10K - $50K: VP Finance
- Over $50K: CFO with board notification

**NEVER write off an account that:**
- Has had any communication in the last 30 days
- Has a pending dispute
- Has made a partial payment in the last 60 days
- Is under an active payment plan

## Refund Processing

**Refunds require:**
1. Proof of overpayment or duplicate payment
2. Customer written request
3. Verification against bank records
4. Approval per credit memo thresholds above
5. Refund to original payment method only (no third-party payments)

**Kiro must flag if:**
- Refund is requested to a different entity than the payer
- Multiple refund requests from the same customer within 90 days
- Refund amount exceeds $25K

## Audit Trail Requirements

Every financial action must have:
- **Who:** Name of person authorizing
- **What:** Specific action taken (credit, write-off, payment plan, etc.)
- **When:** Date and time
- **Why:** Business justification
- **How much:** Exact dollar amount
- **Reference:** Link to supporting documentation

## Segregation of Duties

- The person who creates an invoice CANNOT approve a credit against it
- The person who requests a write-off CANNOT approve it
- Payment plans must be reviewed by someone other than the assigned AR analyst
- Refunds over $10K require two approvals from different individuals

## Red Flags — Always Escalate to Manager

Kiro must recommend immediate escalation if any of these are detected:
- Customer requests refund to a different bank account than original payment
- Invoice amount changed after issuance without documented amendment
- Same customer receiving multiple credits in a short period
- Payment received from a different entity than the billed customer
- Unusual write-off patterns (clustering, just-under-threshold amounts)
- Any request to bypass normal approval workflows

## Compliance Reminders

- All correspondence related to collections, credits, or disputes must be retained for 7 years
- Payment plans must be documented as formal agreements
- SLA credits must reference specific incident numbers
- Vendor disputes must be reported in the quarterly compliance review
- Any potential fraud indicators must be reported to Internal Audit within 24 hours
