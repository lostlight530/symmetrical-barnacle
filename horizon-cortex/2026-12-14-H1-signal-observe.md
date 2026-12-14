# H1 — 2026-12-14 / 工具历史裁剪必须保留调用配对

## CORTEX_RUN_HEADER
Task ID: H1
Cortex: horizon-cortex
Host Repository: welcome-to-github
Canonical Identity: welcome/horizon/H1
Cadence: Daily
Logical Date: 2026-12-14
Logical Timezone: Asia/Shanghai
Execution Time UTC: 2026-12-14T02:48:33.565Z
Agent: Codex / GPT_NATIVE / HUMAN_REQUESTED
Record Provenance: HUMAN_AUTHORIZED_SUBSTITUTE
Source Identity: openai/openai-agents-python@bad1b666776cb63989639ea02151fdad612818fb
Source Authority For Claim: PRIMARY_DOCUMENTATION_PATCH
Evidence Class: EXTERNAL_SOFTWARE_SOURCE
Independent Verification: NOT_EXECUTED
Host Applicability: DESIGN_QUESTION_ONLY / NO_HOST_ADOPTION_ESTABLISHED
Local Incident Evidence: NOT_ESTABLISHED
Evidence Upgrade Basis: NEW_PINNED_DOCUMENTATION_DIFF_REVIEW
Original Execution Status: BOUNDED_SOURCE_REVIEW_EXECUTED
Current Path Status: LOCAL_VALIDATION_CANDIDATE
Task Status: SUCCESS
Boundary Violation: NO
Host Repository Change: NO

## INPUT_RECORD
- horizon-cortex/2026-12-13-H1-signal-observe.md | blob 1a934ec0e9ba5ca52d32be724070335e15d75587
- horizon-cortex/2026-12-13-H2-horizon-orient.md | blob b85efe6f2e724f0c307795311dfcf359d53abda1
- horizon-cortex/2026-W49-H4-narrative-act.md | blob 89b7ece4dac54ac6f2cc38e22acfb85ed8c5f71a
- horizon-cortex/2026-11-H6-horizon-memorize.md | blob 39a5a2a0d4793c11baab89e5c580c47e447700dc
Yesterday's source review separated canonical serialization from byte equality.
Today's object is a distinct SDK documentation patch, not a replay or correction of those observations.
W49/November retained restrictions are inherited, not new execution.
Read latest four upstream commits and selected full documentation patch, not all ecosystem changes.

## EXTERNAL_SOURCE_RECORDS
Source ID: SDK-bad1b666
URL: https://github.com/openai/openai-agents-python/commit/bad1b666776cb63989639ea02151fdad612818fb
Publisher: OpenAI repository maintainers
Published or Updated Date: 2026-12-14T01:25:19Z
Evidence Tier: PRIMARY_DOCUMENTATION_PATCH
External Evidence: The documentation filter example now trims only histories whose items have type None/message and role user/assistant. All other histories remain unchanged. A bounded last-five-item slice is not a general tool-history filter.
Confidence: HIGH_FOR_INSPECTED_TEXT / UNMEASURED_FOR_RUNTIME
Uncertainty: installed SDK, API effects, deployed behavior and comprehensive safety are not measured
Local Evidence Available: NO_HOST_INCIDENT_EVIDENCE
This commit is documentation, not a new runtime implementation or package release.
The documentation's runtime assertions remain source statements, not local observed outcomes.

## RAW_SIGNAL_LOG
The documentation filter example now trims only histories whose items have type None/message and role user/assistant. All other histories remain unchanged. A bounded last-five-item slice is not a general tool-history filter.
Counterexample boundary: an existing history of tool outputs is deliberately not trimmed, so the example is not a bounded-size guarantee for every input. Empty lists satisfy all but slicing remains empty. No malformed-input guarantee follows.
No installed SDK execution, network tool invocation, live API test or source-history mutation occurred.

## EVIDENCE_DELTA
NEW_EVIDENCE: selected current documentation patch with exact identity and timestamp
CORRECTED_INTERPRETATION: documentation example or warning is not a proved host defense
UNCHANGED_BOUNDARY: same publisher lineage; external SDK tests NOT_EXECUTED
UNKNOWN_RETAINED: account effects, full event traces and downstream validity
NEXT_RETEST_CONDITION: pinned SDK plus declared input lifecycle, call/output pairing and recipient evidence

## NEXT_HANDOFF
Wait for this original same-day record merge and exact fresh-main readback before orientation.
Review counterexamples separately; do not count shared documentation as independent replication.
Calendar W50 is closed but its weekly audit remains a separate task; December remains OPEN.

## BOUNDARY_CHECK
Only this dated record is changed. No old producer files, host code, workflow, dependency or archive changes.
