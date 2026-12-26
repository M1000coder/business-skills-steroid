---
name: cac-payback-modeler
description: "Compute fully-loaded CAC, LTV, and payback by channel. Use when ad spend is scaling and it is unclear which channel actually makes money."
---

# CAC Payback Modeler

Show which acquisition channels pay back fast enough to fund growth and which burn cash.

## Inputs to gather first
- Spend, leads, trials, and customers by channel for the last 90 days
- Sales and marketing salaries, tools, and agency fees to allocate fully-loaded
- ARPA, gross margin, churn, and expansion rate by cohort

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Allocate salaries and tools into fully-loaded CAC, not just ad spend per click
2. Compute CAC, LTV at gross margin, LTV:CAC, and payback months per channel
3. Split blended vs paid CAC and show how organic masks paid inefficiency
4. Model sensitivity: payback if churn rises 1 point or conversion falls 20%
5. Rank channels by payback speed and set a kill, fix, or scale verdict for each
6. Recommend a monthly budget split that keeps blended payback under the target

## Output format
Channel table with CAC, LTV:CAC, payback months, sensitivity, and budget recommendation.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Use gross-margin LTV, never revenue LTV, for payback claims
- Flag attribution limits; do not present last-click as causal truth
- State cohort windows so recent channels are not judged on immature data
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Input: search CAC 1,800, ARPA 120/mo, 80% margin. Output: 18.8 month payback, scale content at 7 months, pause paid social at 31 months.
