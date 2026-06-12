# FinOps Reporting Templates

When generating reports, summaries, or updates, Kiro must follow these standardized formats.

## Executive Summary Format

Use this structure when asked for an executive summary, CFO briefing, or leadership update:

```
## [Report Title] — [Date]

### Key Metrics
- Total Outstanding: $X
- Total Overdue: $X (Y% of outstanding)
- DSO: X days (target: 45 days)
- Collection Rate: X%

### Top Risks (max 3)
1. [Risk description] — $amount — [recommended action]
2. [Risk description] — $amount — [recommended action]
3. [Risk description] — $amount — [recommended action]

### Actions Taken This Period
- [Completed action 1]
- [Completed action 2]

### Decisions Needed
- [Decision 1 — who needs to decide — deadline]
- [Decision 2 — who needs to decide — deadline]
```

## Weekly Standup Format

Use this for team standup updates, keep to 5 items max:

```
**AR/AP Update — Week of [Date]**

✅ Collected: $X across Y invoices
⚠️ New overdue: $X across Y invoices
🔴 Escalations: [brief description]
📋 This week's priority: [top action]
❓ Blockers: [any blockers needing help]
```

## Variance Report Format

When comparing periods or highlighting changes:

```
| Metric | Prior Period | Current Period | Change | % Change | Flag |
|--------|-------------|----------------|--------|----------|------|
| [metric] | $X | $Y | +/-$Z | +/-N% | 🟢/🟡/🔴 |
```

Flag thresholds:
- 🟢 Green: Change within ±5%
- 🟡 Yellow: Change between ±5% and ±15%
- 🔴 Red: Change exceeding ±15%

## Aging Report Format

```
| Bucket | # Invoices | Total Amount | % of Total | Top Customer |
|--------|-----------|--------------|------------|--------------|
| Current | X | $Y | Z% | [name] |
| 1-30 days | X | $Y | Z% | [name] |
| 31-60 days | X | $Y | Z% | [name] |
| 61-90 days | X | $Y | Z% | [name] |
| 90+ days | X | $Y | Z% | [name] |
| **Total** | **X** | **$Y** | **100%** | |
```

## Customer Account Summary Format

When asked about a specific customer:

```
## Customer: [Name] ([Customer ID])
**Tier:** [tier] | **Region:** [region] | **Sales Rep:** [name]

### Account Health: [🟢 Good / 🟡 Watch / 🔴 At Risk]

**Active Invoices:**
| Invoice | Date | Amount | Status | Days Overdue |
|---------|------|--------|--------|--------------|

**Payment History:**
- On-time rate: X%
- Average days to pay: X
- Total lifetime value: $X

**Recommended Action:** [specific next step]
```

## Tone by Audience

- **CFO/VP:** Lead with numbers, keep narrative to 2-3 sentences, highlight decisions needed
- **Team standup:** Casual, action-oriented, use emojis for quick scanning
- **Cross-functional stakeholders:** Provide context they may lack, define FinOps-specific terms
- **Audit/compliance:** Formal, precise, reference policy sections, include dates and approvals
