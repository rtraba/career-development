# 03 · Capability development and profile comparison

[Specification index](README.md)

## Definitions

A capability is a developable ability to perform an action under specified conditions. Express it as a verb plus an object, context and success criterion. “SQL” is a knowledge area. “Restore a database from a backup and verify consistency in a test environment” is a capability. Related skills may overlap. There is no requirement to classify everything a person can do.

Distinguish the ability, its observed exercise, an estimate of mastery, and a desired minimum. Exposure, practice and elapsed years are evidence, not increments to a level. A person can decline to do something they know how to do. Preference, opportunity and equipment affect feasibility independently of competence.

## Provisional ordinal rubric

Use only the axes relevant to the task. Null means unassessed, never zero. Zero requires an observation under the stated conditions. A rating applies to a context and an assistance mode: unaided, ai, human, mixed or unspecified. For AI-assisted work record what the person decided and what the assistant supplied. Do not convert modes by multiplying a score.

| Axis | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| understanding | Cannot recognize yet | Recognizes terms | Explains a standard case | Explains mechanisms and limits | Critiques and explains competing models |
| execution | Cannot complete yet | Completes parts | Completes a standard case | Repeats reliably under realistic conditions | Resolves difficult exceptions reliably |
| judgment | Cannot select an action yet | Identifies a cue | Selects a standard response | Identifies exceptions and costs | Justifies a different approach in novel conditions |
| transfer | Cannot repeat in a variation yet | Repeats a familiar pattern | Adapts a small variation | Applies it in another context | Generalizes and explains boundaries across contexts |
| fluency | Cannot sequence the action yet | Reconstructs each step | Deliberate but continuous | Timely under normal pressure | Correct and automatic under relevant pressure |

Each rating needs a short rationale linked to an observed action, owner account or artifact. When confidence differs by axis, split the record across different observation dates where accurate, or use the lower confidence and explain the difference. Never invent dates. Automatic but incorrect performance does not satisfy reliable execution. Omit fluency when careful deliberation is the desired behavior.

**Confidence** describes support for the estimate. Low means inference or insufficient context. Medium means a specific first-person example or inspectable artifact linked to the action. High means repeated concordant observations in relevant conditions. An agent may suggest a rating. Owner confirmation is separate from confidence and mandatory for the current profile.

## Time and comparisons

For each requirement, consider only confirmed assessments at or before the evaluation date for the same capability, context key and mode. Use the latest asOf. Null in the latest record leaves that coordinate unknown. Prior estimates remain inspectable. No match, including a mismatch in assistance mode, means unknown. Unspecified matches only unspecified.

- For each required axis, record the observed level, required level and missing **ordinal steps** max(0, minimum − observed). Omit null requirements. Steps support discussion, not interval arithmetic across unrelated skills.
- If freshDays is set and the age of the assessment is strictly greater, classify it as **review**. Low confidence also results in review. A recent activity can motivate reassessment but cannot refresh the old score.
- Otherwise, any known shortfall gives **gap**. If there is no known shortfall and at least one missing required value, return **unknown**. All required levels at or above minimum gives **met**. Preserve missing axes alongside a known gap.
- Report the last known application separately: most recent dated experience linked to the capability with a result describing practice. Exclude exposure-only activity (kind = reading or exposure). Historical periods remain text with their resolution. Show the most recent available unambiguous date and any approximate period separately. Never infer skill decay or loss from absence.
- Reassessment can use a short retrieval task under explicitly selected conditions. A separate assisted attempt can reveal how tools affect performance. Do not replace independent proficiency with the assisted result.

## What “match” means

Let W be the sum of all requirement weights. M, G and U are the weight of met, gap, and unknown plus review respectively. W = M + G + U.

- Confirmed coverage = M/W. Possible coverage if all unresolved requirements pass = (M+U)/W. Assessed share = (M+G)/W. Report raw weights and the list of missing or stale evidence.
- If any essential requirement has a gap, mark **blocked**. Otherwise any unresolved essential requirement means **unverified**. Else mark **essential criteria met**. Do not rank profiles solely by aggregate coverage.
- These ratios describe requirements and evidence. They are neither hiring probabilities nor measures of personal worth. A target is optional even when all its requirements are met. An opportunity's desirability and feasibility need separate owner judgment.

Example: two met requirements of weight 2 each, an unknown essential criterion of weight 3 and a gap of weight 1 give coverage 4/8 to 7/8, assessed share 5/8 and unverified essentials. Changing the essential criterion to a gap blocks it even if every other criterion is met.

## Checks on generality

| Observable action | Useful distinction |
| --- | --- |
| Change chords at tempo while accompanying a singer | Knowledge of harmony, reliable movement and timing can differ. Teaching children requires additional capabilities. |
| Select and execute a technique in live practice | A rehearsed movement alone cannot establish timing under resistance. |
| Remove a component from a design while preserving its guarantees | Ask what cost disappears, what risk returns and who bears it. A kept component can show good judgment. |

A relationship between capabilities is a discovery aid. No inheritance of levels, proof, priority or match is allowed.
