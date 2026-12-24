# 02 · Logical model and invariants

[Specification index](README.md) · [Normative snapshot shape](snapshot.schema.json)

One private workspace belongs to one Person. The snapshot is the current projection at one revision. It is a portable interchange model. A future adapter may persist the same facts in relational tables. All references below are logical foreign keys within that owner. Singular IDs identify records. Arrays of IDs represent many-to-many joins, unique per pair. The schema is closed. Validate dates and date-times with format checking enabled.

## Capability, context and evidence

```mermaid
erDiagram
    PERSON ||--o{ CONTEXT : states
    PERSON ||--o{ ASSESSMENT : receives
    CAPABILITY ||--o{ ASSESSMENT : assessed
    CAPABILITY }o--o{ KNOWLEDGE : uses
    CAPABILITY ||--o{ RELATION : source
    CAPABILITY ||--o{ RELATION : destination
    EXPERIENCE }o--o{ CAPABILITY : exercises
    EXPERIENCE }o--|{ EVIDENCE : cites
    ASSESSMENT }o--|{ EVIDENCE : cites
    PROFILE ||--|{ REQUIREMENT : contains
    CAPABILITY ||--o{ REQUIREMENT : required
    PROFILE ||--o{ DEVELOPMENT_TARGET : selected
```

| Record | Interpretation and references |
| --- | --- |
| Person, Context | IANA time zone and stable owner ID. Each dated statement carries a kind, source and confirmation. Only confirmed statements may be presented as the owner's views. Preferences can change. Preserve older versions. |
| Capability, Knowledge, Relation | An action with a context and an observable success criterion. Knowledge is a concept it can use. Both endpoints of a relation are capabilities. Child → parent for part_of, contributor → recipient for supports. Store related once with smaller ID first. |
| Evidence, Experience | A source with optional locator and observation date. An experience is a performed action, including retrospective work, linked to evidence, capabilities and learning resources. One event can support multiple assessments. Keep contributions and outcomes explicit. |
| Assessment | A dated estimate for one capability, task context and assistance mode. Each basis ID points to Evidence. Confidence and rationale apply to the stated coordinates. See [assessment](03-assessment.md). |
| Profile, Requirement | A reusable specification of desired behavior. Requirements are embedded and keyed by capability, context and mode within a profile. A proposed opportunity can reference a candidate profile without making it a target. |
| Resource | Reading, exercise material, equipment or other aid linked to capabilities. Time and energy are constrained by Day. Financial limits and unavailable resources are explicit constraints in this version. |

## Needs, decisions and results

```mermaid
erDiagram
    VERTICAL ||--o{ BALANCE_TARGET : protected
    BALANCE_TARGET ||--o{ RULE : defines
    RULE ||--o{ SIGNAL : qualifies
    RULE ||--o{ COVERAGE : reported
    RULE ||--o{ FORECAST : predicts
    PROPOSAL ||--o{ FORECAST : contains
    PROPOSAL }o--|{ TARGET : serves
    PROPOSAL }o--o{ CAPABILITY : practices
    DAY ||--o{ DECISION : budgets
    PROPOSAL o|--o{ DECISION : chosen
    DECISION o|--o| EXPERIENCE : fulfilled
    EXPERIENCE o|--o{ SIGNAL : supports
    DECISION ||--o{ REVIEW : evaluated
```

Target is a tagged union. A development target selects exactly one profile. A balance target selects one vertical. Both have a rationale, lifecycle and owner priority 1–5, with 5 highest. Drawings omit owner links and repeated joins for legibility.

| Record | Interpretation and references |
| --- | --- |
| Vertical, Rule | Vertical describes what is valued. Each rule belongs to a balance target and states what counts, its unit, window, warning point and effective date. Keep separate rules for independent needs. |
| Signal, Coverage | A positive amount of an observed indicator on a local date with an Evidence ID. Optional Experience link. Coverage records a reporting interval known complete for that rule, including zero. Coverage itself is never a positive signal. |
| Proposal | One candidate action. Includes origin, source, why it might help, how to check it, target and capability links, resources, time, energy and unresolved blockers. A forecast is an expected qualifying value on one rule. Effects describe supported, strained or mixed verticals separately from measurable forecasts. |
| Day, Decision | One local day's available discretionary minutes and energy. A decision records the agreed allocation or reason to skip. Join on day within the owner. A decision may cite a proposal. |
| Review | A later evaluation of one decision against its original hypothesis and check. Evidence may be self-report. A mixed result can preserve both benefit and cost. |

