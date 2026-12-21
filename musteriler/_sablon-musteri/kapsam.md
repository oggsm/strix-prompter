# Scope - <customer name>

Vertical: <fintech-api | eticaret | b2b-saas>

## Target (in scope)
- <target>

## Out of scope / red lines
- <out-of-scope host, endpoint or method>
- <rate limit, if the customer set one>
- <time window, if the customer set one>
- Every host not listed under "Target".

## Accounts (test only)
- <role>: <user name> / $STRIX_<ROLE>_PASS

## What the customer fears most
- <risk, in the customer's own terms>

## Scan mode
<quick | standard | deep>

## Required environment variables
- $STRIX_<ROLE>_PASS - <what it holds>

<!--
- Put the customer's raw material (RoE, chat exports, API docs) in ham-dokumanlar/. Any language.
- The generated prompt goes to promptlar/, the reviewer verdict to denetim-raporlari/.
- Fill every field from the customer's documents only. Never write a plaintext secret here.
-->
