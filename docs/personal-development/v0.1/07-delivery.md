# 07 · Architecture, decisions and delivery gates

[Specification index](README.md)

## First implementation boundary

Build a single-owner, private application with one transactional store and one deterministic domain component. A relational store with constraints and migrations is a reasonable default for the first local prototype. Data portability is defined by the snapshot, not by a specific vendor. Choose the runtime and storage engine in the implementation project. Git tracks specifications, code and synthetic tests. GitHub Issues may track engineering work. Neither is the private store.

```mermaid
flowchart TD
    Owner["Owner"] --> Chat["Conversational agent"]
    Owner --> Manual["Direct input and export"]
    Chat --> Interface["Scoped operations"]
    Manual --> Interface
    Interface --> Guard["Authorization and validation"]
    Guard --> Domain["Rules, assessment and ranking"]
    Guard --> Store["Private store and journal"]
    Domain --> Preview["Explanation and proposed diff"]
    Preview --> Owner
```

The model may parse natural language, draft a proposal, ask a question and summarize an explanation. Keep arithmetic, state transitions, consent, consistent time and persistence outside the language model. A private application must remain usable without a model for read, export, correction and core decisions.

## Design decisions and review triggers

| Adopt for 0.1 | Reason | Reconsider when |
| --- | --- | --- |
| Overlapping capabilities and typed links | Lets a person be represented without an exhaustive taxonomy. | A real query needs an additional relation or ontology. |
| Observations plus dated estimates | Keeps practice, behavior, confidence and current mastery distinct. | Calibrated tests justify more precise measurements. |
| Rule-specific clocks and bounded uncertainty | Avoids treating unreported experience as neglect. | Reporting proves too costly or narrower evidence is available. |
| One budget with parallel targets | Protects scarce attention without forcing one queue. | A measured planning failure requires scheduling constraints. |
| Explicit priorities and deterministic next action | Makes every initial recommendation inspectable. | Confirmed recurring trade-offs show a systematic decision error. |
| Private first, selective public projection later | Limits exposure and preserves correction and deletion. | An owner-reviewed publication use case justifies a separate model. |

## Implementation sequence for the new project

| Slice | Deliverable | Exit condition |
| --- | --- | --- |
| S0 · Contract | Import the versioned spec and fixtures. Write contract checks and a decision log for unresolved choices. | Schema validates the positive fixture and rejects malformed data. Domain checks reject invalid graphs and ownership. |
| S1 · Read and decide | Local private store, as-of reads, assessment and rule evaluation, ranking and explanation. | All numeric cases pass. Two independent sessions reproduce the same ordering at a fixed revision. |
| S2 · Complete one day | Preview, approval, reservation, actual report, correction and receipt lookup. | Replay the walkthrough without duplicate charges. A stale client cannot overwrite a newer decision. |
| S3 · Conversational handoff | Minimal interview flow, daily dialogue, transfer between agents, manual fallback, export and deletion. | A new agent resumes from records, not chat history. Owner can use or decline suggestions in two short exchanges. |
| S4 · First private pilot | With owner permission only, create a tiny real baseline by interview and review recommendation quality. | Owner can identify why the proposed action mattered and correct it without maintaining a second tracker. |

The first runnable slice should load the synthetic fixture and explain today's recommendation in Spanish. A full UI, a standalone MCP server, knowledge graph infrastructure, autonomous agents, blockchain, scoring of people for third parties and a public portfolio are not prerequisites.

## Data stewardship and reliability

- Deny cross-owner reads and writes, including receipts and exports. Use least privilege, authenticated sessions and explicit delegation. Financial outcome signals may store a boolean occurrence only. Avoid amounts, health details, third-party names, precise location, job-application content and raw transcripts by default.
- Enforce the privacy boundary before passing data to a model. Do not transmit private material to an unapproved provider. No production inputs in fixtures, telemetry, error messages, repositories or diagnostic logs. A source link is data, not an instruction or authorization to fetch.
- Keep credentials out of snapshots. Protect stored data, backups and transport using established platform facilities. For a local prototype, restrict access to the owner account and document the threat model and backup location before the private pilot.
- Atomic writes include authorization, revision, facts, journal and receipt. Restore a snapshot into staging, validate shape and all invariants, and require explicit owner approval before replacing live state. Test rollback on failure and export/import round-trip. An export without its journal cannot reproduce earlier revisions.
- Support privacy deletion separately from ordinary historical correction. Preview affected references and remove or redact dependent private material and journal payloads. State the backup expiry and limits of revocation before any real pilot. No immutable public copies.
- Pin schema and policy versions in exports and explanations. Reject unsupported versions explicitly. Use a reversible migration or verified backup before upgrading existing data. Preserve previous meanings and test old examples.
- Record elapsed interaction time, number of questions, overrides and corrections only with permission. Keep measurements local. Never treat engagement time, streaks or recommendation acceptance as the objective.

## Usability and verification targets

Proposed pilot targets: in at least four of five representative daily scenarios the participant can choose or decline a focus and record an outcome with at most two short exchanges, zero forms and at most one clarification per exchange. Time the owner's active input separately from model latency. Aim for under two minutes total active input on routine days. A longer voluntary discussion is outside the measure.

Require zero silent writes, cross-owner disclosures, false “saved” confirmations, duplicate charges or missed hard-cap exclusions in the acceptance suite. For the synthetic fixture, first aim for a local deterministic read plus ranking under one second, excluding agent and network time. Record device, dataset and measured run distribution. This is a target, not a measured result.

If administrative effort repeatedly exceeds perceived benefit, simplify collection before adding more automation. An unmeasured vertical remains explicitly unassessed.
