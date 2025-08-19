# TODO — POST Transaction PAYOUT Aux Fields

Owners
- Product/API: PM-Owner (assign)
- Backend/API dev: BE-Owner (assign)
- Compliance/KYC: Compliance-Owner (assign)
- QA: QA-Owner (assign)
- DevOps/SRE: SRE-Owner (assign)
- Workflow (n8n): WF-Owner (assign)

Open Questions / Clarifications
- [ ] Confirm canonical key names and exact casing; clarify mapping of "participant" vs "personal" (both seen in examples). Which aliases are accepted? What is the deprecation plan?
- [ ] Confirm required vs optional per corridor (IFSC/ABA/BSB/CLABE) and per processor (Revolut, Freemarket, ClearJunction).
- [ ] Enumerate valid enums and catalogs: id_type, source_of_funds, industry_id, relationship, reason_code. Provide authoritative lists and update tests.
- [ ] UAE rule: define when payment_purpose is required (all AED credits? based on destination country?); provide examples.
- [ ] Define unknown keys behavior: strict mode (422) vs lenient (ignore). How is mode selected (feature flag, version header)?
- [ ] Persistence mapping: final table.column for each aux field. Are we storing as columns or JSONB? Provide ERD and migration scripts.
- [ ] Pruning policy: Are blank/whitespace values pruned silently or rejected? Consistency between persistence and forwarding.
- [ ] Email/phone validators: exact patterns, normalization (lowercasing, E.164), and allowed IDNs.
- [ ] Date formats accepted (YYYY-MM-DD, DD.MM.YYYY); timezone assumptions; age threshold.
- [ ] Amount rules: min/max; precision and rounding policy; zero-amount allowed?
- [ ] Corridor detection source: currency vs beneficiary country vs account country? Define authoritative derivation.
- [ ] ABA/CLABE checksum validation availability and expected behavior on failure.
- [ ] Logging redaction map: which fields are masked in logs/errors; sampling policy; retention and access controls.
- [ ] Idempotency semantics: header name(s), TTL, behavior on key reuse with different body (409/422?), body hash algorithm.
- [ ] Rate limits per tenant and IP; burst limits; Retry-After format.
- [ ] CORS policy and preflight matrix: allowed origins, headers, credentials.
- [ ] Versioning: header or URL; deprecation headers (Sunset); behavior for legacy clients without aux.
- [ ] Error taxonomy: 400 vs 422 vs 409; JSON pointer paths in errors; multilingual messages?
- [ ] Observability: required metrics, log fields, trace propagation to MNI, correlation ID name.
- [ ] n8n: list route variants used (e.g., MNI - PAYOUT - SEPA, LOCAL) and ensure corridor switch maps to aux codes correctly.

Environment Toggles / Feature Flags
- [ ] StrictMode (unknown key handling)
- [ ] AcceptPersonalAlias (map personal→participant)
- [ ] UAERequirePaymentPurpose
- [ ] EnableGzipRequests
- [ ] IdempotencyEnforceBodyHash
- [ ] VersionHeaderV1Default
- [ ] N8nRetryBackoff (exponential)
- [ ] N8nPacingEnabled (burst control)

Test Data To Procure
- [ ] Valid enum values (id_type, source_of_funds, industry_id, relationship, reason_code) with descriptions.
- [ ] Valid bank codes: sample IFSC, ABA, BSB, CLABE with known-good checksums.
- [ ] Tokens: valid, expired, insufficient scopes.
- [ ] Load profiles and SLO targets.
- [ ] Sample corridor payloads for MNI downstream per processor.
- [ ] n8n export of current "LOGIC - Astra Processor" workflow for review.

Next Steps
- [ ] Review and sign off on Master Coverage Map.
- [ ] Hook these test suites into test management tool; assign owners per file.
- [ ] Prepare sandbox fixtures for DB verification (transactions, tx_participants).
- [ ] Schedule load and chaos tests in perf env.
- [ ] Update n8n workflow with pruning, headers, idempotency, corridor switch; run N8N-001..012.
