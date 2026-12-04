# Key information summary
## Scale of the problem
- Legacy Trust Bank has modernised customer-facing journeys, but debt recovery was left behind.
- More than 50 representatives manage 100,000+ delinquent accounts.
- The bank operates across personal loans, credit cards, and auto finance.
- Account volumes have increased, and the current workarounds no longer scale.

## Current manual tools and workarounds
- A 20-year-old collections database is the core system.
- Teams use spreadsheets, email trails, email templates, local trackers, and manual workarounds on top of it.
- The process depends heavily on individual memory, manual reconciliation, and duplicated effort.
- Status updates are inconsistent because representatives update things in different ways.

## Operational symptoms
- Missed follow-ups and duplicated contact activity.
- Representatives spend time checking whether someone else already contacted a customer, reconciling status across files, and manually tracking promises to pay.
- Managers lack visibility of what follow-ups have happened.
- Straightforward and complex cases are tangled in the same manual flow.
- Customers are pushed into slow, repetitive contact journeys.

## Financial consequences
- Delayed actions and inconsistent follow-up are estimated to contribute to 15% revenue loss.
- The pain affects recoveries, operational capacity, and leadership confidence.
- The manual process is seen as “leaking value” and draining resources.

## Main stakeholder tensions
- Amina wants a clear map of where the process breaks and a realistic view of what self-service can take on without creating new problems.
- Daniel is sceptical and wants evidence: transparent assumptions, sensitivity testing, measurable savings, and a clear split between hard savings and hoped-for revenue uplift.
- Gareth wants the As-Is process documented honestly, especially where representative work begins and ends and where messy hand-offs still land on the team.
- Priya wants the work to be traceable, well documented, realistic, and usable for a backlog and prototype.



# Legacy Trust 

 **Date:** 3 December 2026 |

# Part 1 — Problem statement

## Summary

Legacy Trust's debt recovery runs on a 20-year-old database, patched with spreadsheets, email trails and memory. More than 50 representatives manage 100,000+ delinquent accounts (see caveats), and the tooling does not scale with that volume. 20.4% of activities are *flagged as* duplicate checks — a proxy for re-checking, not proof of duplicate customer contact (see caveats). 25.2% of activity is logged in spreadsheets rather than the system of record (see caveats). 14.8% of activities have no recorded next follow-up date; a blank may be legitimate, but the gap is unmeasured (see caveats). Managers cannot see what has been done, and representatives report spending time proving work rather than doing it (SN-027). A self-service portal may help, but the decision needs evidence.

## What problem is Legacy Trust trying to solve?

Legacy Trust's debt recovery cannot scale. More than 50 representatives manage 100,000+ delinquent accounts, an approximate caseload of 2,000 accounts per representative *(derived from two minimum figures; the true ratio could sit either side — see caveats)*. They work using a 20-year-old database plus spreadsheets, email trails and local trackers.

The consequences are measurable, though several measures are proxies. In a 503-account sample, the status field holds at least 18 distinct spellings for roughly 12 logical statuses. In a sample of 9,890 activities:

- 20.4% are flagged as duplicate-check activity — a proxy for internal re-checking, not customer duplicate contact
- 12.9% end with next action unclear, a provisional indicator because the entry rules are undocumented
- 14.8% have no next follow-up date; a blank may be legitimate, and this is not the same as a missed follow-up
- 25.2% are logged in spreadsheets rather than the legacy database

The self-service candidate flag suggests a much larger eligible population than the 38% straightforward-case share in the finance assumptions. The two measure different things and the gap needs reconciling.

Legal, hardship and similar areas are hand-offs, not part of this problem.

## Why is the current way of working failing at scale?

Representatives hold the process together with memory. They know which accounts need chasing, what was promised, and which cases need a person. That knowledge is invisible, inconsistent, and breaks when someone is off sick.

The data shows where the process leaks, within the limits of what the sample can prove. A quarter of all activity sits in spreadsheets rather than the system of record. One in five activities is a representative checking whether work has already been done — wasted internal effort, though not evidence that customers were contacted twice. One in seven activities has no recorded next follow-up date. Where no date is recorded, the next action is not visible in the system; whether it happens depends on the representative, not on the process.

