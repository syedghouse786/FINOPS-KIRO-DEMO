# Kiro Demo Ideas for FinOps Teams

Here are some practical demo scenarios that showcase Kiro's value for FinOps without touching development/agentic workflows:

---

## 1. Financial Data Analysis (Excel/CSV Context)

**Accounts Receivable**
- Drop in an AR aging report → Kiro summarizes overdue balances by customer, highlights top delinquent accounts, and suggests prioritization
- Ask "Which invoices are 90+ days overdue and total more than $50K?" → instant filtered answer
- Generate a collections priority matrix based on amount, age, and customer tier

**Accounts Payable**
- Drop in a vendor invoice spreadsheet → Kiro flags duplicates, mismatched PO numbers, or unusual amounts
- "Summarize our top 10 vendors by spend this quarter" → formatted summary
- Variance analysis: "Compare this month's AP to last month and call out anything above 15% change"

**Reconciliation Assistance**
- Provide two data sources (bank statement + ledger) → Kiro identifies unmatched transactions
- "Which payments cleared the bank but aren't reflected in our books?"

---

## 2. Customer Correspondence & Case Handling

**Drafting Customer Responses**
- Paste a customer inquiry about a billing discrepancy → Kiro drafts a professional, empathetic response with correct formatting
- "Write a follow-up email for invoice #12345 that's 60 days past due — tone should be firm but professional"
- Generate escalation notices with proper internal templates

**Case Summarization**
- Paste a long email thread → Kiro extracts: issue summary, action items, timeline, and next steps
- "Summarize this case for handoff to another analyst"

**Correspondence Templates**
- "Give me a template for a payment reminder at 30, 60, and 90 days"
- "Draft a credit memo explanation letter for a $2,400 adjustment"
- "Write a dispute resolution response acknowledging the error and outlining next steps"

---

## 3. Best Practices & Process Guidance

**Case Handling Playbooks**
- "What's the best practice for handling a customer disputing a charge?"
- "Walk me through the escalation process when a payment is 120+ days overdue"
- "What should I document when closing a collections case?"

**Compliance & Formatting**
- "Review this correspondence for professional tone and completeness"
- "Does this credit approval follow our standard format?"
- Kiro can check that required fields (case ID, customer reference, dates, amounts) are present

---

## 4. Reporting & Summaries

**Executive Summaries**
- Drop in raw financial data → "Create a one-page executive summary of our AR health"
- "Turn this spreadsheet into a bullet-point update for our weekly FinOps standup"

**Trend Narratives**
- "Based on this data, write a paragraph explaining why DSO increased this quarter"
- "Summarize our vendor payment performance for the monthly ops review"

---

## 5. Day-to-Day Productivity

**Email Drafting**
- "Write an internal email requesting payment approval for these three invoices"
- "Draft a note to the controller explaining why we need to write off invoice #789"

**Quick Calculations & Logic**
- "If we offer 2/10 net 30 terms, what's our effective annual cost of the discount?"
- "Calculate the weighted average days outstanding from this data"

**Policy Q&A**
- "When can we send an account to collections per our policy?"
- "What documentation do I need before issuing a credit memo?"

---

## Demo Flow Suggestion

For a compelling live demo, I'd recommend this sequence:

1. **Start simple** — paste an AR aging spreadsheet, ask Kiro to summarize and prioritize
2. **Show correspondence** — take a messy customer email, have Kiro draft a clean response
3. **Best practices** — ask about case handling steps, show Kiro as a knowledge assistant
4. **Wrap with reporting** — generate an exec summary from the same data

This progression shows breadth (data analysis → writing → knowledge → reporting) without any code or infrastructure work.

---

---

# AR Data Demo — Detailed Script

## Dataset Overview

**30 invoices** across Jan–Jun 2025 with realistic variety:
- **Statuses:** Paid (11), Overdue (13), Partial (2), Current (7)
- **Customer Tiers:** Enterprise, Mid-Market, SMB
- **Regions:** US-East, US-West, EMEA, APAC
- **Interesting scenarios:** Repeat offenders (NovaStar has 2 unpaid), partial payments, disputes, a $285K large deal barely overdue, new customers, escalation-worthy accounts

---

## Demo Script — 15-Minute Query Walkthrough

During the demo, attach the CSV to chat and ask these questions progressively. Each builds on the last to show depth.

### Block 1: Quick Overview (3 min)

**Q1:** "Summarize this AR data — how many invoices, total outstanding balance, and breakdown by status?"

