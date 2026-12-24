# 04 · Personal balance policies

[Specification index](README.md)

## What can actually be measured

Measure compliance with owner-defined care or outcome rules given the available observations. The result is a reproducible indicator of attention or an outcome. It does not diagnose health, certify financial security, measure happiness or establish that an activity caused an improvement. A confirmed subjective report is valid evidence for a subjective criterion.

A vertical can have several rules. Their thresholds, clocks and meanings are independent. No recommended frequencies are built in. The following values are illustrative inputs, disabled until chosen.

| Vertical | Example qualifying signal | Policy | Important exclusion |
| --- | --- | --- | --- |
| Health | A session the owner counts as physical activity | max_gap 3 days | A plan to exercise |
| Relationships | Meaningful contact, as defined by the owner | max_gap 7 days | Opening a messaging app |
| Economic sustainability | Receipt of earned income, recorded as yes without amounts | max_gap 6 calendar months | Applying for work, receiving a promise, drawing on savings |
| Productive contribution | Completed focused work on distinct dates | min_days 3 in 7 days | Counting several sessions on one day as several days |
| Rest and enjoyment | Time devoted to a chosen enjoyable activity | min_minutes 60 in 7 days | An activity assumed to be enjoyable by the agent |
| Owner-selected overload guard | Charged minutes of a specified effort | max_minutes 300 in 7 days | All other kinds of effort |

Economic security and the desire to earn regularly can have separate rules. A comfortable reserve never resets an income clock. An application can support a development target or a separate job-search practice rule. It cannot be a forecast of income received.

## Calendar and observation contract

Evaluate at the current revision, local date D and explicit observation cutoff. Historical replay uses only records available at that revision and occurrence dates ≤ D. All date arithmetic uses local civil dates, including across daylight-saving changes. A day deadline starts at local midnight of its due date. Calendar months use direct addition to the original date and clamp the day to the last valid day of the destination month. Never convert a month to 30 days.

The owner confirms which dates are covered for a rule. A signal confirms presence. Coverage.source identifies the confirmation and the journal stores the cutoff. A coverage interval means all qualifying occurrences for that rule in those dates have been reported, including none. Coverage through today means through the reading cutoff only. If later on the same day, reconfirm today's completeness before asserting absence. An interval ending on the current day cannot certify the remainder of that day. After midnight, include that day in a gap until confirmed through its end. A report covering closed dates requires no daily re-confirmation. Carry the confirmation cutoff in the journal. Missing coverage is not a zero. A report about one rule cannot complete another.

A rule starts at since. Earlier positive evidence is eligible only if explicitly confirmed against that rule's definition. Evaluate a rule only when since ≤ D. Before that date it is inactive. Configuration alone is never evidence of care.

## Policy functions

Each rule yields status, pressure in [0,1] or null, observed value, cutoff, last contributing evidence, coverage gaps, due date where computable and plain-language reason. Keep unrounded values for decisions. Display at most one decimal place in percentages. Store warningPct as an integer and let w = warningPct / 100.

### A. Maximum interval between events

Require policy=max_gap, unit=day or month, span=N positive, threshold=null. Each signal has value 1. Let L be the most recent qualifying date. If present, use it as anchor A. Otherwise use since as a **grace-period anchor**, explicitly labeled. The latter is not a performed action.

- Due date F = A + N units. Define T = calendar days between A and F and t = days between A and D.
- If L exists and D = L, pressure p = 0 and status is met. Otherwise an exact age requires complete coverage from L+1 through D, or since through D if no event has been observed. Empty ranges are complete.
- With complete coverage, p = min(1, t/T). Use due if D ≥ F, watch if p ≥ w, otherwise within. Return days past due separately as max(0, D−F). Within a grace period indicate “no qualifying event yet”.
- With incomplete coverage, return unknown and p = null. The latest known event gives only an upper bound on pressure. F is a provisional deadline. If the bound could cross the warning point, ask about missing dates before alerting. A confirmed occurrence today always resets its own rule.

Example: a qualifying event on May 1 and a 3-day limit gives May 4 as the first due day. With w = 0.65, May 3 is watch at 2/3. A second session on May 1 does not move the deadline.

### B. Minimum frequency or duration

For min_days or min_minutes, use unit=day, span=N, threshold=Q>0. Window is [D−N+1,D]. For min_days require Q ≤ N, value 1 per signal and count unique qualifying dates. For min_minutes sum measured minutes, Q ≤ 1440N. Call the result x.

- If x ≥ Q, return met and p=0 even if reporting is incomplete. Positive evidence already suffices.
- If x < Q and the window precedes the initial policy history in part, accept explicit retrospective coverage. Otherwise any incomplete window returns unknown, with observed x as a lower bound.
- With complete coverage, p = max(0,1−x/Q). Return shortfall and the missing days or minutes when p>0. The word shortfall describes this rolling window, not a missed future appointment. Elevate the shortfall for attention when p ≥ w.

### C. Maximum duration guard

For max_minutes use the same day window and minute constraints. Let x be observed minutes. Pressure p = min(1,x/Q). If x ≥ Q, return limit at equality or exceeded above it, even with incomplete history. Report the known excess. Otherwise require complete coverage, return unknown on gaps, watch at p ≥ w and within below that. A proposal that would cross a confirmed hard cap is excluded. The owner may revise the cap explicitly. A protective rule never earns credit for consuming more minutes.

Use kind=cost for max_minutes only. Use care, practice or outcome for the other rules. The rule definition must identify whether it measures a completed action, an external result or an explicitly reported effect. The agent cannot infer an outcome from intention.

## Composition and uncertainty

For each active balance target, keep every rule visible. The vertical pressure is the maximum of its known pressures, with a partial flag if any rule is unknown. All unknown gives null. Report every due, exceeded or limit signal independently. The most satisfied vertical cannot cancel a warning in another.

For optional reporting let W be the sum of priorities across active balance targets. Compute a lower pressure bound using 0 for unknown rules, and an upper bound using 1, before taking each vertical maximum. For each bound compute the weighted sum of vertical maxima divided by W. The **coverage-of-needs interval** is [1 − upper pressure, 1 − lower pressure]. Also show known rule count / active rule count. With W=0, report “no balance policies”. Never show the interval as a score of the person's wellbeing. Never use a shrinking uncertainty interval as proof of improvement.

For comparing an action at the same cutoff, freeze rule definitions, priorities and available coverage. Show the before and conditional after values for every changed rule, the resulting vertical maxima and any strain. Explicitly label predictions. Recompute realized changes from confirmed signals only. Across days, disclose expiring window entries, time elapsed, late reports and policy changes. A day-to-day delta alone is not an attribution of benefit.

## Disproportionate attention

Use a separate max_minutes guard when time in an activity family itself matters. Its meaning must define which minutes count. A support link alone does not charge minutes to any rule. If several verticals benefit, their signal totals are independent and must never be summed to estimate elapsed focus. A high share of one category may be appropriate. A high share together with an unmet rule elsewhere is a reason to explain the trade-off, not a mandate to redistribute time equally.
