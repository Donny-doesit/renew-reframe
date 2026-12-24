# ReFrame Service Delivery System

A practical operating model for delivering the 48-hour website modernization service.

> Status: operating blueprint. This document defines a repeatable workflow; it does not claim completed client projects, measured results, or automated production integrations.

## 1. Service promise

Help a small business identify the highest-impact problems on its website and deliver a focused, reviewable modernization.

- Initial offer: fixed-scope website makeover, starting at $1,500.
- Target delivery window: 48 hours after access, content, and scope are confirmed.
- Deliverables: baseline audit, prioritized improvement plan, responsive prototype or agreed implementation, QA checklist, and handoff notes.
- Exclusions unless separately scoped: brand strategy, copywriting beyond agreed edits, custom backend systems, ongoing hosting, paid plugins, and third-party subscriptions.

## 2. Delivery workflow

| Stage | Owner action | Exit condition |
|---|---|---|
| Lead qualification | Confirm business type, website URL, decision-maker, goals, and budget fit | Qualified / declined |
| Discovery | Capture audience, primary conversion, required pages, brand assets, and constraints | Discovery approved |
| Baseline audit | Review mobile layout, navigation, clarity, accessibility basics, performance indicators, and conversion path | Findings documented |
| Scope approval | Rank issues by impact and effort; confirm pages, revisions, dependencies, and exclusions | Written scope accepted |
| Design and build | Create the agreed prototype or implementation in a tracked branch | Preview ready |
| Quality assurance | Test agreed viewports, links, forms, content, keyboard access, and key user journeys | Checklist passed or defects logged |
| Client review | Present preview and collect one consolidated feedback round | Approval received |
| Handoff | Deliver files, change summary, operating notes, and next-step recommendations | Handoff acknowledged |

The 48-hour target begins only after the required access, assets, content, and scope approval are received. Delays caused by missing dependencies pause the delivery clock.

## 3. Intake data

Collect only what is needed to scope and deliver the work.

- Business name and primary contact
- Current website URL and access method (never request passwords in plain text)
- Primary business goal and target customer
- Most important conversion action
- Pages included in the engagement
- Brand assets and approved content
- Required integrations and known technical constraints
- Deadline, budget, and approval contact

## 4. Prioritization model

Score each finding from 1–5 for customer impact, business impact, and implementation effort.

Use this simple priority score:

`priority = (customerImpact + businessImpact) / effort`

This is a triage aid, not a claim of measured revenue impact. Record the evidence and reasoning behind each score.

## 5. Quality gates

A delivery is not complete until the applicable checks pass:

- The agreed pages render at mobile and desktop widths.
- Navigation and calls to action work.
- Forms have clear labels, validation, and a tested submission path where included.
- Text is readable and headings follow a sensible hierarchy.
- Images have appropriate alternative text when meaningful.
- Keyboard focus is visible and interactive elements can be reached.
- No known broken links remain in the agreed scope.
- The client receives a change summary and handoff instructions.

## 6. Operating metrics

Track these for each engagement; do not publish performance claims until there is a real sample.

| Metric | Definition |
|---|---|
| Lead-to-qualified rate | Qualified leads / total leads |
| Proposal acceptance rate | Accepted proposals / proposals sent |
| Cycle time | Elapsed time from scope approval to handoff, excluding documented client-blocked time |
| On-time delivery rate | Engagements handed off by the agreed deadline / completed engagements |
| Revision rate | Engagements requiring work beyond the included feedback round / completed engagements |
| Defect escape rate | Issues found after handoff / issues found during QA and after handoff |
| Gross margin | Revenue less direct delivery costs, divided by revenue |

Review the metrics monthly. Use the results to adjust qualification, scope, estimates, and the service price.

## 7. Lightweight system design

The first version can run with a repository, an intake form, and a simple project board. Avoid building automation before the workflow is repeatable.

Suggested records:

- `Client`: id, business_name, contact, website_url
- `Engagement`: id, client_id, status, agreed_scope, price, target_handoff
- `Finding`: id, engagement_id, category, evidence, impact_score, effort_score, priority
- `Task`: id, engagement_id, owner, status, due_date
- `QAResult`: id, engagement_id, check, result, notes
- `Handoff`: id, engagement_id, delivered_at, approval_status

Keep client credentials out of source control. Use a password manager or the client's approved access process.

## 8. Automation roadmap

1. Standardize intake and scope templates.
2. Generate a repeatable audit report from documented findings.
3. Create project tasks from an approved scope.
4. Add automated link, accessibility, and responsive smoke checks.
5. Add a client-facing status and handoff page only after the manual process is stable.

## 9. First pilot

Run one tightly scoped pilot with a real business and explicit permission to use the work as a portfolio example.

Record:
- The original problem and evidence
- The agreed scope and exclusions
- Before-and-after screenshots with client approval
- Actual time spent and delivery date
- QA results and client feedback
- Any measurable outcome, with the measurement method and time window

Do not invent testimonials, conversion lifts, traffic gains, or client results. A transparent pilot with evidence is stronger than an inflated case study.
