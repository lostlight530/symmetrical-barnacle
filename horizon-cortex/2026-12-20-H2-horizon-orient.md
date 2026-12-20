# H2 — 2026-12-20 / 隔离载荷并不等于持久保存

## CORTEX_RUN_HEADER
Task ID: H2
Canonical Identity: welcome/horizon/H2
Loop Stage: Orient
Execution Time UTC: 2026-12-20T02:04:23.013431+00:00
Execution Time Asia/Shanghai: 2026-12-20T10:04:23.013431+08:00
Cortex: horizon-cortex
Host Repository: welcome-to-github
Cadence: Daily
Logical Date: 2026-12-20
Logical Timezone: Asia/Shanghai
Agent: Relay / GPT_NATIVE / HUMAN_REQUESTED
Record Provenance: HUMAN_AUTHORIZED_SUBSTITUTE
Network Status: AVAILABLE_FOR_SELECTED_SOURCES
Source Status: VERIFIED_SOURCE_SCOPE
Task Status: SUCCESS
Host Applicability: NOT_ESTABLISHED / NO_HOST_ADOPTION
Local Incident Evidence: NOT_ESTABLISHED
Current Path Status: LOCAL_CANDIDATE_AT_AUTHORING
Repository Inspection: RESEARCH_SURFACE_ONLY
GitHub Actions Inspection: NOT_PERFORMED_FOR_RESEARCH
Boundary Violation: NO
Host Repository Change: NO
Knowledge Source: PRIMARY_DOCUMENTATION_PLUS_DIRECT_LOCAL_CONTROL
Source Identity: Python 3.12 copy and asyncio documentation
Source Authority For Claim: PRIMARY_LANGUAGE_REFERENCE
Evidence Class: EXTERNAL_SOFTWARE_DOCUMENTATION / BOUNDED_LOCAL_CONTROL
Independent Verification: DISTINCT_CONTROL / NO_INDEPENDENT_RUNTIME_REPLICATION
Evidence Upgrade Basis: NESTED MUTATION AND EXPLICIT REPRESENTATION CONTROLS
Original Execution Status: DOCUMENT_REVIEW_AND_LOCAL_COUNTERCONTROL_EXECUTED
Write Scope: horizon-cortex/2026-12-20-H2-horizon-orient.md

## INPUT_RECORD
Input Status: SAME_DAY_ORIGINAL_MERGED_AND_REREAD
Upstream PR: 1219
Final Head: 8059432537465ee0beb31645518557fee08811d6
Merge SHA: 73f61a361b086d5022860b02c339f43244b85d3f
Fresh Main: 73f61a361b086d5022860b02c339f43244b85d3f
Git Blob: 7573d8833664812ae13b0269292e596964cce3a7
Same-day [H1 readback](https://github.com/lostlight530/welcome-to-github/blob/73f61a361b086d5022860b02c339f43244b85d3f/horizon-cortex/2026-12-20-H1-signal-observe.md); original PR head and fresh-main body and Git blob matched before experiment

## SIGNAL_CLASSIFICATION
External Claim: a copied task context can still refer to a mutable nested object, and explicit representation can alter that behavior
Local Evidence: CPython 3.12.16; three post-merge controls in one process
Remaining Uncertainty: custom copy semantics, non-primitive values, process isolation, crash recovery and persistent sinks

## ORIENTATION_NOTES
The official [copy module contract](https://docs.python.org/3.12/library/copy.html) distinguishes nested references in a shallow copy from recursive copies under deepcopy. The [task creation documentation](https://docs.python.org/3.12/library/asyncio-task.html#creating-tasks) addresses the default task context but is not a durable storage contract. Both documents come from the same publisher
A context-binding cut and a payload-representation cut are separate. Neither is a storage acceptance receipt. The isolated payload checks below use only one dict and one list of scalar strings, not a framework serialization boundary

## COUNTEREVIDENCE_AND_RETEST
For each control start fresh with a source dict containing items=[old]. Bind a payload to ContextVar using one of three fixed constructors and start a child gated on an Event. Append late to the original list before releasing the child

| Bound representation | Observed by child |
| --- | --- |
| Shallow copy of outer dict | old, late |
| Deep copy of dict and inner list | old |
| Explicit tuple of scalar strings | old |

Three of three assertions passed. The contrast exercises a nested alias and two alternate representations; it does not say that a tuple with mutable elements freezes them or that user-defined deepcopy enforces a general authority boundary. No serializer, database, process recovery or external readback was used

## NO_DECISION_SECTION
No runtime adoption, checkpoint guarantee, or change to host behavior. W51 and December remain open

## NEXT_HANDOFF
Validate representation against the actual payload type. Claim persistence only after a storage acceptance receipt and an original-object readback in a fresh process

## BOUNDARY_CHECK
One new recurring orientation record; no runtime, workflow, configuration, prior record or external effect changed
