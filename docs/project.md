# Project charter and baseline

[Home](../README.md) · [Roadmap](roadmap.md) · [Decisions](decisions.md)

## Purpose

Develop the ability to own a technical product decision from the first ambiguous request through implementation, evaluation and a defensible recommendation. Each cycle should give a product reviewer a reason to believe the decision and an engineer enough detail to challenge it.

## Starting point · 22 December 2026

The starting experience spans software delivery, solution architecture and product decisions in decentralized finance. A useful skill to build on is deciding which parts of a financial workflow belong in the first release and which can wait.

The open question is how consistently that judgment carries over to AI-assisted work. At kickoff, this repository contains no measured manual baseline, independent evaluation set or accepted experiment result. Those are gaps in the available evidence. Prior experience has not been assigned a numerical score.

## Objectives in priority order

| Focus | Capability to demonstrate | Review question |
| --- | --- | --- |
| 1. Technical product judgment | Turn a user problem into a narrower release, a measurable hypothesis and a reason to change course. | Which feature did we omit, who benefits and what observation would reverse the choice? |
| 2. Solution architecture | Translate the choice into an interface, a failure policy and a small implementation another engineer can run. | Where can it fail, how does a person recover and which component could we remove? |
| 3. Applied AI across both | Compare an assisted workflow against the simplest credible alternative on cases kept out of development. | Does the benefit survive human review, corrections and the most costly error? |

**Portfolio outcome.** Produce a short case study, a reproducible demonstration and a decision record. The owner should be able to explain the critical code path and defend an alternative without agent assistance. State which work an agent proposed, implemented or checked.

## Assumptions to test

| Working assumption | Evidence that would change the plan |
| --- | --- |
| A smaller release can test the main value hypothesis. | The omitted feature prevents a representative user from completing the core task. Revisit the scope before building. |
| A manual reference can be defined consistently. | Similar cases get conflicting labels. Clarify the rule and re-label before evaluating an agent. |
| Delegating one step saves effort after oversight. | Waiting, verification or corrections consume the apparent saving. Compare a simpler rule or retain the manual workflow. |
| A short experiment can inform the next investment. | The sample misses the costly failure or a reviewer cannot reproduce the comparison. Record the result as inconclusive and specify what is missing. |

## How a cycle works

1. **Select one decision.** Name the user, the pain, the smallest alternative and what would make the work unnecessary.
2. **Define the comparison.** Write the error policy, measurement method and stopping rule before inspecting evaluation outputs.
3. **Build the smallest usable path.** Keep the interface explicit, record the versions used and turn a failure into a repeatable test.
4. **Review the result.** Explain the observed benefit, the cost, one limitation and the next decision. Keep measured outcomes separate from expected adoption.

A cycle can end early when evidence rules out the idea. Record the reason and the conditions for another attempt. Do not mark unperformed work complete.

## Scope and ownership

- Keep one practical experiment active. Readings support a decision or a test in that experiment.
- The owner chooses the question, approves changes to scope and accepts outcomes. The assisting agent summarizes evidence, challenges assumptions and proposes one next action. See the [working agreement](../AGENTS.md).
- Keep recruiting activity, personal notes, client information, credentials and private datasets outside this repository. A synthetic example must be labeled as such.
- Publish results with enough context to reproduce the comparison. Use a versioned implementation link, sample inputs, expected behavior, observed output and known limitations.