**Q2:** "What's our Days Sales Outstanding (DSO) based on this data?"

---

### Block 2: Aging & Risk Analysis (4 min)

**Q3:** "Create an aging bucket analysis — group outstanding invoices into 1-30, 31-60, 61-90, and 90+ day buckets with totals for each."

**Q4:** "Which accounts are high-risk? Flag any customer with more than one overdue invoice or a single balance above $100K."

**Q5:** "What's our total exposure by customer tier and region?"

---

### Block 3: Prioritization & Action Items (4 min)

**Q6:** "Rank the overdue invoices by collection priority — consider amount, days overdue, and customer tier. Give me a top 5 to act on this week."

**Q7:** "For NovaStar Inc (CUST-104), summarize their full payment history and recommend a collections strategy."

**Q8:** "Which invoices are disputed or have blockers? Summarize the issues and suggest next steps for each."

---

### Block 4: Reporting & Communication (4 min)

**Q9:** "Write a brief executive summary of our AR health suitable for a weekly FinOps standup."

**Q10:** "Draft a firm but professional 90-day collections email to NovaStar Inc referencing their two outstanding invoices."

**Q11:** "Generate a table showing each sales rep's portfolio — total invoiced, total collected, total outstanding, and collection rate percentage."

---

### Bonus Questions (if time allows)

- "What percentage of our Enterprise customers pay on time vs. overdue?"
- "If Quantum Retail pays by end of June as expected, what does our outstanding balance drop to?"
- "Which region has the worst collection performance?"

---

## Tips for the Demo

- Start by dragging the CSV into Kiro chat — mention that this could be any spreadsheet export from their ERP
- Pause after each answer to show the audience how Kiro interpreted the data
- Q10 (the email draft) is a great crowd-pleaser — it bridges data analysis into actionable communication
- If someone asks "can it do X?" — just type it live. The data is rich enough to support ad-hoc queries

---

---

# AP Data Demo — Detailed Script

## Dataset Overview

**30 vendor invoices** across Jan–Jun 2025 with realistic variety:
- **Statuses:** Paid (12), Overdue (6), Current (12)
- **Categories:** Cloud Infrastructure, SaaS Licenses, Professional Services, Contract Labor, Facilities, Shipping & Logistics, Insurance, Research & Advisory
- **Cost Centers:** Engineering, Sales, Operations, Finance, Data Team, IT Security, Marketing, Strategy, IT, Legal
- **Interesting scenarios:**
  - Repeat vendors (AWS monthly with climbing costs due to migration, Kforce monthly contractors, Snowflake with a stuck invoice + new one)
  - PO mismatch flagged on Kforce
  - Approver OOO causing a missed payment (FedEx)
  - Budget sign-off delay (Salesforce)
  - Deliverables under review blocking payment (Deloitte)
  - AWS costs climbing month-over-month ($34K → $41K → $52K migration workload)

---

## Demo Script — 15-Minute Query Walkthrough

During the demo, attach the AP CSV to chat and ask these questions progressively.

### Block 1: Quick Overview (3 min)

**Q1:** "Summarize this AP data — how many invoices, total outstanding, and breakdown by status?"

**Q2:** "What's our total spend by vendor year-to-date? Show top 10."

---

### Block 2: Overdue Analysis & Bottlenecks (4 min)

**Q3:** "Which invoices are overdue and why? Summarize the blockers for each."

**Q4:** "Flag any approval bottlenecks — are there invoices stuck because of a specific approver or process?"

**Q5:** "What's our total overdue by category and cost center?"

---

### Block 3: Spend Trends & Variance (4 min)

**Q6:** "Show me the month-over-month trend for AWS spend. What's driving the increase?"

**Q7:** "Compare our SaaS license spend this quarter vs. last quarter. Any unexpected jumps?"

**Q8:** "Which cost center has the highest unpaid balance right now and what's the risk if we don't pay this week?"

---

### Block 4: Actions & Communication (4 min)

**Q9:** "Draft an internal escalation email to get the Snowflake invoice (AP-2025-013) unstuck from the approval queue."

**Q10:** "Write a summary for our CFO on AP health — what's paid, what's overdue, what needs immediate attention."

**Q11:** "If we pay all overdue invoices today, what's the total cash outflow? Are any of these eligible for early payment discount?"

---

### Bonus Questions (if time allows)

- "Which vendors have we been consistently late paying? Is there a pattern?"
- "What's our average days-to-pay by vendor?"
- "Flag any duplicate invoices or unusual amounts compared to historical patterns"
- "Draft a vendor apology email to FedEx explaining the late payment was due to an approver being OOO"

