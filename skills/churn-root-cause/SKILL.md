---
name: churn-root-cause
description: "Cluster churn reasons into fixable causes with revenue at risk. Use when churn rises and exit surveys give vague answers like too expensive."
---

# Churn Root-Cause Analyzer

Turn churn noise into the top three causes worth fixing this quarter.

## Inputs to gather first
- Cancelled accounts with plan, tenure, usage in last 30 days, and stated reason
- Support tickets, failed payments, and feature adoption for churned vs retained users
- Exit survey verbatims and save-offer outcomes

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Separate voluntary, involuntary payment, and silent non-renewal churn before analyzing
2. Cluster verbatims into causes: missing feature, poor onboarding, price-value, champion loss, bug
3. Compare last-30-day usage of churned vs retained accounts to find leading indicators
4. Quantify revenue at risk per cause and estimate fix effort for each cluster
5. Design one save play per cause: dunning flow, re-onboarding, downgrade path, or feature fix
6. Set an early-warning threshold, such as no login in 14 days, and an owner for outreach

## Output format
Churn cause ranking with revenue at risk, leading indicators, and save plays.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Do not blame price when usage data shows the product was never adopted
- Never contact churned users with misleading win-back claims
- Anonymize account names in shared reports unless permission is given
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Input: 120 cancellations, 46% never invited a teammate. Output: activation failure is cause one, add invite step in onboarding, target churn minus 1.2 points.
