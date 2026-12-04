## Task 1: Stakeholder Evidence Table

| stakeholder | quote or observation | theme | business impact | confidence level |
|---|---|---|---|---|
| **Karl Lewis-Warren** (`SN-027`, Operations Analyst — title variant in notes) | *"Representatives spend time proving what they did rather than doing more work."* (Single observation in notes file; no verbatim repeats under other names.) | **Duplicated work & manual re-checking** | Representatives spend recovery time defending or re-verifying prior actions instead of progressing overdue accounts, slowing floor throughput. | **Medium–High** (direct quote in `SN-027` aligned with floor/operations concerns on wasted re-checking, though a single recorded note). |
| **Gareth Evans** (Senior Collections Team Leader — role label variant `SN-037` in notes) | Floor and review feedback on follow-ups slipping between shifts, undocumented rules behind `next_action_unclear`, and spreadsheet workarounds not written down anywhere. | **Delayed or missed follow-up** | Follow-up continuity across shifts or absences depends on memory and local workarounds rather than a visible system step, increasing slip risk. | **High** (consistent floor-level observation from the team leader responsible for shift hand-offs). |
| **Amina Rahman** (`SN-045`, `SN-118`, Head of Debt Recovery Operations — role label variant `SN-001` in notes) & **Priya Nair** (Product Manager) | Feedback on scaling beyond current caseload, protecting human judgement on complex cases, and needing canonical status/outcome definitions and confirmed sample coverage before shaping scope. | **Poor account-status & caseload visibility** | Inconsistent status definitions and unconfirmed coverage obscure true case state and make it harder to separate routine accounts from judgement cases. | **High** (raised across Operations Leadership and Product & Delivery reviews). |
| **Daniel Okoye** (Finance & Compliance Director) | Feedback that assumptions and scope must be clear and sensitivity-tested rather than locked prematurely, with hard savings separated from recovery uplift and no compliance risk introduced. | **Lack of confidence in numbers & value case** | Locking unvalidated figures or unclear scope risks a fragile business case and compliance pushback; testing ranges protects credibility. | **High** (clear, consistent requirement from Finance & Compliance governance). |

*Governance note: Unattributed entries (`SN-033`, `SN-035`) and unconfirmed duplicate-attribution artefacts (`SN-039`/`SN-079`, `SN-077`/`SN-078`) are excluded from high-confidence claims.*

---

## Task 2: Jobs-to-be-Done (JTBD) Statements

1. **Representative** *(Theme: Duplicated work & manual re-checking)*
   * **JTBD:** *When I pick up an overdue account during recovery work, I want to see what has already been done and what comes next without re-checking past work or proving my effort manually, so that I can spend my time moving accounts forward.*
   * **Linked Evidence:** Karl Lewis-Warren (`SN-027`: *"Representatives spend time proving what they did rather than doing more work."*).

2. **Operations Manager** *(Theme: Poor account-status & caseload visibility)*
   * **JTBD:** *When I oversee recovery across a large delinquent caseload, I want clear, consistent account statuses and a clean separation between straightforward and judgement-heavy cases, so that we can scale capacity without creating new backlogs or compromising complex decisions.*
   * **Linked Evidence:** Amina Rahman (`SN-045`, `SN-118` and feedback on scaling beyond current caseload, protecting human judgement, and avoiding new queues/backlogs).

3. **Finance Partner** *(Theme: Lack of confidence in numbers & value case)*
   * **JTBD:** *When I review the business case for recovery changes, I want hard operational savings separated from sensitivity-tested recovery uplift with clear scope definitions, so that I can back a realistic value case without compliance or assumption risk.*
   * **Linked Evidence:** Daniel Okoye (feedback on separating hard savings from uplift, testing ranges rather than locking unvalidated assumptions, clarifying scope, and avoiding compliance risk).

4. **Team Leader** *(Theme: Delayed or missed follow-up)*
   * **JTBD:** *When shifts change or a representative is away, I want follow-ups and next steps to stay visible and reliable across the team, so that overdue accounts do not slip or fall through informal workarounds.*
   * **Linked Evidence:** Gareth Evans (floor and review feedback on follow-ups slipping between shifts, undocumented rules behind `next_action_unclear`, and unwritten spreadsheet workarounds).