## Constraints beyond JSON Schema

1. Use opaque stable ASCII IDs, globally unique within the owner, case-sensitive. No dangling, self-referential or cross-owner references. Reject duplicate logical keys, duplicate targets inside arrays, directed cycles in part_of and self-edges. Other graphs may overlap. Never add a capability score to its parent's score.
2. Person.zone determines the local calendar. Dates are Gregorian. Store audit timestamps in UTC. A zone change applies prospectively and preserves historical local dates. Evidence.observedOn may be unknown. Experience has either a known day or an approximate period string, never both. A historical interval cannot generate artificial event dates or minutes. Future actions belong in proposals. Signals, completed experiences, assessments, coverage ends and reviews cannot be future facts at commit.
3. A profile requirement has at least one non-null minimum. Assessment has at least one known axis. Use the same case-sensitive, trimmed context key in requirements and assessments. Enforce unique confirmed assessments per capability, context, mode and asOf. A correction at the same key supersedes the earlier revision.
4. At most one active balance target per vertical and one active development target per profile. An active balance target has at least one effective rule. Rule meaning includes inclusion and exclusion criteria. Changing the meaning or window requires a replacement rule and retirement of the former configuration by retiring the old target and creating its replacement with a new ID. Reuse earlier evidence only through an explicit confirmed mapping. Do not reset a clock by silently changing a label.
5. Coverage uses inclusive dates with from ≤ to. Merge adjacent and overlapping coverage for evaluation. A signal must have an evidence reference. At most one signal per rule and linked experience. For unlinked signals use one per rule, basis and day. A linked signal requires the same known day as the experience. For minute rules its value cannot exceed the known duration. Total qualifying minutes per rule per day cannot exceed 1440. Concurrent benefits across rules are allowed. Do not count the same observed minutes twice within a rule.
6. Proposal targets reference Target, capabilities reference Capability, resources reference Resource. One forecast per rule. The parent target must be linked. Effects identify verticals with a note and cannot replace measured forecasts. One effect per vertical, use mixed if needed. If a suggestion lacks a target, keep it in the dialogue until linked to a draft or existing target. To be eligible, every active development link needs an explicit rationale and a matching required capability. A balance-only activity may have zero capability links. Empty constraints means no known blocker. Any unresolved entry blocks reservation.
7. Day dates are unique. A reserve must link an eligible proposal and match its full minutes. A smaller version is a separate choice. A rest decision may reserve positive protected minutes without a proposal. Deferred or declined decisions use zero minutes and are settled immediately. Only open decisions can be cancelled or settled. At most one open reservation per proposal per day. A linked experience belongs to a settled reserve or rest on that date, with known minutes and charged=true. For a skipped reservation use cancellation, never invent an experience.
8. Charged experiences have a day, a duration and a Day record. Charge reported elapsed focus once, even with several goals. Optional background activities may be uncharged and still produce signals. Merge concurrent reports into one charged episode or apportion minutes with owner confirmation. No automatic addition of overlapping reports. Review.decision must point to a settled or cancelled decision with asOf on or after its day.
9. A contribution to wellbeing may be an outcome independent of any scheduled action. Observation outside the focus budget is valid. Enjoyment and rest require no productivity justification.

## State transitions

- Target: draft → active ↔ paused → retired. Draft and active may also retire directly. Retired is terminal.
- Proposal: suggested → eligible ↔ paused → retired. Suggested or eligible can retire directly. Pause or retire linked commitments only after resolving their open decisions. A new external suggestion always enters as suggested.
- Decision: open → settled or cancelled. Outcomes and forecasts remain separate. A reservation refers to the exact proposal and policy revision agreed at creation. Preserve the before-image when editing a subsequently changed proposal.
- A valid historical correction creates a new revision with the original reference and reason. Never rewrite an earlier decision explanation to imply the corrected information was known then.

## Storage contract

The service owns IDs, permissions, revision, recordedAt and audit metadata. One transaction validates the final cross-record state. Use the snapshot plus a private change journal with revision, actor, operation, owner authorization scope, event time, changed IDs, previous and resulting values, decision basis and request key. Journal entries enable replay and correction, subject to deletion policy. Derived quantities such as age, gaps and recommendations are reproducible views rather than additional owner facts.
