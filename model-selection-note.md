# Model Selection Note

**Date:** 2026-12-10
**Author:** Nikant Upadhyay — Delivery Manager (Level 2)
**Project:** MFLens support and enhancement
**Task:** Turn a feature request emailed to the MFLens-Support list into a first-draft Jira story with acceptance criteria and open questions.
**Committed location:** https://github.com/nikantupadhyay/AI/blob/main/model-selection-note.md

---

## Evaluation Criteria

| # | Criterion | Why it matters for this task |
|---|-----------|------------------------------|
| 1 | Accuracy: no invented details (highest priority) | An assumed role or scope in a story can lead the team to build the wrong thing. |
| 2 | Format compliance | The draft should go into Jira with little rework. |
| 3 | Completeness | Every need stated in the request must appear in the story. |
| 4 | Readiness for sprint planning | Gaps must be visible so the team and SME can prioritize and estimate. |

---

## Prompt Used

The request in this prompt is a made-up sample with no project data.

```
Answer directly without using any tools.

You are helping the MFLens support team. Turn the request below into one Jira story with these sections: Title, User Story, Acceptance Criteria (Given/When/Then), Open Questions. Use only facts in the request; put anything missing under Open Questions. Keep it under 250 words.

Request: "Hi team, when we run MFLens on our COBOL programs, we'd like to export the extracted business rules to Excel so our analysts can review them. Each rule should show which program it came from. Some of our programs are large, so it shouldn't time out. We need this soon. - Product team"
```

---

## Output Comparison

### Model A: Claude Sonnet
> **User Story:** As a member of the Product team, I want to export the business rules MFLens extracts from our COBOL programs to Excel, so that our analysts can review them.
> **Given** an exported Excel file **When** an analyst reviews any rule **Then** the rule shows which program it came from
> **Open Questions:** What priority should this have?
> Does the timeout concern apply to the export only, or also to rule extraction?
> Who is the requesting contact and who will sign off acceptance?

### Model B: Claude Haiku
> **User Story:** As a support analyst on the MFLens team, I want the business rules that MFLens extracts from COBOL programs exported to Excel [...] so that business analysts can review them.
> **Given** MFLens has extracted business rules from a COBOL program, **when** the user requests an Excel export, **then** the file contains one row per rule.
> **Given** rules from several programs are exported together [...]
> **Open Questions:** Should the export be triggered from the UI, the API, or both?

---

## Scorecard

| Criterion | Model A score (1–3) | Model A evidence | Model B score (1–3) | Model B evidence |
|-----------|---------------------|------------------|---------------------|------------------|
| Accuracy | 3 | Kept the Product team as requester and left unknowns as questions. | 2 | Wrongly made the user an MFLens support analyst and added "one row per rule" and a combined multi-program export. |
| Format compliance | 3 | All four sections, Given/When/Then, 250 words or fewer. | 3 | All four sections, Given/When/Then, 250 words or fewer. |
| Completeness | 3 | Covers export, source program, large programs and urgency. | 3 | Covers export, source program, large programs and urgency. |
| Readiness for sprint planning | 3 | Asks about priority, size limits, extraction versus export timeout and sign-off. | 2 | Asks fewer planning questions and omits priority and sign-off. |
| **Total** | **12** | | **10** | |

---

## Decision

**Selected model:** Claude Sonnet

**Rationale:** Claude Sonnet won on the highest-priority criterion, accuracy, scoring 3 against 2. Claude Haiku's main shortcoming was adding details the request did not contain, including the wrong user role, which would need correcting before sprint planning.

---

## Active Constraint

**What could change this decision within 30 days:**
Client or project approval of which models may process real request text, or a cost cap that favors the smaller model.

---

## Revision history

| Version | Date | Change |
|---------|------|--------|
| 1.0 | 2026-12-10 | Initial commit |
