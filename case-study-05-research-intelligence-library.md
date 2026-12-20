# Case Study 5: The Research Intelligence Library
### Reusable research instead of repeated research

> **Sample data.** All rows below are fictional. This is a workflow design, written as a case study of approach. It reports no metrics.

**Setting:** Account research for an enterprise customer success book.

## Situation

Customer success managers research the same accounts repeatedly: before a plan, before a meeting, before an outreach note. Each request starts from scratch.

## Problem

Every fresh start re-pays the cost of research and re-rolls the quality dice. Good answers are not kept, weak answers are not marked, and nobody can tell whether the research behind a draft is enough to rely on.

## Approach

Store account research as a **reusable asset**, and attach a **sufficiency judgment** to every entry. The library holds research prompts, the responses they produced, the resources selected, analyst or source alignment notes, and approved outputs. The judgment field distinguishes *research that is sufficient* from *research requiring additional investigation*.

## System built

**Library structure (sample rows, fictional):**

| Entry | Account (sample) | Prompt | Response summary | Resources selected | Source alignment note | Approved output | Sufficiency | Review by |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R-001 | Meridian Retail Group | Store-ops efficiency research prompt | Summary of priorities and trends | 3 analyst-style reports (sample) | Sources agree on direction; differ on timing | Engagement plan brief v2 | **Sufficient** | 2027-03-01 |
| R-002 | Northgate Freight Systems | Renewal-risk research prompt | Partial; no recent public data | 1 report (sample) | One source only | None yet | **Needs more investigation** | 2027-01-15 |
| R-003 | Harlow & Pike Insurance | Executive-priorities prompt | Priorities identified; one unconfirmed | 2 reports (sample) | Alignment note: one claim unverified | Agenda draft | **Sufficient with caveat** | 2027-02-10 |

*Analyst surface: an analyst research assistant (described generically). Sources are sample.*

**The core concept: the sufficiency judgment.** Each entry records not just what was found, but whether it is enough to act on. Gaps become explicit. A new request starts from the last approved answer and spends effort only where the judgment says it is needed.

**How the library feeds the other workflows:**

```mermaid
flowchart LR
  L[("Research Intelligence Library")]
  L --> P["Engagement plans"]
  L --> A["Meeting agendas"]
  L --> O["Proactive outreach"]
  P --> L
  A --> L
  O --> L
```

Engagement plans, agendas, and proactive outreach all draw from the library, and approved outputs flow back into it.

## The honest limit

A library decays. Facts change, priorities move, sources go stale. Every entry therefore carries a **review-by date**, and expired entries are treated as *needing investigation* regardless of their last judgment. Stale intelligence is worse than none, because it looks current.

## Outcomes (public-safe only)

`[Results slot: to be supplied by Jermaine. No outcomes are claimed here.]`

## What I'd do differently

Make expiry automatic: when a review-by date passes, flip the entry's status and surface it in the next planning run instead of relying on someone to notice.

## Related

[Enterprise AI Infrastructure (OS map)](https://github.com/jermainebuilds/enterprise-ai-infrastructure) · [Engage Engine](https://github.com/jermainebuilds/engage-engine) · [Control Tower](https://github.com/jermainebuilds/control-tower) · [ACT & CLEAR](https://github.com/jermainebuilds/act-clear-framework)

*Written from Jermaine Frazier-Collins's designs; repo built with Claude.*
