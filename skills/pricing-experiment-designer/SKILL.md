---
name: pricing-experiment-designer
description: "Design a clean price test with tiers, guardrails, and success metrics. Use before raising prices, adding a tier, or moving from free to paid."
---

# Pricing Experiment Designer

Find the price point that lifts revenue without silently killing conversion or trust.

## Inputs to gather first
- Current plans, prices, conversion rate, ARPU, and churn by plan
- Competitor prices and the value metric customers actually grow with
- Traffic volume per week and the minimum effect worth detecting

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Choose one value metric, such as seats, usage, or outcomes, and justify it from usage data
2. Draft 3 tiers with a clear good-better-best ladder and one deliberately anchored middle plan
3. Define test arms, randomization unit, duration, and sample size before launching anything
4. Set primary metric revenue per visitor and guardrails for conversion, refunds, and support tickets
5. Write grandfathering and price-increase email copy that explains value before price
6. Pre-commit the decision rule: ship, iterate, or revert based on stated thresholds

## Output format
Tier table, experiment plan with sample size, decision rule, and customer communication draft.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never use dark patterns, hidden fees, or fake strikethrough anchor prices
- Check consumer and B2B price-change notice rules for the target market
- Do not test prices on existing customers without a grandfathering policy
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Input: 29 euro plan, 4% conversion, 900 visitors/week. Output: test 29 vs 39 vs 49 for 4 weeks, ship if revenue per visitor rises 10% with churn flat.