Straightforward and complex cases share one manual flow, so agents cannot prioritise the work that needs judgement. Managers cannot see follow-up status. Customers may face repeated contact journeys, though this cannot be confirmed without contact history data.

Monthly recoveries are £8M, a starter assumption pending confirmation. The finance assumptions put missed or delayed follow-up at 14%, an untested assumption that is similar to but not the same as the 14.8% blank-date figure.

## What would success look like?

Each outcome has a named metric so progress can be checked rather than argued about.

- **Less duplicate-check activity:** share of activities flagged as duplicate checks. Baseline 20.4%, a proxy for internal effort.
- **Better follow-up capture:** share of open activities with a populated next follow-up date. All-activity baseline 85.2%, provisional.
- **Faster resolution:** average days from delinquency to resolution or marked escalation. Baseline to follow.
- **Better follow-up visibility for managers:** share of open accounts with a canonical status and a logged next action, visible in one place. Baseline to follow.
- **A value case:** payback within 12 months, with finance assumptions tested through sensitivity ranges.

Two constraints apply to whatever is built:

- It must not create a new backlog or queue for agents.
- It must protect the human judgement needed for cases that will always require a person.

Targets will be set during As-Is mapping, once sample coverage is confirmed.

## Evidence caveats

Every qualifier behind the narrative above. Read this before relying on any number.

| Claim | Caveat |
|---|---|
| ~2,000 accounts per representative | Derived from two minimum figures ("more than 50" representatives, "100,000+" accounts). The true ratio could sit either side. Indicative only. |
| 18+ status spellings for ~12 statuses | Counted from `delinquent_accounts_sample.csv`, `current_status`. Records spelling variants only; does not prove reps use statuses inconsistently. |
| 20.4% duplicate-check activity | `duplicate_check_flag = Y`. Measures a rep re-checking whether work was already done. **Not** customer-level duplicate contact, which cannot be measured without contact history. A proxy for internal wasted effort, not a customer-contact target. |
| 12.9% next action unclear | `outcome_code = next_action_unclear`. The rules for when reps set this value are undocumented, so this is a provisional indicator, not a settled measure of process failure. |
| 14.8% blank next follow-up | Blank `next_follow_up_date`. A blank may be legitimate on paid or closed accounts. **Not equivalent** to FA-06's 14% missed or delayed follow-up rate; the two are similar but measure different things. |
| 25.2% spreadsheet-logged | `source_system = spreadsheet`. Does not capture activity that is logged nowhere. |
| 78% self-service candidate vs 38% FA-03 | Different measures. The flag is an account-level suitability indicator, not a validated complexity judgement. Treat the gap as something to reconcile, not a headline. |
| 85.2% populated follow-up | All-activity baseline (100% minus 14.8%). The open-activity figure is to be derived once blanks can be split by status and outcome. |
| FA-06 (14%) and FA-09 (£8M) | Starter assumptions from `finance_assumptions_sample.csv`, not validated. FA-09 coverage (which products, gross or net) is undefined. Both are sensitivity-tested in the ROI model rather than locked. |
| 15% revenue-loss figure | Not sourced in any available file. Excluded from this document and logged as an open item. Do not use in any uplift case. |
| Sample coverage | Period and account coverage of `recovery_activity_tracker_sample.csv` are unconfirmed. All baselines are provisional until then. |
| Customer impact | No customer interviews conducted. No contact history data. Customer statements are inferred from stakeholder proxies, not customer evidence. |
| SN-027 (proving work) | A single stakeholder observation (Karl Lewis-Warren, Operations Analyst), not a measured quantity. Supports the direction of the claim, not its scale. |

---

# Part 2 — Stakeholder needs view

## Purpose and how to read it

One row per group. The success column is ordered by that group's stated priority. The Blockers column is analyst assessment unless marked stakeholder-confirmed.

## The table