5. **Product Manager** *(Theme: Poor account-status & caseload visibility)*
   * **JTBD:** *When I shape scope and priorities before build, I want clear, agreed definitions for account statuses and outcome rules alongside confirmed evidence coverage, so that delivery solves real bottlenecks rather than building on shifting assumptions.*
   * **Linked Evidence:** Priya Nair (feedback on readiness milestones, canonical status/outcome definitions, and confirming sample coverage before shaping scope).

6. **Customer *(Inferred — not interviewed)*** *(Theme: Delayed or missed follow-up / customer journey friction)*
   * **JTBD:** *When I am behind on a payment and trying to resolve it, I want a clear path to settle straightforward balances or reach human support for complex or hardship situations, so that I can resolve my account without repetitive back-and-forth.*
   * **Linked Evidence:** **Inferred** from stakeholder proxies and design constraints on protecting human judgement and clean hand-offs (no customer interviews conducted).

---

## Task 3: Prioritise the Unmet Jobs

### JTBD Prioritisation Matrix (`High / Medium / Low`)

| JTBD Statement & Role | Frequency of Evidence | Business Impact | Relevance to Portal | Overall Priority |
|---|---|---|---|---|
| **1. Representative:** Clear view of account status & next step without re-checking or proving effort manually | High | High | High | **High (#1)** |
| **2. Operations Manager:** Clear, consistent account statuses & separation of straightforward vs. judgement cases | High | High | High | **High (#2)** |
| **3. Finance Partner:** Hard savings separated from sensitivity-tested recovery uplift with clear scope | High | High | Medium | **High (#3)** |
| **4. Team Leader:** Follow-ups & next steps visible and reliable across shift changes and absences | Medium | High | High | **Medium** |
| **5. Product Manager:** Agreed status/outcome definitions & confirmed evidence coverage before shaping scope | Medium | Medium | High | **Medium** |
| **6. Customer *(Inferred)*:** Clear path to settle straightforward balances or reach human support for complex/hardship cases | Low | Medium | High | **Medium** |

### Top-3 Justifications

#### 1. Representative — Clear view of account status & next step without re-checking or proving effort manually
* **Why it matters now:** Representatives spend daily recovery effort re-checking past actions and proving work rather than progressing cases.
* **Supporting evidence:** Task 1 duplicated-work theme anchored by Karl Lewis-Warren (`SN-027`: *"Representatives spend time proving what they did rather than doing more work."*), supported by floor and operational signals (`20.4%` duplicate-check flag, `25.2%` spreadsheet logging).
* **Phase 1 scope impact:** Focuses Phase 1 on clear case state and next-step visibility so a portal reduces re-checking rather than adding manual work.

#### 2. Operations Manager — Clear, consistent account statuses & separation of straightforward vs. judgement cases
* **Why it matters now:** More than 50 representatives manage **100,000+** delinquent accounts against **18+ status spellings** for ~12 logical statuses, making scaling without extra headcount or queues fragile.
* **Supporting evidence:** Task 1 visibility theme from Amina Rahman (`SN-045`, `SN-118` and feedback on scaling beyond current caseload, protecting human judgement, and avoiding new queues/backlogs) alongside Priya Nair's readiness feedback.
* **Phase 1 scope impact:** Prioritises canonical status definitions and clear routing boundaries between routine self-service and human judgement/specialist hand-offs before build.

#### 3. Finance Partner — Hard savings separated from sensitivity-tested recovery uplift with clear scope
* **Why it matters now:** Unclear scope and unvalidated assumptions put business-case credibility and compliance at risk before investment is locked.
* **Supporting evidence:** Task 1 value-case theme from Daniel Okoye's feedback on separating hard savings from uplift, testing ranges rather than locking unvalidated assumptions, clarifying scope, and avoiding compliance risk.
* **Phase 1 scope impact:** Steers Phase 1 toward bounded, measurable workflows with clear operational and financial definitions rather than relying on unvalidated uplift claims.