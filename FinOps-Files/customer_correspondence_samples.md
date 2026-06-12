# Customer Correspondence Samples — FinOps Demo

These are sample customer emails/cases to use during the demo. Paste them into Kiro chat and ask it to draft responses, summarize, or suggest next steps.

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

### Demo Questions to Ask Kiro:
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

### Demo Questions to Ask Kiro:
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

### Demo Questions to Ask Kiro:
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

### Demo Questions to Ask Kiro:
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

### Demo Questions to Ask Kiro:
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

### Demo Questions to Ask Kiro:
- "Draft an apology email to our FedEx account rep explaining the late payment, taking responsibility, and assuring it won't happen again."
- "Write an internal process improvement recommendation to prevent approver OOO from causing payment delays in the future."
- "What's the business risk if FedEx downgrades our account? Estimate based on our shipping volume."

---

## Demo Tips for Correspondence Section

1. **Show versatility** — These samples cover inbound responses, outbound collections, internal escalations, and vendor management
2. **Ask follow-ups** — After Kiro drafts a response, ask "Make this more empathetic" or "Shorten this to 3 paragraphs" to show iterative refinement
3. **Cross-reference data** — Ask Kiro to pull context from the AR/AP CSVs while drafting responses (e.g., "Check this customer's payment history before I respond")
4. **Template generation** — Ask "Turn this into a reusable template with placeholders" to show how Kiro can create standard operating procedures
5. **Tone adjustment** — Demo the same email rewritten as "formal legal tone" vs. "friendly but firm" to show Kiro adapts to communication style