| Group | Contact | What they care about (outcome) | How success is measured | What worries them | What evidence they trust | Potential blockers | Source |
|---|---|---|---|---|---|---|---|
| **Operations Leadership** | Amina Rahman, Head of Debt Recovery Operations | Recovering 100,000+ delinquent accounts and scaling beyond the current caseload; agent time shifted from reconciliation to accounts needing judgement; legal and hardship kept as clean hand-offs. | 1. Open accounts with a canonical `current_status` and logged next action visible in one place. 2. `duplicate_check_flag = Y` share (capacity proxy). 3. Days from delinquency to resolution or marked escalation (cannot be baselined this week). | A new system moving the problem elsewhere; a new backlog or queue; losing human judgement on complex cases; targets set before sample coverage confirmed. | Confirmed period and account coverage of `recovery_activity_tracker_sample.csv`; validated As-Is baselines; canonical status mapping (18+ spellings → ~12 statuses). | Sample coverage unconfirmed, blocking baselining. *(Analyst view — not stakeholder-confirmed)* | SN-045, SN-118; Amina feedback; PS v1.2 |
| **Team Leaders & Representatives** | Gareth Evans, Senior Collections Team Leader | Follow-up reliability with no slips between shifts; less duplicate-check and spreadsheet effort; human judgement preserved for complex cases. | Follow-ups stop slipping — measured as populated `next_follow_up_date` share (all-activity 85.2%; open-activity figure TBD); `duplicate_check_flag = Y` share (20.4%, **process measure, not individual rep performance**); reduced `source_system = spreadsheet` reliance (25.2%). | Invisible, memory-dependent prioritisation that breaks when someone is off sick; managers lacking follow-up visibility; a new backlog or queue; unresolved self-service cases landing back as agent clean-up. | Documented rules for `outcome_code = next_action_unclear` (12.9%); open-activity follow-up figures once blanks are split by status and outcome; As-Is mapping of workarounds. | Unresolved self-service cases landing back on agents as clean-up would undermine adoption; undocumented rules behind `next_action_unclear`; undocumented spreadsheet workarounds; rep time constraint (30-minute walkthrough limit). *(Analyst view — not stakeholder-confirmed)* | SN-004, SN-037, SN-029, SN-038, SN-063, SN-072, SN-087, SN-094, SN-098, SN-105; Gareth feedback; PS v1.4 |
| **Finance** | Daniel Okoye, Finance & Compliance Director | A value case where hard savings are evidenced separately from recovery uplift, assumptions are sensitivity-tested, and no compliance risk is introduced. | Three-part judgement: (1) hard savings and uplift shown separately; (2) sensitivity ranges around FA-06 and FA-09; (3) collections improvements tied to a specific operational change. Headline: payback within 12 months, not resting on uplift alone. | Locking FA-06 and FA-09 before sensitivity testing; unvalidated 78% `self_service_candidate` vs 38% FA-03 gap; what FA-09's £8M covers (products, gross or net); compliance implications of a new system (later consideration). | Reconciled `self_service_candidate` (78%) vs FA-03 (38%); sensitivity ranges on FA-06 (14%) and FA-09 (£8M); clarity on FA-09 scope and gross/net basis. | Will not lock FA-06/FA-09 this week *(stakeholder-confirmed)*. FA-09 scope undefined; `self_service_candidate` owner unknown *(analyst view)*; ROI model cannot rest on validated assumptions until sample coverage and FA-09 scope are confirmed, so it will carry ranges instead. | SN-002, SN-111, SN-070, SN-123; Daniel feedback; PS v1.2 |
| **Product & Delivery** | Priya Nair, Product Manager | A buildable scope: canonical status definitions and validated complexity before the backlog is shaped, so straightforward and judgement cases can be separated cleanly. | **Readiness milestone:** definitions validated and sample coverage confirmed before backlog shaping begins. | Treating `self_service_candidate` as a settled complexity judgement; building on unconfirmed sample coverage or undocumented outcome rules; unclear scope. | Validated complexity definitions (`self_service_candidate` vs FA-03); confirmed coverage of both sample files; documented rules for `outcome_code` and `current_status`. | Requires pain → need → opportunity → requirement chain. Notes file unreliable on role labels and contains duplication artefacts. **Stakeholder-confirmed (Priya Nair).** | Priya feedback; see data-quality notes |
| **Customers** | Not interviewed | **Inferred.** Resolve debt without repetitive contact; human judgement on complex, legal or hardship cases. | **Inferred.** Not measured in current sample metrics; requires contact history data. | **Inferred.** Repetitive contact journeys (suspected, unconfirmed); delay from missed follow-ups. | **Inferred.** Customer-level contact history (missing; `duplicate_check_flag` measures internal re-checks, not customer contact). | No evidence base. No customer interviews conducted. *(Analyst view)* | **Inferred — hypothesis.** Nearest proxies: SN-001, SN-002, SN-028, SN-036, SN-047, SN-065 — not customer evidence. |

