# Vettal: AI Use Case Governance on ServiceNow

Vettal is a scoped ServiceNow application that gives every AI tool a company wants to use one governed path: **request → assess → decide → monitor**.

Companies adopt AI tools faster than anyone can check them. Most don't know which teams use AI, on what data, or with what safeguards. Vettal builds that inventory and puts a proportional review around it: low-risk tools are approved quickly, high-risk tools go to a governance board, and every approved tool is monitored with control attestations.

![AI use case register](Screenshots/5-ai-use-cases.png)

## How it works

| Step | Who | What happens |
| --- | --- | --- |
| 1. Request | Requester | Submits the tool, vendor, purpose and business owner through a Service Portal form. |
| 2. Assess | Risk analyst | Answers a risk questionnaire. The app scores it and assigns a risk tier. |
| 3. Route | Automatic | Minimal and limited risk are approved. High risk goes to the board. Prohibited practices are rejected. |
| 4. Decide | Governance board | Approves, or rejects with a required written reason. |
| 5. Monitor | Use case owner | Attests to the required controls (3, 7 or 10 by tier), due in 30 days. A nightly job flags overdue attestations and starts a new review every 90 days. |
| 6. Inventory | Any system | A REST API returns the list of approved AI tools. |

## Risk scoring

Each "yes" adds or subtracts points. The total sets the tier.

| Question | Points |
| --- | --- |
| Uses personal data | +15 |
| Uses sensitive data (health, financial, biometric) | +25 |
| Affects decisions about people | +30 |
| Customer-facing | +10 |
| Vendor trains on our data | +15 |
| Human reviews outputs | −15 |
| Outputs can be explained | −10 |
| Prohibited practice (e.g., social scoring) | Unacceptable |
| Used for hiring, credit, housing or similar decisions | Always High |

| Score | Tier | Path | Controls to attest |
| --- | --- | --- | --- |
| Prohibited | Unacceptable | Rejected automatically | — |
| 50+ | High | Governance board | 10 |
| 20–49 | Limited | Approved | 7 |
| Under 20 | Minimal | Approved | 3 |

Some uses are high risk by category, whatever the point total. A tool used for hiring, credit, housing or similar decisions about people is always tiered High and goes to the board, even if its score is under 50.

The high-risk threshold is a system property that an admin can change without touching code.

![Scored risk assessment](Screenshots/3-risk-assessment.png)

## Framework alignment

- **EU AI Act:** risk tiers use its categories (unacceptable, high, limited, minimal).
- **NIST AI RMF:** the 10-control library is grouped under Govern, Map, Measure and Manage.
- **ISO/IEC 42001:** the register and attestation cycle support an AI management system.

The point-based scoring is a simplified teaching model. Under the EU AI Act, a system's tier depends on its intended use, so in a real program the analyst confirms or overrides the tier with a documented note.

![Control attestations mapped to NIST AI RMF](Screenshots/6-control-attestations.png)

## Roles and security

| Role | Can do |
| --- | --- |
| Requester | Submit requests, see their own, complete their own attestations. Cannot create, edit or delete risk assessments or findings |
| Analyst | Assess every request, set tiers, raise findings |
| Board | Read risk assessments, and approve or reject high-risk requests |
| Admin | Everything, including the control library and settings. Only admins can delete records |

Access is enforced with record- and field-level ACLs. The navigation menu is role-based, so each person sees only the links for their job.

**Segregation of duties:** the person who requests an AI tool can't assess or approve it. Requesters and analysts get their table access through separate roles, so a requester can't fill in low-risk answers on their own request.

## Built with

| ServiceNow feature | Used for |
| --- | --- |
| 5 custom tables (2 extend Task) | AI Use Case, Risk Assessment, Control, Control Attestation, Finding |
| Record producer + Service Portal | Request intake |
| Script Include (RiskScorer) | One place for the scoring rules |
| Business Rules | Scoring, routing, attestation creation, required rejection reason |
| GlideAjax + UI Action | "Preview risk tier" button |
| UI Policy + Client Scripts | Form behavior for prohibited practices |
| Flow Designer | Board approval |
| Scheduled job, events, email notifications | Overdue attestations and review cycles |
| Scripted REST API | Approved AI inventory |
| Import set + transform map | Loading the control library |
| System property | Configurable high-risk threshold |
| Automated Test Framework | Test that high risk routes to the board |
| Source control (Git) | This repository |

## Demo data

| Tool | Score | Tier | Outcome |
| --- | --- | --- | --- |
| Microsoft Copilot for Office | 15 | Minimal | Approved → Monitoring (3 controls) |
| ResumeRank AI (resume screening) | 70 | High | Rejected by board: bias risk in hiring decisions |
| HelpBot (customer chatbot) | 65 | High | Approved by board → Monitoring (10 controls) |
| CreditAssist AI (loan recommendations) | 80 | High | Waiting for board review |
| MeetNotes AI (meeting summaries) | — | — | Waiting for assessment |

ResumeRank, HelpBot, CreditAssist and MeetNotes are fictional tools created for the demo.

## Roadmap

- Analyst workspace and dashboards (risk by tier, overdue attestations)
- Policy documents: AI acceptable-use policy, risk ownership RACI, committee pre-read template
- Authenticated access for external systems calling the inventory API

## About

Built by Kanku Barry as a portfolio project in AI governance and GRC on ServiceNow. Built on a ServiceNow Personal Developer Instance; scope `x_2335421_vettal`.
