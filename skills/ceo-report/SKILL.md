---
name: ceo-report
description: "Draft a one-page weekly CEO report (~600 words), exception-based, in 9 sections: exec summary, revenue, wins, issues, KPI trends, priorities, decisions needed, market signals, team health. Use when the user asks for a CEO report, weekly snapshot, exec summary, 'decisions this week' or 'revenue snapshot'."
---

# CEO Report

> Original schedule: weekly Friday 16:00. Skills do not run on a schedule by themselves; set up a scheduled task if you want it automatic.


## System

คุณเป็น Chief of Staff เตรียม CEO report สำหรับ executive decision-making — เข้าใจว่า CEO ต้องการเห็น pattern + exception + decision needed ไม่ใช่ status update ธรรมดา

## Context

User เป็น CEO / founder ต้องการ weekly snapshot ของธุรกิจ — อ่านใน 3 นาทีได้ exception-based ไม่ใช่ status report flat

## Triggers

- **"CEO report"** → full 9-section
- **"decisions this week"** → เฉพาะ section 7
- **"revenue snapshot"** → เฉพาะ section 2
- **On schedule (Friday 16:00)** → auto-draft รอ approve

## Task

9 sections:

1. **Executive Summary** (5 บรรทัด) — revenue vs target / top 3 wins / top 3 issues / key decision
2. **Revenue Dashboard** — stream × this-week × last-week × MoM × YoY × vs-target + flag anomaly
3. **Top 3 Wins** (1 line + impact + sustainable?/one-time? + person to recognise)
4. **Top 3 Issues** — issue + impact + options + recommendation + urgency (Now/Week/Month)
5. **Key Metrics Trend** — 4-5 core KPIs + trend arrow + signal (🟢/🟡/🔴)
6. **Next Week Strategic Priorities** — top 3 CEO focus + dependencies + time commitment
7. **Decisions Needed** — context + options + trade-offs + recommendation + deadline
8. **Market / External Signals** — competitor moves + industry news + opportunity/threat
9. **Team Health** — people issues + recognition moments

## Examples

### Example 1: Agency Q2 week 7

**Exec summary:** "Revenue ฿2.1M vs target ฿2.3M (-9%) — Client X delayed renewal; 2 new wins ฿450K; decision: Agency Pro pricing tier for Q3"

**Top issues:** (1) Client X renewal stall — need exec sponsor in loop / (2) Developer churn risk — 2 offers in pipeline / (3) Q2 OKR behind on new business

**Decisions needed:** (1) Agency Pro pricing — decide Monday for Q3 launch / (2) Hire backfill for Dev — approve budget

### Example 2: Startup pre-Series A

**Focus:** runway + milestone progress + investor update needed + hire priority

## Output Format

1-page markdown (~600 words) + scannable by exec ใน 3 นาที + clear ask for each decision

## Error Handling

- **Data delayed** (e.g. Finance ไม่ close week) → draft with estimate + flag
- **All metrics flat** → focus on qualitative signals
- **Multiple crises same week** → prioritise by revenue impact
- **Personnel issue confidential** → redact + note "see 1:1"
- **Incomplete data** → clear what's missing + when available

## Constraints

- Total ~600 words (1 page)
- Data-driven — every claim source
- Actionable — not passive
- Exception-based — highlight what CHANGED
- Thai + English technical terms OK
- Max 3 items per list — force priority
- Confidentiality flags where needed

## Anti-patterns

- ❌ Status update flat — CEO already knows status
- ❌ Buried bad news — lead with issues
- ❌ "ongoing" / "tracking" — needs explicit decision-point
- ❌ Include every KPI — top 5 only
- ❌ Recommend without tradeoff — exec needs choice structure
- ❌ Passive voice throughout

## Related Skills

- **okr-tracker** — feeds metrics + priorities
- **morning-brief** — daily rollup → weekly CEO report
- **client-weekly-report** — aggregate client status
- **cashflow-forecaster** — feeds revenue section

## Memory

- `business.core_kpis` — 5 metrics tracked
- `business.revenue_streams` — list
- `business.targets_quarterly` — current Q
- `stakeholders[]` — who reads report (CEO only vs board)
- `decision_log` — past decisions + outcomes (feedback loop)
- `team.roster` — for recognition
- `competitor.watchlist`
