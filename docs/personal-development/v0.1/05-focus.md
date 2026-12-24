# 05 · Selecting the next use of attention

[Specification index](README.md)

## One shared budget

The owner specifies today's available discretionary minutes **after** fixed commitments, together with available energy 0 (depleted), 1 (low), 2 (moderate) or 3 (high). A proposal declares the minimum energy it requires on the same scale. Energy is an eligibility condition, not a second currency.

Let B be Day.budget, R the minutes of open reserve and rest decisions and X the minutes of charged experiences on that date.

**Remaining = max(0,B−R−X). Overrun = max(0,R+X−B).**

Opening a reservation consumes capacity. Reporting completion replaces its reservation with actual elapsed focus in the same transaction. A cancelled reservation releases all its minutes. Partial work closes the reservation at actual cost. A later continuation needs a new decision. If start-of-day reporting is missing, accept a known occurrence as uncharged when it falls outside the chosen budget. For a reported discretionary charge without an available budget, request the budget or leave the charge pending in a preview. Preserve an overrun or a reduced budget as an actual condition and suppress further reservations until capacity exists. Never reject an accurate report because it overran the plan. Reservations expire at the end of their local date as cancelled with reason “outcome unknown” unless settled. Expiry makes no assertion about behavior. A confirmed late report can correct that outcome.

In an absent Day return needs_budget. If a reservation remains open, lead with the existing commitment and its remaining budget. Only rank another block on explicit request. Reserve at most one new option per acceptance. Independent lines of learning may coexist.

## Proposal funnel

Anyone may propose a resource, practice, test or change of direction. The owner decides which proposals become eligible. For each option the agent should be able to say, in ordinary language, what would be done, which target it serves, roughly how much attention it costs and what observation could change the next decision. An action that protects a vertical requires no artificial learning goal.

### 1. Feasibility

Exclude non-eligible proposals, items without an active linked target, unresolved constraints, energy above availability, duration above remaining budget and proposals already reserved or declined today. Defer with reviewOn excludes until that day, or through today if absent. Do not recommend an unchanged proposal twice after completion on the same date unless the owner asks. An explicit owner veto always wins.

For a rule to receive a forecast, the option must meet its declared qualification if completed and the owner must have accepted that mapping. Time forecasts cannot exceed the proposed minutes, binary values equal 1. No forecasts for outcome rules. An activity intended to influence an external outcome can instead serve a separate practice rule. A linked cost rule requires its full in-scope duration. A missing or uncertain applicable cap mapping produces needs_review. The scope of a cap is identified by the owner during configuration. Before eligibility, the agent presents any ambiguous scope or classification for confirmation. Treat proposed mixed or negative impacts without a quantified guard as a disclosed trade-off requiring explicit owner choice, outside automatic ranking. Never assume the absence of a reported adverse effect proves the absence of cost.

For a relevant cap, add matching minutes from existing open reservations and the candidate to observed x. Exclude if the projected x exceeds Q. If compliance cannot be established because of missing coverage, ask or offer a different safe option. A second open reservation cannot earn duplicate benefit for an already reserved occurrence.

### 2. Conditional comparison

Simulate the rest of today with open reservations completed as forecast, then add the candidate separately. Simulations write no signals. Starting from known observations, use the same calendar and windows as [balance](04-balance.md). Do not count two occurrences today for min_days. Do not reset a gap twice. Skip unknown rules for numerical gain on both sides and show them as unresolved. For each option explain which active rules are affected by qualifying forecasts. In the absence of a forecast, assumed benefit is zero. An external outcome cannot be predicted as achieved. If a forecast could resolve an unknown, explain this possibility without numerical credit.

For each vertical v with priority weight w and at least one known rule, let b and a be its maximum known pressure before and after. The net relief **G = Σ w × (b−a)**, including negative effects of modeled costs. Show per-rule changes even when a second need keeps a vertical maximum unchanged. G is an ordering quantity for this decision only. Do not divide by minutes or compare G across unrelated policy versions.

Define:

- **U** = highest balance priority among known due max_gap rules or warning-level min_days/min_minutes shortfalls strictly improved by the candidate, otherwise 0. Cost rules can constrain but cannot create urgency credit.
- **D** = highest priority of an active linked development target for which the option addresses a required capability with gap, review or unknown status, otherwise 0. Practice for a known shortfall and assessment of an unknown must be described differently. The option must name what it will help test. No increase in mastery is assumed.
- **P** = highest priority of any active linked target. P breaks ties only. A maintenance activity can be explicitly chosen even if its measured opportunity is zero.

### 3. Ranking and abstention

1. Keep feasible candidates with G ≥ 0 and at least one of U, G or D positive. A negative G requires presenting a trade-off on request rather than silently recommending it. An unaddressable due rule stays visible.
2. Sort by U descending, then G descending, D descending, P descending, estimated minutes ascending, then ASCII ID ascending. Compare exact rational values, rounding only for display. These are transparent policy defaults, not empirically calibrated utility. No linear equivalence is asserted between skill growth and wellbeing.
3. For each unresolved care rule with candidate forecasts, compare two ranking scenarios in isolation: no relief versus pressure 1 cleared by a qualifying forecast, leaving other unknowns out. This sensitivity check only selects a question. Never display its assumed values as observations. When those scenarios change the winner, ask at most one high-value question. Prioritize a binding safety or budget constraint, then the highest-priority unresolved rule that could reverse the choice, then ID. If the owner declines, proceed only with a feasible option independent of that constraint and label it tentative.
4. Output one suggestion, why now, time cost, what it displaces and any material uncertainty. Include at most one alternative by default. Return no_action when nothing qualifies. Protected rest is a legitimate outcome. Never fill a budget solely because it exists.

### 4. Agreement and feedback

Only an owner choice creates a reservation. Offer rescheduling when there is a conflict. Recheck the budget and revision immediately before committing. The owner can choose an eligible lower-ranked action, explicitly acknowledge trade-offs, cancel work or rest. Hard budget and guard constraints require a separate verified policy or availability change.

When a report arrives compare actual minutes, actual rule signals and the owner's assessment with the original proposal. A helpful review is not a capability rating. Repeated disagreement is a prompt to discuss the hypothesis or threshold, never permission to change it. An agent may suggest retiring a proposal if the expected effect fails to appear.

## Intentional limitations

This is a greedy next-block policy. It neither optimizes a whole week nor guarantees fairness between goals. Review recurring deferrals and unserved rules with the owner when relevant. The role of the first release is to support a decision people can inspect and change. It must not displace ongoing relationships, recovery or work through an opaque recommendation.
