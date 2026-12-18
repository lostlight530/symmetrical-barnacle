# H2 — 2026-12-18 / 事件、运行账本与外部收据分离

## CORTEX_RUN_HEADER
Task ID: H2
Cortex: horizon-cortex
Host Repository: welcome-to-github
Canonical Identity: welcome/horizon/H2
Cadence: Daily
Loop Stage: Orient
Logical Date: 2026-12-18
Logical Timezone: Asia/Shanghai
Execution Time UTC: 2026-12-18T02:43:26.876Z
Execution Time Asia/Shanghai: 2026-12-18T10:43:26.876+08:00
Agent: Relay / GPT_NATIVE / HUMAN_REQUESTED
Record Provenance: HUMAN_AUTHORIZED_SUBSTITUTE
Knowledge Source: PRIMARY_PROTOCOL_AND_ACCOUNTING_DOCUMENTATION
Network Status: AVAILABLE_FOR_SELECTED_SOURCES
Source Status: VERIFIED_SOURCE_SCOPE
Task Status: SUCCESS
Source Identity: OpenAI Responses streaming events and OpenAI Usage and Costs API cookbook
Source Authority For Claim: PRIMARY_EVENT_SCHEMA / PROVIDER_ACCOUNTING_GUIDANCE
Evidence Class: EXTERNAL_API_DOCUMENTATION / SYNTHETIC_POLICY_CHECK
Independent Verification: DISTINCT_SOURCE_ROLES_AND_LOCAL_POLICY_CHECK / UPSTREAM_TESTS_NOT_EXECUTED
Host Applicability: NOT_ESTABLISHED / NO_HOST_ADOPTION
Local Incident Evidence: NOT_ESTABLISHED
Evidence Upgrade Basis: PRIMARY_EVENT_SCHEMA_AND_ACCOUNTING_SCOPE_PLUS_SYNTHETIC_COUNTEREXAMPLES
Original Execution Status: DOCUMENT_REVIEW_AND_IN_MEMORY_CHECK_EXECUTED
Current Path Status: LOCAL_CANDIDATE_AT_AUTHORING
Repository Inspection: RESEARCH_SURFACE_ONLY
GitHub Actions Inspection: NOT_PERFORMED_FOR_RESEARCH
Write Scope: horizon-cortex/2026-12-18-H2-horizon-orient.md
Boundary Violation: NO
Host Repository Change: NO

Input Status: SAME_DAY_ORIGINAL_MERGED_AND_REREAD
Upstream PR: 1207
Fresh Main: f74c88de1d295ec6faa2e05020e564a90cd518ed

## INPUT_RECORD

Same-day input: [H1 snapshot](https://github.com/lostlight530/welcome-to-github/blob/f74c88de1d295ec6faa2e05020e564a90cd518ed/horizon-cortex/2026-12-18-H1-signal-observe.md)
Final head: fe9000d579bd321b9f247f2468c5ce53ecccd52a
Merge: f74c88de1d295ec6faa2e05020e564a90cd518ed
Git blob: 60ff9f8afc621cee80237798186dc1bdc5542e1f

The final PR head and the merged main returned the same blob and content. Source comparisons and the fixture ran after the original 02:43:06Z merge and independent readback

## SIGNAL_CLASSIFICATION
External Claim: a completed Responses event has response scope; an SDK run total and organizational costs have different sources and scopes
Local Evidence: SIX_SYNTHETIC_POLICY_CASES / NO_LOCAL_INCIDENT_EVIDENCE
Remaining Uncertainty: host adoption, real SDK disconnect path, provider usage or charges, and durable external effects are unverified

## ORIENTATION_NOTES

[Responses event reference](https://developers.openai.com/api/reference/resources/responses/streaming-events#response-completed) establishes that response.completed represents a model response, with a response object and event sequence number. It does not establish whole-run completion or successful external effects. [Usage and Costs](https://developers.openai.com/cookbook/examples/completions_usage_api) instead uses organizational buckets and selected query dimensions. The two sources are different contracts but from one publisher. No account data was read

Keep four fields, each requiring its own evidence: event_observed, run_accounted, provider_cost_observed, effect_read_back. If a response event is present but the final SDK aggregate is absent, keep RUN_TOTAL_UNKNOWN, not zero. This finding does not create authority to retry

## Local Applicability

Source comparison and an offline rule of interpretation; no evidence of host adoption or host incident

## COUNTEREVIDENCE_AND_RETEST

In a pure JavaScript in-memory reducer, deduplication used a fixture-local (response ID, sequence number) key. Missing identity stayed unassigned; conflicting values at one key were excluded and retained as a conflict. Neither the key nor the model represents service-wide uniqueness

| Fixture | Recognized event subtotal | Run total | Unassigned | Conflicts |
| --- | ---: | ---: | ---: | ---: |
| Two responses, explicit aggregate | 13 | 13 | 0 | 0 |
| Two responses, disconnected without aggregate | 13 | UNKNOWN | 0 | 0 |
| Duplicate key and value | 4 | UNKNOWN | 0 | 0 |
| Same sequence, different responses | 13 | UNKNOWN | 0 | 0 |
| Missing response ID | 0 | UNKNOWN | 1 | 0 |
| Same key, conflicting values | 0 | UNKNOWN | 0 | 1 |

Six assertions passed. The synthetic inputs are not the upstream maintainer's measurements, actual SSE execution or provider billing. Retest requires pinning SDK and response identities, controlling the disconnect point, and collecting separate event and run receipts; an effect assertion additionally needs independent target-state readback

## NO_DECISION_SECTION

No host, protocol or retry-policy adoption and no billing conclusion. W50 stays closed; W51 and December stay open

## NEXT_HANDOFF

Keep event, run accounting and target effects in separate columns. With no common run and response identities, retain separate observations rather than attributing a difference

## BOUNDARY_CHECK

One dated research record. No live model, billing call, Actions configuration, runtime or historical change
