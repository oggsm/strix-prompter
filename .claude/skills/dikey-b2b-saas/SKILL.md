---
name: dikey-b2b-saas
description: Multi-tenant B2B SaaS vertical. Load when a customer's kapsam.md vertical is b2b-saas.
---

# Vertical: multi-tenant B2B SaaS

Use this list to pick the run's `--skills` (at most 5) and to shape section 5. Keep only the
items that match this customer's documents. Every item below comes from the named Strix skill
file in the Strix repository (`strix/skills/...`).

## Prefer these Strix skills
- `idor` - object-level authorization failures; the skill has a dedicated Multi-Tenant section.
- `broken_function_level_authorization` - action-level authorization failures; the skill has a
  dedicated Multi-Tenant section.
- `business_logic` - its SaaS/B2B section lists: racing seat assignment to exceed purchased
  seats; stale license checks in background tasks; reporting late or duplicate usage to avoid
  billing or to over-consume.
- `mass_assignment` - ownership takeover and privilege escalation through bound fields.
- `oauth` (category `protocols`) - only if SSO/OAuth is in scope: redirect URI manipulation,
  token leakage, PKCE bypass, client misconfiguration.

## Default `--skills` for this vertical
`idor,broken_function_level_authorization,business_logic,mass_assignment`
Add `oauth` when the documents show SSO/OAuth in scope.
