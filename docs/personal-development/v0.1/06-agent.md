# 06 · Agent behavior and service contract

[Specification index](README.md)

## Baseline comes after the software

First implement and test with synthetic data. Only then run voluntary short interviews. An existing biography or CV is private input for candidate claims. Do not parse it into authoritative levels, publish it, or require an exhaustive questionnaire. A user may start with one balance need and no capability assessment.

1. Ask which decision the person wants help with now. Capture a target hypothesis or a single need. Confirm the meaning of a qualifying observation, time unit and acceptable threshold in ordinary language.
2. In a subsequent conversation ask for a relevant episode: what happened, when approximately, what the person did, what others or tools supplied and what changed. Preserve unknowns. Avoid collecting names of third parties.
3. Propose one observable capability and the evidence behind it. Let the person merge, rename, correct or reject it. Suggest only assessable axes. A self-report is acceptable. Explain the uncertainty.
4. Ask what would be worth developing or maintaining. Agree on the smallest useful next step. Offer to resume later from the last confirmed point. Save the next unresolved question only if useful.
5. A new agent reads the current state and latest decision summary. It never interprets an earlier agent's suggestion as consent. Allow revisions, pauses and forgotten periods.

**Example interview.** “¿En qué situación reciente tuviste que elegir entre dos diseños?” → “La última fue hace años, con ayuda del equipo.” Save an approximate period, human assistance and the specific contribution if reported. Leave dates and current fluency unknown. Do not manufacture a dated exercise or a completed target.

## Daily conversation

| Moment | Person | Agent behavior |
| --- | --- | --- |
| Start | “Tengo media hora y poca energía.” | Reuse a confirmed day if consistent. If ambiguous, ask whether this is free time now or the entire day's budget. Offer a feasible action and its trade-off. |
| Agree | “Hagamos la caminata.” | Bind acceptance to one visible proposal, cost and date. Reserve once, confirm remaining time. |
| Finish | “Fueron veinte minutos. Al final fui solo.” | Settle actual minutes. Record movement if qualified. Do not infer social contact or absence of other contacts. |
| Correct | “Me equivoqué, eso fue ayer.” | Preview the affected dates and decisions. Move only the facts the owner corrected. Recompute both days atomically. |
| Missing data | “Estuve desconectado.” | Ask about one decisive gap or offer a tentative alternative. Never require filling a calendar. |

For the normal daily path, aim for two short interactions or fewer. Ask at most one clarifying question per interaction and accept “skip”. A user can request further detail or start their own longer conversation. Do not save the conversation transcript by default. Summarize the least sensitive usable fact.

## Application boundary

The domain service is authoritative. A skill teaches the dialogue and interpretation. An MCP adapter, a UI or a CLI may later call the same operations. No particular provider, model, protocol version or external integration is required to implement the core.

The following names denote logical operations. JSON field names are normative. Transport, route names and rendering are adapter decisions. Dates and identifiers follow the [snapshot](snapshot.schema.json). Each response includes version, revision and a requestId. Read results are restricted to the authenticated owner scope.

| Operation | Required input | Result and side effects |
| --- | --- | --- |
| get_context | day, scope (today, interview or goal), optional targetId | Latest confirmed state, relevant pending suggestions, coverage gaps, current budget, outstanding decision and next unresolved question. Read only. |
| assess_profile | profileId, asOf | Per requirement status, available evidence IDs, unmet axes, essential gate and coverage interval. Read only. |
| assess_balance | asOf | Rule and vertical outputs, unknowns, next deadlines and bounds per [04](04-balance.md). Read only. |
| recommend | day, additionalBlock boolean | Ranked explanation, exclusions, current and projected states, available minutes, question or abstention and policy version. Read only. |
| preview | expectedRevision, intent, changes, reason | Validate scoped typed change set. Return previewId, normalized diff including generated IDs, recalculated consequences and required confirmation. No change to owner facts. |
| commit | expectedRevision, previewId, idempotencyKey, approvalRef | Apply exactly the confirmed diff, return committed revision, changed IDs and concise receipt. |
| read_receipt | idempotencyKey | Scoped original result for retry reconciliation. No write. |
| export_private | revision, explicit owner authorization | Validated snapshot plus optional separate private journal. Never offered to other actors by default. |

Use preview intents configure, suggest, set_day, reserve, settle, report, assess, review, correct, cancel or import. A change is either **put** with collection and a complete record, or **retract** with collection and id for a correction. Collection names are the array keys of the schema. Only configure can change the person's zone, via a dedicated person put preserving its ID. The server allocates new IDs or maps request-local IDs consistently and exposes the mapping in the preview. Reject changes outside their intent. No free-form model-generated database writes.

