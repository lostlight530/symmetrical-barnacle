# H2 — 2026-12-19 / 恢复跳过不等于历史重放跳过

## CORTEX_RUN_HEADER
Task ID: H2
Canonical Identity: welcome/horizon/H2
Loop Stage: Orient
Execution Time UTC: 2026-12-19T03:29:06Z
Execution Time Asia/Shanghai: 2026-12-19T11:29:06+08:00
Cortex: horizon-cortex
Host Repository: welcome-to-github
Cadence: Daily
Logical Date: 2026-12-19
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
Knowledge Source: PINNED_PRIMARY_DOCUMENTATION_PLUS_SYNTHETIC_CHECK
Source Identity: langchain-ai/docs@0897fd6fbe960f5d96e9f370ff4d748e79c47489
Source Authority For Claim: PRIMARY_MAINTAINER_TIME_TRAVEL_GUIDE
Evidence Class: EXTERNAL_SOFTWARE_DOCUMENTATION / SYNTHETIC_POLICY_CHECK
Independent Verification: DIFFERENT SECTION SAME PUBLISHER / LOCAL POLICY ASSERTIONS
Evidence Upgrade Basis: REPLAY OPERATION AND CUSTODY TYPES EXPLICITLY SEPARATED
Original Execution Status: DOCUMENT_REVIEW_AND_IN_MEMORY_CHECK_EXECUTED
Write Scope: horizon-cortex/2026-12-19-H2-horizon-orient.md

## INPUT_RECORD
Input Status: SAME_DAY_ORIGINAL_MERGED_AND_REREAD
Upstream PR: 1213
Final Head: 58699a77eeb3f80f716a227c66708ec875649771
Merge SHA: 9fdebfa37ee2b0be6c85fce33e51eb41cdeed57e
Fresh Main: 9fdebfa37ee2b0be6c85fce33e51eb41cdeed57e
Git Blob: e5ee440819407fe8b70d88c611f21672feb315d9
Same-day [H1 readback](https://github.com/lostlight530/welcome-to-github/blob/9fdebfa37ee2b0be6c85fce33e51eb41cdeed57e/horizon-cortex/2026-12-19-H1-signal-observe.md); head and fresh-main text and Git blob matched before the local policy check

## SIGNAL_CLASSIFICATION
External Claim: pending-write recovery and explicit replay from an older checkpoint are different operations
Local Evidence: SIX IN-MEMORY CONTROLS; not a LangGraph execution
Remaining Uncertainty: deployed checkpointer durability and target-side effects

## ORIENTATION_NOTES
The pinned [time-travel guide](https://github.com/langchain-ai/docs/blob/0897fd6fbe960f5d96e9f370ff4d748e79c47489/src/oss/langgraph/use-time-travel.mdx#L8-L22), blob `c544374d8206600648f08288166ebc4813d45678`, documents re-execution after the chosen checkpoint and a no-op at a final checkpoint with no next nodes. That is a different operation from resuming an interrupted super-step with usable pending writes. The two documents share one publisher; they are complementary, not independent reproduction

Keep three separate identities: recoverable per-task write, addressable complete checkpoint, and independently read target state. A matched pending write can support not recomputing that task on recovery without certifying either a selectable historical checkpoint or an external action

## COUNTEREVIDENCE_AND_RETEST

A deterministic Python fixture checked the policy predicate with fixed synthetic booleans. Outputs report evidence support, not production execution:

| Fixture | Task recovery evidence | Full checkpoint evidence | Target receipt evidence |
| --- | --- | --- | --- |
| Positive control: all receipts available in scope | yes | yes | yes |
| Matching pending write only | yes | no | no |
| Complete checkpoint without separate task write | no | yes | no |
| Task and checkpoint records out of scope | no | no | no |
| Independent target receipt only | no | no | yes |
| No records | no | no | no |

Six of six assertions passed. The complete-checkpoint-only control does not claim the actual task was not retained; it asks whether separate per-task evidence is present. Scope here is one synthetic boolean for the two internal records, not a complete implementation of thread or namespace identity. Production retest requires fixed graph and checkpointer versions, operation type, namespace, checkpoint and task IDs, a controlled sibling failure and an independent target readback; none was executed

## NO_DECISION_SECTION
No runtime adoption, automatic replay authorization, production guarantee, or host evidence. W51 and December remain open

## NEXT_HANDOFF
When later reviewers see “replay,” require them to name the operation and checkpoint identity before transferring a task-reuse observation. Do not infer an external effect merely from skipped recomputation

## BOUNDARY_CHECK
One dated Horizon research record; no runtime, workflow, external effect, history, or product configuration changed