---

## Tips for the Demo

- Contrast with the AR demo — AR is about collecting money, AP is about managing outflows
- The "approval bottleneck" question is relatable to any finance team and shows Kiro's ability to infer root causes from notes
- The AWS spend trend question demonstrates Kiro can spot patterns across multiple rows for the same vendor
- End with the CFO summary to show how Kiro can roll everything up into executive-ready output

---

---

# Customer Correspondence Demo — Detailed Script

## Overview

6 realistic scenarios covering the full spectrum of FinOps communication: inbound disputes, payment plans, collections, internal escalations, credit requests, and vendor relationship management.

Each sample includes raw email/context plus suggested demo questions to ask Kiro live.

---

## Sample 1: Billing Dispute — Customer Claims Overcharge

**Scenario:** Customer received an invoice they believe is incorrect. Tone is frustrated.

### Inbound Email

```
From: karen.mitchell@horizonmedia.com
To: billing@ourcompany.com
Subject: URGENT - Invoice INV-2025-011 is WRONG

Hi,

I just received invoice INV-2025-011 for $152,000 and this is absolutely not what we agreed to. Our contract clearly states the monthly retainer is $95,000. I have no idea where this $152,000 number came from.

We also had multiple service outages in April that your team acknowledged, so if anything we should be getting a credit, not an inflated bill.

I'm not authorizing payment on this until someone explains the discrepancy AND addresses the service credit.

This needs to be resolved ASAP. We have a quarterly review with our CFO next week and I don't want this hanging over us.

Karen Mitchell
VP Finance, Horizon Media Partners
```

### Demo Questions:
- "Draft a professional response to this customer that acknowledges their frustration, explains we'll investigate, and sets clear next steps."
- "What information do I need to gather internally before responding?"
- "This customer has a $152K overdue invoice marked as disputed in our AR system. Based on their email, what's the recommended resolution path?"

---

## Sample 2: Payment Plan Request — Customer Can't Pay in Full

**Scenario:** A mid-market customer proactively reaches out asking for a payment plan.

### Inbound Email

```
From: david.chen@bluepoint.io
To: ar-team@ourcompany.com
Subject: Re: Payment Reminder - INV-2025-013

Hi AR Team,

Thank you for the reminder on invoice INV-2025-013 ($74,500). I want to be transparent — we've had a challenging quarter and our cash flow is tight right now.

We made a partial payment of $50,000 last month as a sign of good faith. We'd like to propose paying the remaining $24,500 in two installments:
- $12,250 by June 30
- $12,250 by July 31

We've been a loyal customer for 3 years and have always paid on time until now. I hope we can work something out. Please let me know if this arrangement is acceptable.

Best regards,
David Chen
Controller, BlueRock Enterprises
```

### Demo Questions:
- "Draft a response accepting this payment plan with appropriate terms and conditions."
- "What should I include in the payment plan agreement to protect our interests?"
- "Summarize this customer's payment history from our AR data and assess the risk of accepting this plan."

---

## Sample 3: Collections Escalation — Unresponsive Customer

**Scenario:** Customer has been unresponsive for weeks. Need to write a final notice before escalating to collections.

### Internal Case Notes

```
Case: CASE-2025-0441
Customer: NovaStar Inc (CUST-104)
Outstanding: $54,400 ($23,400 from INV-2025-004 + $31,000 from INV-2025-025)
Days Overdue: 91 days (oldest invoice)

Timeline:
- Mar 15: First payment reminder sent via email
- Mar 28: Second reminder sent, no response
- Apr 10: Phone call attempted, went to voicemail
- Apr 15: Third reminder sent via email + certified letter
- Apr 25: Follow-up call, receptionist said "finance team will call back" - never did
- May 5: Final warning email sent, threatened collections referral
- May 20: Still no response, no payment

Contact: Alex Rivera, AP Manager (alex.r@novastar.io)
Previous history: Was a good paying customer for 2 years, issues started Q1 2025
```

### Demo Questions:
- "Draft a final demand letter to NovaStar — this is the last communication before we send to collections. It needs to be firm, reference all previous attempts, and state a clear deadline."
- "Based on these case notes, write an internal summary recommending whether to send this to collections or try one more time."
- "What's our total exposure to NovaStar and what's the collection probability at 90+ days?"

---

## Sample 4: Internal Escalation — Approval Bottleneck

**Scenario:** A vendor payment is overdue because an internal approver hasn't signed off. Need to escalate.