## Design constraints

1. No new backlog or queue for agents.
2. Do not move the problem elsewhere.
3. Protect human judgement for cases that will always require a person.
4. Self-service clean-up must not land on agents.

## Data-quality notes

- **Role labels in the notes file are unreliable.** Amina: "Compliance Liaison" (SN-001) vs "Head of Debt Recovery Operations" (SN-045, SN-118). Gareth: "Operations Analyst" (SN-037) vs "Senior Collections Team Leader" (SN-004). Priya: "Operations Manager" (SN-003) vs "Product Manager" (SN-078, SN-095). Titles here follow stakeholder confirmation.
- **SN-039/SN-079** verbatim identical under two names. Gareth confirms the sentiment but not the wording, and cannot speak for Simon Burns. **Unconfirmed attribution, not two voices.**
- **SN-077/SN-078** verbatim identical under two names (Clare Willis, Priya Nair). **Unconfirmed attribution, not two voices.**
- **SN-003, SN-078, SN-095 checked and do not support the P&D row as framed.** P&D is sourced to Priya's review feedback instead.
- **SN-008/SN-066** share a theme, not verbatim. Earlier duplicate characterisation was incorrect.
- Other verbatim repeats across names appear to be duplication artefacts, not corroboration.
- **SN-033 and SN-035 unattributed.** All four stakeholders asked; none can identify them.
- **SN-027 is a single observation**, not a measured quantity. It supports the direction of the "proving work" claim, not its scale.

## Open items

| # | Item | Owner | Note |
|---|---|---|---|
| 1 | Who sets `self_service_candidate`, and on what criteria | **Unknown** | Asked Amina Rahman, Priya Nair and Daniel Okoye; none know. **ROI model treats the self-service population as an unvalidated assumption, with low, mid and high cases.** |
| 2 | Rep walkthrough, 30 minutes, 2–3 reps | **Raul** | No objection from Daniel Okoye to synthetic or anonymised extracts only; no policy cited; live-data handling remains a later consideration. **Protocol: if a rep volunteers a real account, stop and do not note identifiers.** Slot to be proposed. |
| 3 | Attribution of SN-033 and SN-035 | **Closed — unresolvable** | All four asked. Both stay unattributed. |
| 4 | SN-033 exclusion | **Raul** | The 5% figure must not enter any uplift case until it can be sourced. |
| 5 | Notes-file duplication artefact | Data owner, TBC | Five or more verbatim repeats under different names. |
| 6 | Blockers column confirmation | **Raul** | Priya Nair confirmed hers. Amina Rahman, Daniel Okoye and Gareth Evans have not yet confirmed or corrected theirs. |

## Discovery questions
1. Where does the current process break down across systems and channels, and what reflects real failure versus logging or sample artefacts?
2. Which accounts and journeys fit self-service versus human judgement or specialist hand-offs, and how do `self_service_candidate`, `FA-03`, and `FA-13` align?
3. Which baseline metrics matter most once coverage is confirmed—such as open-account follow-up rates, canonical statuses, `next_action_unclear` rules, and internal duplicate checks vs. customer contact?
4. Where will the strongest 12-month ROI and P&L case come from across 5+ automations when separating time savings (`FA-01`, `FA-02`, `FA-04`, `FA-05`) from scenario-tested uplift (`FA-07`, `FA-08` on `FA-09` and `FA-06`) and estimating `FA-12` and `FA-13`?
5. What could block adoption for reps, team leaders, or finance—such as self-service clean-up landing on agents, hidden workarounds, shift hand-offs, or walkthrough time limits?
6. How do we trace validated findings into a **Pain → Need → Opportunity → Requirement** chain while excluding unverified notes, role-label errors, and duplicate entries?

