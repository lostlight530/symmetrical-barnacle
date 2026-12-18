# H1 — 2026-12-18 / 完成事件与运行用量分账

## CORTEX_RUN_HEADER
Task ID: H1
Cortex: horizon-cortex
Host Repository: welcome-to-github
Canonical Identity: welcome/horizon/H1
Cadence: Daily
Loop Stage: Observe
Logical Date: 2026-12-18
Logical Timezone: Asia/Shanghai
Execution Time UTC: 2026-12-18T02:40:49.625Z
Execution Time Asia/Shanghai: 2026-12-18T10:40:49.625+08:00
Agent: Relay / GPT_NATIVE / HUMAN_REQUESTED
Record Provenance: HUMAN_AUTHORIZED_SUBSTITUTE
Knowledge Source: PINNED_PRIMARY_DOCUMENTATION_AND_IMPLEMENTATION
Network Status: AVAILABLE_FOR_SELECTED_SOURCES
Source Status: VERIFIED_SOURCE_SCOPE
Task Status: SUCCESS
Source Identity: openai/openai-agents-python@bbf4012e409c813a27366911991d5362cdee1c62
Source Authority For Claim: PRIMARY_DOCUMENTATION_AND_IMPLEMENTATION_FOR_SDK_ACCOUNTING
Evidence Class: EXTERNAL_SOFTWARE_SOURCE
Independent Verification: STATIC_SOURCE_REVIEW / UPSTREAM_REPRODUCER_NOT_RERUN
Host Applicability: NOT_ESTABLISHED / NO_HOST_ADOPTION
Local Incident Evidence: NOT_ESTABLISHED
Evidence Upgrade Basis: NEW_PINNED_SOURCE_AND_FAILURE_PREDICATE
Original Execution Status: BOUNDED_STATIC_REVIEW_EXECUTED
Current Path Status: LOCAL_CANDIDATE_AT_AUTHORING
Repository Inspection: RESEARCH_SURFACE_ONLY
GitHub Actions Inspection: NOT_PERFORMED_FOR_RESEARCH
Write Scope: horizon-cortex/2026-12-18-H1-signal-observe.md
Boundary Violation: NO
Host Repository Change: NO

## INPUT_RECORD
- Observation baseline: `d9808c0a71b9b49708bf43ad1feeadd054910310`
- Prior [Dec17 H1](2026-12-17-H1-signal-observe.md), blob `ac30ee9e52ec00118856bab0dd046d8f1aafd947`: cleanup attempted versus cleanup completed
- Read the Horizon README and Evidence Policy at the observation baseline; this review asks about streamed events versus SDK aggregation, not teardown execution
- W51 and December remain open; no retrospective changes or evidence promotion

## EXTERNAL_SOURCE_RECORDS
Source ID: H1-20261218-STREAM-USAGE
Publisher: OpenAI Agents SDK maintainers
Published or Updated Date: 2026-12-16T21:48:49Z commit timestamp; PR merged 2026-12-16T21:56:36Z; neither is an installed version receipt
Date Checked: 2026-12-18T02:40:49.625Z
Source Type: documentation patch and same-revision implementation
Evidence Tier: PRIMARY_SOURCE_FOR_SDK_CLAIM
URL: https://github.com/openai/openai-agents-python/blob/bbf4012e409c813a27366911991d5362cdee1c62/docs/usage.md#L17-L21
Confidence: source-supported conditional incompleteness, not deployment frequency or billing truth
Limitations: one publisher lineage; no live API, installed SDK test, billing reconciliation, or independent rerun

Pinned [implementation queue and terminal event handling](https://github.com/openai/openai-agents-python/blob/bbf4012e409c813a27366911991d5362cdee1c62/src/agents/run_internal/run_loop.py#L2845-L2855) and [usage fold](https://github.com/openai/openai-agents-python/blob/bbf4012e409c813a27366911991d5362cdee1c62/src/agents/run_internal/run_loop.py#L2926-L2929) are separate checkpoints in the same execution path. [PR #6791](https://github.com/openai/openai-agents-python/pull/6791) modifies only `docs/usage.md`, not accounting logic

## RAW_SIGNAL_LOG
The consumer can receive `response.completed` with usage, then encounter a connection error while iterating `stream_events()`. The SDK guide warns that the last request and tokens may be missing from both the run totals and `request_usage_entries`. The pinned code queues the raw response event before the later final usage fold, so event observation is not proof that the fold ran

## FAILURE_AND_COUNTEREVIDENCE
The upstream PR reports a synthetic local-server comparison: intact stream retained two reported requests and 14 tokens, whereas a drop after the second completion retained one request and 7 tokens in the SDK aggregate. This is the maintainer's report, not our rerun or a billing result. Other failure stages and providers are not characterized here; one failure case does not make all SDK totals incomplete. The source also has separate terminal-usage handling for typed terminal failures, so connection errors must not be generalized to all failures

## EVIDENCE_DELTA
- New: source-backed distinction between a model-level completion event and local run-level usage accounting
- Counterexample: a consumer-visible event can survive while the aggregate omits the final request
- No promotion: missing from an aggregate does not prove zero usage, duplicate billing, or provider charge; no host impact or policy adoption measured

## NEXT_HANDOFF
H2 must wait for this original H1 PR to merge and read back the exact blob. Compare the official Responses event contract separately from the SDK aggregate, preserve identity when comparing snapshots, and retain unknown when provider or exact final accounting evidence is unavailable

## BOUNDARY_CHECK
One dated research record. No change to host implementation, retry or authorization, workflow configuration, historical files, dependencies or publication metadata