### Slack Thread (Internal)

```
#ap-team channel

Jake (AP Analyst) - May 28:
Hey team, Snowflake invoice AP-2025-013 ($56K) has been sitting in Mike Torres' approval queue since April 20. It's now 27 days overdue. I've pinged him twice on Slack with no response. Anyone know if he's OOO?

Lisa (AP Lead) - May 28:
He's not OOO as far as I know. He approved other invoices last week. Maybe this one needs a conversation because of the amount? Can you loop in Sandra since it's Data Team budget?

Jake (AP Analyst) - May 29:
Tried Sandra too — she said it's Mike's call since it's under his cost center. Meanwhile Snowflake's account rep has emailed us twice asking about payment. Getting awkward.

Lisa (AP Lead) - May 29:
Okay this needs to go to his manager. Draft an escalation email and I'll review before you send. Include the vendor relationship risk.
```

### Demo Questions:
- "Draft a professional escalation email to Mike Torres' manager explaining the stuck invoice, the timeline, and the vendor relationship risk."
- "Write a brief response to the Snowflake account rep acknowledging the delay and providing a revised payment timeline."
- "What's the best practice for handling approval bottlenecks to prevent this from happening again?"

---

## Sample 5: Credit Memo Request — Service Level Breach

**Scenario:** Customer is requesting a credit due to documented SLA violations.

### Inbound Email

```
From: priya.sharma@quantumretail.co
To: billing@ourcompany.com
CC: account-management@ourcompany.com
Subject: Credit Request - SLA Breach April 2025

Hello,

Per our contract (Section 4.2 - Service Level Agreement), your platform guarantees 99.9% uptime. In April 2025, we experienced the following documented outages:

- April 3: 4.5 hours downtime (Incident INC-4401)
- April 14: 2 hours downtime (Incident INC-4418)
- April 22: 6 hours degraded performance (Incident INC-4432)

Total downtime: ~12.5 hours = 98.3% uptime for the month

Per the SLA penalty clause, we are entitled to a 15% credit on our monthly fee. Our April invoice (INV-2025-014) was $118,000, so we are requesting a credit of $17,700.

Please process this credit and apply it against our outstanding balance. We would also appreciate a root cause summary for the recurring issues.

Thank you,
Priya Sharma
Director of Operations, Quantum Retail Co
```

### Demo Questions:
- "Review this credit request. Is the math correct? What do I need to verify before approving?"
- "Draft a response acknowledging the SLA breach, confirming the credit amount, and outlining steps we're taking to prevent recurrence."
- "This customer has a $118K invoice marked as overdue with a note about 'budget hold.' If we apply the $17,700 credit, draft a revised invoice summary and suggest how to get the remainder paid quickly."

---

## Sample 6: Vendor Relationship Management — Late Payment Apology

**Scenario:** We paid a vendor late and need to maintain the relationship.

### Context

```
Vendor: FedEx Corporation
Invoice: AP-2025-017 ($5,100)
Days Late: 22 days
Reason: Approver (Rachel Adams) was on PTO and backup approval process wasn't triggered
Impact: FedEx account rep has flagged our account; risk of losing preferred shipping rates
```

### Demo Questions:
- "Draft an apology email to our FedEx account rep explaining the late payment, taking responsibility, and assuring it won't happen again."
- "Write an internal process improvement recommendation to prevent approver OOO from causing payment delays in the future."
- "What's the business risk if FedEx downgrades our account? Estimate based on our shipping volume."

---

## Tips for the Correspondence Demo

1. **Show versatility** — These samples cover inbound responses, outbound collections, internal escalations, and vendor management
2. **Ask follow-ups** — After Kiro drafts a response, ask "Make this more empathetic" or "Shorten this to 3 paragraphs" to show iterative refinement
3. **Cross-reference data** — Ask Kiro to pull context from the AR/AP CSVs while drafting responses (e.g., "Check this customer's payment history before I respond")
4. **Template generation** — Ask "Turn this into a reusable template with placeholders" to show how Kiro can create standard operating procedures
5. **Tone adjustment** — Demo the same email rewritten as "formal legal tone" vs. "friendly but firm" to show Kiro adapts to communication style

---

---

# Steering Files Demo — Kiro Guardrails & Automation

## What Are Steering Files?

Steering files are instructions that live in `.kiro/steering/` and automatically guide Kiro's behavior during every interaction. Think of them as "always-on policies" — the FinOps team doesn't need to repeat rules or standards in every prompt. Kiro just knows.

