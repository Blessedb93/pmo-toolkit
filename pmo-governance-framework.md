# PMO Governance Framework (Template)

*Fictional example for "Northwind Transit Authority." Replace names, thresholds, and forums with your own.*

## 1. Purpose

Governance should help teams deliver work and manage risk, not slow them down. This framework defines who decides what, how decisions are escalated, and how leadership stays informed.

## 2. Governance tiers

| Tier | Forum | Members | Cadence | Decides |
|---|---|---|---|---|
| 1 | Executive Steering Committee | CFO, CIO, business sponsors | Monthly | Portfolio priorities, funding, scope changes above $250K, go/no-go for major releases |
| 2 | Portfolio Review Board | PMO lead, program managers, architecture, cybersecurity | Biweekly | Intake approvals, cross-project dependencies, changes $50K–$250K |
| 3 | Project Working Teams | Project manager, workstream leads, vendors | Weekly | Day-to-day delivery, risks within tolerance, changes under $50K |

## 3. Decision rights (RACI)

| Decision | Sponsor | PMO Lead | Project Manager | Architecture | Finance |
|---|---|---|---|---|---|
| Approve new project intake | A | R | C | C | C |
| Baseline schedule and budget | A | C | R | I | C |
| Approve design decisions | I | C | R | A | I |
| Change request over tolerance | A | R | R | C | C |
| Go/no-go for production | A | R | R | C | I |

*R = Responsible, A = Accountable, C = Consulted, I = Informed*

## 4. Tolerances and escalation

| Measure | Green | Amber (escalate to Tier 2) | Red (escalate to Tier 1) |
|---|---|---|---|
| Schedule variance | < 5% | 5–10% | > 10% or critical milestone at risk |
| Budget variance | < 5% | 5–10% | > 10% |
| Open high risks | 0–2 | 3–4 | 5+ or any unmitigated critical risk |
| Decisions overdue | 0 | 1–2 | 3+ or any blocking go-live |

## 5. Required artifacts

- Project charter and business case
- Integrated schedule with milestones and dependencies
- RAID log (risks, assumptions, issues, dependencies)
- Decision log with rationale and impacts
- Weekly status report and monthly executive summary
- Test plan, cutover plan, and go/no-go checklist

## 6. Reporting cadence

| Report | Audience | Frequency |
|---|---|---|
| Project status report | Tier 2 | Weekly |
| Portfolio dashboard | Tier 1 and Tier 2 | Monthly |
| Decision and escalation summary | Tier 1 | Before each steering meeting |
