# Proposed roadmap · Cycle 1

[Home](../README.md) · [Objectives](project.md) · [Decisions](decisions.md)

**Proposed window** — 22 December 2026 to 18 January 2027. The dates are review targets. The owner still needs to select the experiment. The numbered items below describe proposed deliverables and do not open or assign GitHub issues.

## Candidate experiment · When is it worth delegating triage?

A reviewer has a queue of opportunity notices and limited time. Can an assistant shorten the review without hiding a notice that deserved attention?

The proposed pilot uses synthetic notices and a fictional eligibility profile. Compare manual review with a single assisted classification step. The choice of agent and runtime remains open. The assistant can recommend a disposition only. A person makes the final decision.

| Manual label | Rule | Synthetic example |
| --- | --- | --- |
| Advance | All mandatory criteria are explicitly met. | The role accepts the fictional region and requires the profile's technical specialty. |
| Review | A required fact is missing, ambiguous or contradictory. | A role says “remote” and gives no eligible regions. |
| Dismiss | The text explicitly contradicts a mandatory criterion. | The role requires on-site presence outside the permitted region. |

Before timing the work, write down the fictional profile and separate mandatory criteria from preferences. A missing fact alone cannot justify dismissal.

## Review plan

| Review target | Question | Evidence for the review |
| --- | --- | --- |
| 28 Dec 2026 | Is there a decision worth testing? | Scope brief, error rule and ten timed manual examples |
| 4 Jan 2027 | Can another engineer repeat the run? | Interface, versioned run and regression test |
| 11 Jan 2027 | Does assistance help after human review? | Frozen version, ten fresh cases and a comparison |
| 18 Jan 2027 | What should we keep, change or stop? | Demo, one-page case study and decision |

### 1 · Define the problem and the cost of error

- **1.1 — Practice a scope decision.** In half a page, use a synthetic DeFi example to explain a requested feature, what to omit and why. Define an adoption metric with a denominator and time window. Separate observed outcomes from hypotheses. Apply the same reasoning to triage by stating which action stays with the reviewer.
- **1.2 — Time five manual decisions.** Record an ID, label, reason and elapsed seconds for each. Include at least one ambiguous notice.
- **1.3 — Identify the most costly mistake.** Explain why an incorrect dismissal matters, define the threshold and state what would make automation unnecessary.
- **1.4 — Complete the development set.** Reach ten examples, include two boundary cases, resolve contradictory rules and version the data. Keep these examples out of the final comparison.

### 2 · Build a repeatable first version

- **2.1 — Specify two failure tests.** Include a missing eligibility fact and conflicting statements. Write the expected label and reason before running the assistant.
- **2.2 — Define the interface.** Take a notice and criteria. Return the label, a supporting excerpt, missing facts and a reason for human review. Route unsupported or invalid output to review. Include one valid and one invalid example.
- **2.3 — Run the ten development cases.** Save model identifier, settings, instructions, input version, outputs and differences from manual labels. Include a command or procedure another person can follow.
- **2.4 — Reproduce one failure.** Show a failing test, a correction and the rerun. Label a deliberately induced failure. Freeze the candidate version before evaluation.

### 3 · Compare on unseen cases

- **3.1 — Prepare ten fresh cases.** Label and time them manually before seeing model outputs. Keep labels and reasons out of the assistant's inputs. Include all three classes.
- **3.2 — Lock the evaluation.** Confirm the error definition below, the timing boundaries and the response to an empty denominator. Preserve the original criteria.
- **3.3 — Run the frozen version once.** Measure the end-to-end assisted workflow, including waiting, inspection and corrections. Keep raw recommendations separate from final human decisions. Record any retries.
- **3.4 — Compare.** Report counts, denominators and total times. Inspect a disagreement or a boundary case. Discuss whether seeing a notice twice could make the second pass faster.

### 4 · Demonstrate and decide

- **4.1 — Defend two design choices.** Explain what context the assistant receives, where validation runs and which component could be removed. State its maintenance cost.
- **4.2 — Demonstrate human review.** Show a clear case, an ambiguous case and a correction in a short recording or reproducible walkthrough.
- **4.3 — Write one page.** Cover the problem, alternatives, measured results, limitations and critical code path. Distinguish owner and agent contributions.
- **4.4 — Decide.** Continue testing, simplify or archive. Link the evidence, name the rejected alternative and identify the next capability to demonstrate.

## Proposed decision rule

| Measure | How to calculate it |
| --- | --- |
| Net time saved | Total manual seconds minus total assisted seconds for the same ten fresh cases, including human review |
| False dismissals | Count raw assistant dismissals where the reference was Advance or Review, even if a reviewer caught the error |
| False dismissal rate | False dismissals divided by all reference Advance and Review cases. Report the count and denominator. With no eligible cases the test is inconclusive. |

**Continue testing** only if time saved is positive and there are zero false dismissals with a nonzero denominator. If either condition fails, simplify or archive and explain why. If the comparison is invalid, repeat it with new reserved cases after fixing the protocol. Ten cases can guide the next experiment. They cannot establish production reliability or user adoption.

## Reading tied to decisions

Suggested companion reading from Chip Huyen's *AI Engineering* — use chapter 1 to frame the cost of error, chapters 2–3 to design failure cases, chapter 4 to review evaluation and chapters 6 and 10 to critique context and architecture. Each reading should change a criterion, a test or a design rationale.

## Later options · Unprioritized

- Interview a user about an adoption assumption and document which product decision changes.
- Independently test an AI-assisted implementation and defend a simpler alternative.
- Validate the need for a portfolio exit workflow before building one.
- Ask a delivery lead which decision would change if AI-related time savings could be measured reliably.

Select at most one direction after reviewing the evidence from the current cycle.
