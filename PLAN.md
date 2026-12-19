# Prototype plan

## 1. Replay operation logs

Use Python and pandas to load timestamped events and replay one recorded shift. Group repeat messages by robot and fault with a configurable time window. Keep the first and most recent timestamps, the count, and the original events for inspection.

## 2. Compare two approaches

- **Baseline.** Group repeats and rank incidents by fault severity and time since first occurrence.
- **Candidate.** Rank by estimated need for intervention using only information available when the decision is made, such as severity, recurrence and recent retries. Start with rules. Try logistic regression in scikit-learn once enough intervention labels are available.

Apply the same routine call budget to both approaches. Send safety alerts immediately, even after the budget runs out. Record each decision and its reason.

## 3. Show the operator workflow

Build one local view for shift replay, calls and the morning report. Demonstrate a recurring drain fault, what prompts a call, and how the event reaches the maintenance list. Use read-only logs during the prototype.

## 4. Measure pilot performance

Ask operators to label which incidents needed help and when. Tune rules and thresholds on earlier shifts, then freeze them before testing on later shifts. Compare unnecessary calls, missed interventions, time to notify, and operator minutes per shift under the same budget. Report incident counts alongside rates.

Until intervention labels are available, report only what is observed in the logs, such as repeated message counts and incident groups. The pilot succeeds if operator time falls while missed interventions stay at or below the baseline.