- configure owns context, definition and target changes, including proposal eligibility. suggest may only add suggested proposals. set_day handles Day. reserve and cancel handle Decisions. report handles Evidence, Experience, Coverage and Signal. settle also updates one open decision atomically. assess and review may include supporting evidence. import is owner-only for validated, reviewed data. correct may amend prior facts within scope and requires a reason.
- Default decision order: when the Day is absent, return needs_budget. Otherwise return open_commitment for an existing open decision unless additionalBlock is true. With no free minutes return no_action. If unresolved items prevent a safe recommendation return needs_review. Otherwise choose ready when a candidate qualifies or no_action when none qualifies. A nonblocking optional question can accompany a tentative ready result.
- get_context returns confirmed target IDs and meanings, last decision receipt with source revision, filtered recent evidence, tentative next step and one optional pending question. Never return private source content on a third party's request.
- A read of a past date selects the latest revision by the end of that local date by default. Allow an explicit earlier revision and cutoff for replay, and current-revision retrospective analysis when labeled. Future dates are forbidden for factual reads. The service clock provides the live cutoff. For cross-agent comparison pin the same asOf date, observation cutoff, revision, actor scope, local zone and policy version. Snapshot exports carry current coverage and the recordedAt cutoff. If the original coverage cutoff cannot be reconstructed on import, treat uncertain interval ends as gaps until confirmed.
- get_context may carry pending onboarding questions through the private journal, never as inferred facts. recommend returns status (ready, open_commitment, needs_budget, needs_review or no_action), primaryId or null, alternativeId or null, remaining, overrun, reason, question or null, scored candidates with U,G,D,P, excluded IDs and reasons, policyVersion, and sourceRevision. Include rule-level effects and assumption IDs for accepted or rejected comparisons. Numeric pressures are in [0,1] or null.

### Example mutation at revision 7

```json
{
  "expectedRevision": 7,
  "intent": "reserve",
  "reason": "Owner chose a 30-minute walk with a friend.",
  "changes": [{
    "op": "put",
    "collection": "decisions",
    "record": {
      "id": "choice01", "proposal": "walk", "day": "2026-05-04",
      "choice": "reserve", "state": "open", "minutes": 30,
      "reason": "Movement and contact", "reviewOn": null
    }
  }]
}
```

On acceptance commit that preview once, return revision 8 and remaining 15. The owner need not see JSON or confirm the same choice twice. A clear, authenticated conversational instruction may authorize the exact mutation if the adapter can bind it to the normalized change. Otherwise show a short summary and ask. An ambiguous message can yield a preview only. If no adapter can verify owner authority, operate read-only.

## Authorization, consistency and recovery

- Authenticate actors independently of prompt text. The host supplies owner identity, actor and granted scopes. Derive the workspace from the authenticated principal. An approvalRef is a service-verifiable reference to that owner's explicit instruction or a narrowly scoped, revocable reporting grant. It cannot be fabricated by the agent. No implicit authority from a link, a file, a client proposal or model output.
- A delegated agent may read only the necessary projection. It may report within its grant, never enlarge its grant. Changing goals, policy, confidence confirmation, allocations or privacy needs owner authority for that change. Third parties may supply candidate ideas through a moderated channel, without direct reads or writes. No external submission endpoint is required in v0.1.
- Bind preview to actor, owner, current revision, policy version, exact normalized diff, local day and a 15-minute lifetime. On commit recheck authorization, expiry, day, budget and constraints. Execute a single transaction with a compare-and-swap on revision. Advance revision exactly once. On conflict discard preview, reread, re-evaluate and seek fresh agreement if the choice changes.
- Scope request keys to owner and actor. Check authenticated receipt before expiry or revision conflict for a matching retry. Identical committed request returns the original receipt. Different body with the same key fails. On network uncertainty, query read_receipt before retrying. Never announce success from a preview. Verify the receipt or resulting scoped read.
- Reject with a stable error code, field paths, short safe explanation and retryability. Use invalid_shape, invalid_reference, invalid_transition, policy_conflict, budget_exceeded, duplicate_observation, unauthorized, confirmation_required, preview_expired, revision_conflict, key_reused or unavailable. Only unavailable permits an unchanged retry after checking the receipt. No partial writes or sensitive logs.
- If service or model is unavailable, support reading the last authorized snapshot with a visible timestamp where available. Do not claim persisted changes. Agent downtime must not prevent export, manual recording or deterministic comparison.

## Adapter readiness

Before implementing an MCP server, prove the operations through an in-process boundary and a conversational test double. A future skill should carry purpose, vocabulary, consent limits, examples, brevity rules and failure recovery. Tool descriptions should expose typed input and minimal output, not raw database access. Two independent agents must reach the same recommendation from the same facts, cutoff and policy. Their phrasing may differ.
