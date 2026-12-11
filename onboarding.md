# Onboarding Baseline

**Date:** 2026-12-10
**Name:** Nikant Upadhyay
**Role:** Delivery Manager (Level 2)
**Primary skill (Deep role):** Delivery Management

## Maturity Self-Read (project: MFLens support and enhancement)

| # | Dimension | Level (L1 / L2 / L3) | Evidence (one sentence) |
|---|-----------|----------------------|-------------------------|
| 1 | AI Capabilities | L3 | AI is part of how the team delivers: people write and review specs, and agents draft and execute under checkpoints. |
| 2 | Reusability | L3 | The team captures its AI work as shared prompts, agents and templates that are reused across requests. |
| 3 | AI Champions | L3 | Named people on the team drive AI adoption and help others apply it in delivery. |
| 4 | Performance Tracking | L3 | The team tracks AI adoption and its effect on delivery outcomes. |
| 5 | DAU (Daily Active Use) | L3 | Team members use AI tools in their daily delivery work, and that use is tracked. |

**Weakest dimension:** Performance Tracking, because tracking adoption is only useful once it is tied to a clear baseline for delivery speed and quality.

## What I Expect From This Course

I expect to change how I run delivery, so that every enhancement starts with a clear, reviewed spec, agents handle the drafting and execution under defined checkpoints, and my team spends its time on judgment, review and client outcomes. I want to plan and report using measured data on speed, quality and adoption instead of impressions. Success means that what works once becomes a shared prompt, agent or template, so each delivery is faster and more predictable than the last.

## Tool Setup

| # | Tool | Verified? (Y/N) |
|---|------|------------------|
| 1 | Chat assistant (DIAL): one prompt run | Y |
| 2 | IDE + coding agent: one AI completion accepted | Y |
| 3 | Claude via CodeMie: one message routed | Y |
| 4 | DIAL API key: one model call succeeded | Y |

## Running Case

**One-paragraph scope:** MFLens support and feature enhancement. Product teams send enhancement requests and defects, with details and acceptance criteria, to the MFLens-Support distribution list; the team turns them into Jira stories, prioritizes them in weekly sprint planning with an SME, estimates them in story points and delivers them into the MFLens codebase. The value hypothesis is that spec-driven, agent-assisted delivery will shorten the time from request to release and reduce rework. Users interact with MFLens through its interface, and the data includes the legacy source code it analyzes and the Jira backlog.

**Gut-check:**
- Value hypothesis: shorter request-to-release time and less rework.
- User-facing surface: the MFLens interface.
- Codebase: MFLens.
- Data: Jira backlog and the legacy source code MFLens analyzes.
- Team context: MFLens support team, product teams and SME.
- Gaps: no baseline figures yet for turnaround time or rework.