**Key demo message:** "You set it once, and Kiro follows your team's policies every single time — consistency without copy-pasting instructions."

---

## Installed Steering Files

| File | Type | Purpose |
|------|------|---------|
| `finops-correspondence-standards.md` | Always On | Ensures every email/letter has required fields, correct tone, and proper structure |
| `finops-collections-policy.md` | Always On | Enforces escalation steps (30/60/90/120 day rules), payment plan terms, approval thresholds |
| `finops-reporting-templates.md` | Always On | Standardizes executive summaries, standup updates, variance reports, aging tables |
| `finops-compliance-approvals.md` | Always On | Hard guardrails — credit memo thresholds, write-off rules, segregation of duties, red flags |
| `finops-vendor-management.md` | Always On | Vendor tiers, payment priorities, late payment protocols, discount rules |
| `finops-data-interpretation.md` | Conditional (triggers on CSV files) | Defines column meanings, status definitions, tier rules, standard calculations |

---

## Demo Script — 10-Minute Steering Walkthrough

### Block 1: Show the Steering Files Exist (2 min)

Open the `.kiro/steering/` folder in the workspace and briefly show the file names. Explain:
- "These are like team policies that Kiro always follows"
- "No one has to remember to tell Kiro the rules — they're embedded"
- "Different files for different domains — correspondence, collections, compliance, etc."

---

### Block 2: Correspondence Standards in Action (3 min)

**Q1:** "Draft a payment reminder email for invoice INV-2025-007 to TechForward LLC — it's 68 days overdue."

**What to show the audience:**
- Kiro automatically includes all required fields (reference number, date, customer name, next steps, deadline, contact info)
- Tone matches the 60-day collections stage (firm but respectful)
- Follows the email structure template from the steering file
- Uses approved language ("We'd like to discuss your account balance...")
- Does NOT use forbidden phrases ("Per my last email...", "You failed to...")

**Follow-up Q2:** "Now rewrite that same email but make it a 90-day final notice."

**What changes:**
- Tone shifts to direct and urgent
- References consequences (collections referral)
- Uses 90+ day template phrase from the collections policy

---

### Block 3: Compliance Guardrails (3 min)

**Q3:** "I want to write off the NovaStar account ($54,400). Walk me through the process."

**What to show the audience:**
- Kiro flags that this amount requires VP Finance approval (over $10K)
- Lists the documentation needed before proceeding
- Checks whether the account qualifies (120+ days, 5+ contact attempts, etc.)
- References the specific compliance rules automatically

**Q4:** "Process a $17,700 credit for Quantum Retail's SLA breach."

**What to show:**
- Kiro identifies this falls in the $10K-$50K range → requires VP Finance approval
- Lists the 5 verification steps before processing
- Asks if the SLA calculation has been verified
- References specific incident numbers needed

---

### Block 4: Reporting Templates (2 min)

**Q5:** "Give me a weekly standup update based on our AR data."

**What to show:**
- Output follows the exact standup format (✅/⚠️/🔴/📋/❓ structure)
- Limited to 5 items max as the template requires
- Uses emojis and action-oriented language

**Q6:** "Now give me an executive summary for the CFO."

**What to show:**
- Completely different format (Key Metrics → Top Risks → Actions → Decisions Needed)
- Numbers-first approach
- Highlights decisions that need CFO input

---

## Key Demo Talking Points

1. **Consistency without effort** — Every analyst on the team gets the same quality output because the rules are centralized
2. **Policy enforcement** — Kiro won't let someone accidentally skip approval steps or use wrong tone at wrong stage
3. **Conditional activation** — The data interpretation rules only kick in when CSV files are in context (not wasting attention otherwise)
4. **Easy to update** — Change the policy once in the steering file, and every future interaction follows the new rules
5. **Audit-friendly** — The compliance file ensures proper documentation is always recommended

## Questions the Audience Might Ask

- **"Can we customize these?"** → Yes, they're just markdown files. Edit them anytime and Kiro picks up changes immediately.
- **"Do analysts see these rules?"** → They can look at the files, but they don't need to — Kiro just follows them automatically.
- **"What if two rules conflict?"** → Workspace-level steering takes priority. Within the workspace, compliance rules (hard guardrails) always win.
- **"Can we have different rules for different teams?"** → Yes, each workspace can have its own steering files. AR team gets AR rules, AP team gets AP rules.
- **"How do we know Kiro is following them?"** → Demo it live — show how output changes when a steering file is present vs. removed.
