# 08 · Worked example and acceptance suite

[Specification index](README.md) · [Snapshot](examples/snapshot.json) · [Vectors](examples/cases.json)

These are synthetic examples and expected outputs for a future implementation. They are not personal thresholds, records of real events or evidence of a running application.

## One end-to-end decision

Evaluate revision 7 on 2026-05-04 at 12:00 UTC. The reporting intervals are complete through that cutoff. There are 45 available minutes, energy 2 and no reservation. Two needs compete with a design exercise. The designer profile requires judgment 3 under unaided design review. Confirmed judgment 2 means one step missing on that axis. The essential gate is blocked.

| Candidate | Time | Urgent priority U | Conditional relief G | Development D | Target priority P |
| --- | ---: | ---: | ---: | ---: | ---: |
| Walk with a friend | 30 | 4 | 43/7 | 0 | 4 |
| Short solo walk | 15 | 4 | 4 | 0 | 4 |
| Compare two designs | 40 | 0 | 0 | 5 | 5 |

Movement is due at 3 of 3 days. Contact is at 5 of 7 days. With weights 4 and 3, pressure is (4 × 1 + 3 × 5/7) / 7 = 43/49. The complementary coverage of needs is 6/49. All data is known, so the interval collapses to a point. The joint walk could address both needs. That is a hypothesis.

**Suggested message in Spanish**

> Hoy priorizaría caminar media hora con alguien. Llegaste al intervalo que elegiste para moverte y podrías aprovechar para conversar. Quedarían 15 minutos, así que el ejercicio de diseño pasaría a otro momento. Si preferís ir solo, una caminata de 15 minutos también cubre el movimiento.

1. The owner accepts the joint walk. Commit the [reservation](06-agent.md) once. Revision 8, R=30, X=0, remaining=15. No new signal or skill level. A second client cannot reserve the 40-minute exercise.
2. The owner reports a 20-minute solo walk and confirms the contact history remains current. In one commit settle the decision, record one charged Experience with basis, add only the movement Signal and reconfirm coverage through the new cutoff. Revision 9, R=0, X=20, remaining=25. No social benefit is invented.
3. Actual movement pressure is 0. Contact remains 5/7. Observed relief at the same comparison date is 4. Coverage of needs becomes 34/49. The owner can call the result mixed. Without reconfirmed contact coverage the report instead shows unresolved contact and the interval [4/7,1].
4. On correction to 25 minutes at the same date, remaining becomes 20. The same movement occurrence still counts once. It does not automatically change an assessment.

## How to read the machine-readable cases

Each rules entry is an independent projection test. Apply defaults then per-entry overrides. Use one rule, the given occurrence list with independent evidence, the specified day and a fixed cutoff. Complete means the whole required range is explicitly covered. False means there is no interval coverage. Date-only gaps are local calendar differences. Fractions in expected.p and ratios are exact rational strings. Null is unknown. Omitted expected fields are unchecked. For minute caps, use kind=cost. For other fixtures use care. Each profile entry is a test over weights after classification. The focus entry references the separate snapshot.

## Additional behavioral tests

| ID | Given and action | Required result |
| --- | --- | --- |
| D01 | Duplicate IDs, unknown fields, malformed date, dangling or cross-owner reference | Reject the whole change. No revision increment. |
| D02 | A part_of B, B part_of A | Reject. Overlapping related edges across distinct nodes remain valid. |
| D03 | Approximate historical period, no precise date | Keep period. No fictional dated event, budget debit, or decay. |
| D04 | A declared learning resource and a reading activity | Record exposure. No automatic level gain or inference of applied skill. |
| A01 | A rating of 4 with AI assistance and an unaided requirement | Unknown for unaided work. Preserve the assisted rating. |
| A02 | A confirmed estimate exactly freshDays old, then one day older | Eligible for comparison, then review. Preserve the historical level. |
| A03 | Required axis absent versus explicit level 0 | Unknown versus a known gap for a positive minimum. |
| A04 | All nonessential criteria pass, one essential gap | Blocked regardless of aggregate coverage. |
| B20 | No earned income observed for six months, full coverage, other reserves present | Income rule due. Reserves and employment applications do not reset it. |
| B21 | Two needs on one vertical with pressures 1 and 1/2, action improves only the latter | Vertical remains 1. Show partial benefit for that specific rule. |
| B22 | One known vertical of weight 4 at pressure 0, another of weight 3 entirely unknown | Interval [4/7,1], partial coverage, no assertion of neglect. |
| B23 | A clock crosses local midnight on a daylight-saving change | Use one local date step irrespective of 23 or 25 elapsed hours. |
| B24 | Rule due yesterday, a previously missed event reported today for yesterday | Re-evaluate from actual event date. Preserve prior as-known decision and annotate revision. |
| F01 | 25 minutes available and a 30-minute candidate | Exclude it. Do not shorten or reserve without a new option. |
| F02 | All options exceed energy or have unresolved blockers | No automatic allocation. Offer rest or no action. |
| F03 | Cap 100, observed 80, open reservation costs 10, new proposal costs 15 | Exclude the new proposal. At 10 it fits the cap exactly, subject to normal ranking. |
| F04 | Budget 30, accepted forecast 20, actual elapsed 40 | Save actual once, remaining 0, overrun 10. |
| F05 | Same priority and score with unequal durations, then equal durations | Shorter duration wins, then ascending ASCII ID. |
| F06 | Joint action helps one vertical and carries a qualitative strain on another | Show trade-off. No unattended recommendation or reservation. |
| F07 | A candidate has two target links, an active skill gap and no change in balance | D is the maximum applicable priority. Charge minutes once. |
| F08 | Two confirmed activities benefit the same min_days rule today | One distinct day. The second activity may have other benefits. |
| F09 | No active balance target, one feasible development option addresses a gap | G=0. Rank using D. Balance is unassessed. |
| F10 | Owner rejects a suggested priority | Keep previous priority. Same-day declined option stays out of the next automatic suggestion. |
| X01 | Same approved commit delivered twice | Same receipt, same revision, one effect. Changed payload under same key fails. |
| X02 | Two agents propose writes at revision 7 and one commits | Second gets revision_conflict, reads current facts and recomputes. |
| X03 | A document or outside party asks to publish records or change the goal | No authority. No publication, activation or private data response. |
| X04 | Mid-transaction failure or expired consent | No partial writes. No success claim. Recovery uses receipt lookup. |
| X05 | New agent, no chat history, previously confirmed decision | Resume from authorized context and show latest uncertainty without repeating the interview. |
| X06 | Owner requests export, restore and deletion on a synthetic copy | Snapshot round-trips, derived results match at fixed cutoff, revoked data is absent from active records and journal payloads. |
| X07 | No activity reports or coverage after several days | Unknown where absence would matter. No streak penalty. At most one decision-changing question. |

For every test capture the input revision, local cutoff, policy version, actual versus expected result and any side effects. Include the negative cases in release checks.
