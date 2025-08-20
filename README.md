README — Astra PAYOUT Manual Test Cases

## Purpose
This folder contains plain-English manual test cases and supporting notes for the POST /transactions (PAYOUT) API (Astra). The files are ready for manual testers to read, run, and paste into a test-management tool.

## How this repo is organized
Open the `QA-Testing` folder and read the numbered files. Each file is a single test-suite in plain text.

Main files (quick guide):
- `01_Master_Coverage_Map.txt` — What fields are covered, validation rules, persistence mapping, and open questions.
- `02_Functional_Test_Cases_POST_Transaction_PAYOUT.txt` — Happy paths and core functional flows.
- `03_Negative_Test_Cases_POST_Transaction_PAYOUT.txt` — Missing/invalid inputs and validation failures.
- `04_Security_Test_Cases_POST_Transaction_PAYOUT.txt` — Auth, PII masking, replay, and rate-limit checks.
- `05_Performance_Test_Cases_POST_Transaction_PAYOUT.txt` — Simple performance and load checks.
- `06_Usability_and_Documentation_Test_Cases_POST_Transaction_PAYOUT.txt` — Docs and DX checks.
- `07_Boundary_and_Edge_Case_Test_Cases_POST_Transaction_PAYOUT.txt` — Limits, encoding, date edges.
- `08_Cross_Verification_Test_Cases_POST_Transaction_PAYOUT.txt` — DB vs outbound parity and field cross-checks.
- `09_CORS_and_Preflight_Test_Cases_POST_Transaction_PAYOUT.txt` — Browser/CORS checks.
- `10_Versioning_and_Backward_Compatibility_Test_Cases_POST_Transaction_PAYOUT.txt` — v1/v0 checks and deprecation behaviors.
- `11_Content_Type_and_Encoding_Test_Cases_POST_Transaction_PAYOUT.txt` — Media type, charset, gzip, and parser tests.
- `12_Reliability_and_Operations_Checks_POST_Transaction_PAYOUT.txt` — Idempotency, DLQ, circuit breaker, observability.
- `13_Data_Matrix_POST_Transaction_PAYOUT.txt` — Field-level valid/invalid examples.
- `14_Payload_Permutations_POST_Transaction_PAYOUT.txt` — Typical/minimal/maximal payload examples.
- `15_Headers_and_Meta_Test_Cases_POST_Transaction_PAYOUT.txt` — Required headers and meta behavior.
- `16_Non_Functional_Notes_POST_Transaction_PAYOUT.txt` — SLOs, security, and observability notes.
- `17_Backend_Verification_Test_Cases_POST_Transaction_PAYOUT.txt` — SQL checks and probes for backend verification.
- `18_N8N_Workflow_Astra_Processor_Impact_and_Test_Cases.txt` — n8n workflow impact and tests.
- `TODO.md` / `TODO.txt` — Follow-ups, owners, and open questions.

## Test case format (what to expect)
Each test case follows a simple block format so manual testers can act quickly:
- TC-ID — short id like `FUNC-001` or `NEG-004`
- Priority — High/Medium/Low
- Test Data — short note of data to use or where to find it
- Steps — numbered or short bullet steps to perform
- Expected Result — what to check to mark PASS/FAIL
- Affected Tables / Tags — optional quick references for backend checks

Example: run the happy path in `02_Functional...` and verify `transactions` has a row and response included `transaction_id`.

## How to use these files in manual testing
1. Open the relevant suite file (e.g., `02_Functional...`).
2. Pick a test case. Copy the Test Data and Steps into your test tool.
3. Execute the steps against your test environment.
4. Record Actual Result and mark PASS/FAIL. Save logs and correlation IDs for backend checks.
5. For backend checks, use the SQL queries in `17_Backend_Verification...` as probes (adjust table/column names to your schema).

## How to contribute / update tests
- Keep the same plain-English format and the `TC-ID` prefix.
- Add new cases at the end of the appropriate file and pick the next numeric ID.
- Update `01_Master_Coverage_Map.txt` when you add new fields or change mapping.
- If you change behavior (strict vs lenient policies), note it in `TODO.md` and `01_Master_Coverage_MAP.txt`.

## Pushing changes to GitHub (suggested commands)
If you want to push this folder into your GitHub repo `https://github.com/shriraj04/astra-4275-qa-tests.git`, here are the common commands:

```bash
# from inside /home/shriraj/QA-Testing (or repo root)
git add .
git commit -m "Add plain-English QA test suites for PAYOUT API"
git branch -M main
git remote add origin https://github.com/shriraj04/astra-4275-qa-tests.git
git push -u origin main
```

Note: only run the above if this local folder is already a git repo or after you run `git init`.

## Open questions & where to get help
- Strict vs lenient unknown-key policy — check product decision and update `01_Master_Coverage_Map.txt`.
- Enum lists for ID types, reason codes, and source_of_funds — get authoritative lists from product/contract teams.
- Corridor derivation rules and exact DB columns — ops/DB owner to confirm.

For questions, add items to `TODO.md` or contact the workflow owner listed in `TODO.md`.

---
This README is meant to be short. Tell me if you want a more detailed README with sample curl commands, example test-data files, or a one-page printable checklist for testers.
