---
name: dikey-eticaret
description: E-commerce vertical. Load when a customer's kapsam.md vertical is eticaret.
---

# Vertical: e-commerce

Use this list to pick the run's `--skills` (at most 5) and to shape section 5. Keep only the
items that match this customer's documents. Every item below comes from the named Strix skill
file in the Strix repository (`strix/skills/...`).

## Prefer these Strix skills
- `business_logic` - workflow bypass and state manipulation. Its E-commerce section lists:
  stacking incompatible discounts via parallel apply; removing the qualifying item after a
  discount is applied; keeping free shipping after cart changes; changing the shipping tier
  after the quote; abusing returns to keep the product and the refund.
- `race_conditions` - concurrent requests that apply the same benefit twice (double-spend,
  dedup bypass).
- `idor` - cross-account access to another customer's objects.
- `mass_assignment` - client-supplied fields bound without an allowlist: billing and
  entitlement changes, privilege escalation.

## Default `--skills` for this vertical
`business_logic,race_conditions,idor,mass_assignment`
