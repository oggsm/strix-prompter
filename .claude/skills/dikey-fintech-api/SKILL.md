---
name: dikey-fintech-api
description: Fintech / payment / API vertical. Load when a customer's kapsam.md vertical is fintech-api.
---

# Vertical: fintech / payment / API

Use this list to pick the run's `--skills` (at most 5) and to shape section 5. Keep only the
items that match this customer's documents. Every item below comes from the named Strix skill
file in the Strix repository (`strix/skills/...`).

## Prefer these Strix skills
- `business_logic` - domain invariant violations such as moving money without paying or
  exceeding limits. Its Banking/Fintech section lists: split transfers to bypass a
  per-transaction threshold; scheduled vs instant path inconsistencies; using a grace period on
  holds or authorizations to withdraw again before settlement.
- `race_conditions` - double-spend, idempotency and dedup bypass, concurrent state changes.
- `idor` - cross-account data access and unauthorized state changes on another user's objects.
- `broken_function_level_authorization` - calling admin functions or API operations the caller
  is not entitled to.
- `mass_assignment` - client-supplied fields bound without an allowlist: privilege escalation,
  ownership change, billing and entitlement changes.
- `authentication_jwt` - only if the customer uses JWT/OIDC: token forgery, algorithm
  confusion, claim manipulation.

## Default `--skills` for this vertical
`business_logic,race_conditions,idor,broken_function_level_authorization,mass_assignment`
Swap one for `authentication_jwt` when the documents show JWT/OIDC.
