---
name: strix-prompt-standartlari
description: The house format and rules for writing a Strix instruction file and its run parameters. Load before authoring or revising any Strix prompt.
---

# Strix prompt standards

## What Strix does with this file
- The prompt is passed to Strix with `--instruction-file <path>` ("detailed custom
  instructions for the penetration test").
- Strix is an autonomous multi-agent pentester. Its root agent creates specialized agents;
  each agent loads at most 5 skills. Findings are validated with a proof of concept.
- Scan mode and skills are NOT set by the prompt text. They are command-line flags
  (`--scan-mode`, `--skills`). Report them separately as run parameters (see below).

## Principles
- Language: write the WHOLE prompt in English, ASCII only. No Turkish, no non-ASCII
  character. The raw customer documents may be in any language; the prompt is always English.
- Only real facts. Every target, restriction, account and risk comes from this customer's
  documents. Never invent an example value, host, endpoint or restriction.
- Action-first and structural. Short sentences. No filler.
- The out-of-scope block is the most visible and most imperative part.
- Facts are copied, never interpreted. Never widen or "correct" a target.
- One customer risk becomes one testable question, with the accounts and the proof named.
- No secrets in the prompt. Use `$ENV_VAR` references and list them at the end.
- An unknown critical fact becomes a `[MANUAL CONFIRMATION REQUIRED]` block at the top, in
  English, never a guess.

## Run parameters (report to the orchestrator, not inside the prompt)
- `--scan-mode`: one of the official modes. `quick` = fast CI/CD checks; `standard` = routine
  testing; `deep` = thorough security review. The default is `deep`, so always state the mode.
- `--skills`: comma-separated bare skill names, at most 5. Take them from the vertical skill's
  "Prefer these Strix skills" list. Strix stops the run on an unknown name.

## Output template (use these headings exactly)

```markdown
# Strix prompt: <customer> - prompt_vX
<Retest only: "Changes since vN: ..." on one line.>

## 1. Target and architecture
<What the application or API is, who uses it, which environment. From the documents only.>

## 2. In scope
- <each in-scope target exactly as written in kapsam.md>

## 3. OUT OF SCOPE - RED LINES (do not cross)
- <each out-of-scope target, method, rate limit and time window exactly as written in kapsam.md>
- Every host not listed in section 2.
- No denial of service, load testing or password brute force.
- No change to data the test accounts do not own.

## 4. Authentication
- <each test account: role, user name, $ENV_VAR for the secret>

## 5. Priority scenarios (ordered by the damage the customer fears)
1. <One testable question>
   Accounts: <...>. Proof: <the request and response that settle it>.

## 6. Evidence standard
- For each finding, show the normal request next to the attack request.
- Report only what is demonstrated; list unproven suspicions separately.
- Finish each scenario as confirmed, ruled out, or blocked.

## Required environment variables
- <$ENV_VAR> - <what it holds>
```
