# Case Study 4: The Two-Stage Engagement Plan Workflow
### Separating intelligence from presentation production

> **Sample world.** The account below is fictional (Meridian Retail Group, the same sample world used in the [Account Intelligence Layer demo](https://jermainebuilds.github.io/account-intelligence-layer/)). This is a workflow design, written as a case study of approach. It reports no metrics.

**Setting:** Strategic account planning for an enterprise customer success book.

## Situation

Strategic account work usually ends in an executive-facing deliverable: a plan, then a presentation of the plan. Both are often produced in a single step, by a person or by an AI tool.

## Problem

When research and slide production happen in one step, the presentation generator quietly edits the strategy. Emphasis shifts. Caveats drop. Recommendations harden into claims. The deck looks finished, but no one ever reviewed the analysis it is built on, because the analysis only exists as slides.

## Approach

Run the work in two deliberately separated stages, with a human approval between them.

```mermaid
flowchart LR
  A["Account history<br/>(evidence)"] --> S1
  subgraph S1["Stage 1: Research and strategy"]
    direction TB
    a1["Analyze account history"] --> a2["Identify three executive priorities"]
    a2 --> a3["Recommend engagements"]
    a3 --> a4["Develop a 90-day plan"]
    a4 --> a5["Separate confirmed information<br/>from proposed recommendations"]
  end
  S1 --> G1{{"Human gate:<br/>approve the thinking"}}
  G1 --> S2
  subgraph S2["Stage 2: Presentation"]
    direction TB
    b1["Convert approved brief into<br/>five-slide executive narrative"] --> b2["Consistent structure<br/>+ speaker notes"]
  end
  S2 --> G2{{"Human gate:<br/>approve the telling"}}
```

- **Stage 1 output:** an approved research brief. Nothing visual is produced yet.
- **Stage 2 starts only after approval,** and its input is the brief, not the raw research.

## System built

A sanitized walkthrough on the fictional **Meridian Retail Group** (sample data).

**Stage 1: the brief (excerpt).**

| Item | Classification | Content (sample) |
| --- | --- | --- |
| Executive priority 1 | Confirmed | Improve store-operations efficiency (raised by the VP of Store Operations) |
| Executive priority 2 | Confirmed | Faster ramp for newly opened stores |
| Executive priority 3 | Assumption | Consolidating regional reporting (inferred; needs confirmation) |
| Recommended engagement | Proposed | Working session on unused forecasting features |
| 90-day plan | Proposed | Weeks 1 to 2 confirm priorities; weeks 3 to 8 working sessions; weeks 9 to 12 review |

Every line carries a **Confirmed** or **Proposed/Assumption** label. That label is the contract Stage 2 must honor.

**Stage 2: the deck.** Five slides built from the brief: business challenge, evidence, application, impact, and next step, with speaker notes. A reviewer can compare any slide claim to a labeled brief line.

## The failure mode the split prevents

Single-step generation: an *Assumption* in the research ("consolidating regional reporting") appears on the slide as a stated priority, because the generator optimized for a confident narrative. In the two-stage version, the deck builder is only allowed to present Assumptions as assumptions, and the reviewer can see the label in the brief it was built from.

## What transfers to any team

The pattern is tool-agnostic: fix the analysis as a reviewable artifact, then produce the visual. The implementation behind this design used Microsoft 365 Copilot surfaces, but the same split works with any generator.

## Outcomes (public-safe only)

`[Results slot: to be supplied by Jermaine. No outcomes are claimed here.]`

## What I'd do differently

Add a diff step: after Stage 2, compare slide claims against brief labels automatically and flag any Assumption that lost its qualifier.

## Related

[Enterprise AI Infrastructure (OS map)](https://github.com/jermainebuilds/enterprise-ai-infrastructure) · [Engage Engine](https://github.com/jermainebuilds/engage-engine) · [Control Tower](https://github.com/jermainebuilds/control-tower) · [ACT & CLEAR](https://github.com/jermainebuilds/act-clear-framework)

*Written from Jermaine Frazier-Collins's designs; repo built with Claude.*
