# H1 — 2026-12-19 / 待写入任务回执与完整检查点分离

## CORTEX_RUN_HEADER
Task ID: H1
Canonical Identity: welcome/horizon/H1
Loop Stage: Observe
Execution Time UTC: 2026-12-19T03:28:23Z
Execution Time Asia/Shanghai: 2026-12-19T11:28:23+08:00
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
Knowledge Source: PINNED_PRIMARY_DOCUMENTATION
Source Identity: langchain-ai/docs@0897fd6fbe960f5d96e9f370ff4d748e79c47489
Source Authority For Claim: PRIMARY_MAINTAINER_PERSISTENCE_GUIDE
Evidence Class: EXTERNAL_SOFTWARE_DOCUMENTATION
Independent Verification: STATIC_SOURCE_REVIEW / INSTALLED_RUNTIME_NOT_EXECUTED
Evidence Upgrade Basis: SEPARATE PERSISTENCE AND REPLAY OBJECTS
Original Execution Status: BOUNDED_STATIC_REVIEW_EXECUTED
Write Scope: horizon-cortex/2026-12-19-H1-signal-observe.md

## INPUT_RECORD
- Observation main: `09ebb3384ede57516c1f0ee14219dbc2549617cb`
- [Dec18 H2](2026-12-18-H2-horizon-orient.md) distinguished a response event and separate accounting and effect receipts; the current question concerns checkpoint versus partial task-state custody
- W51 and December are open; this is not a weekly decision or a backfill

## EXTERNAL_SOURCE_RECORDS
Source ID: H1-20261219-LG-PERSIST
Publisher: LangChain documentation maintainers
Date Checked: 2026-12-19T03:28:23Z
Source Type: version-pinned first-party checkpointing guide
Evidence Tier: PRIMARY_SOURCE_FOR_DOCUMENTED_CONTRACT
URL: https://github.com/langchain-ai/docs/blob/0897fd6fbe960f5d96e9f370ff4d748e79c47489/src/oss/langgraph/checkpointers.mdx#L91-L99
Git blob: a38bdbea75b548bf877c3d70789ba19932b80c93
Confidence: documented behavior under a configured checkpointer
Limitations: documentation is not a checkpointer/backend trace, installed package result, or target-state receipt

## RAW_SIGNAL_LOG
A complete snapshot is associated with a super-step boundary. Completed nodes can also leave per-task writes linked to an in-progress checkpoint. In the documented failure case, a sibling node fails; pending writes for a successful node can avoid recomputing that node on recovery. The partial writes do not become a complete time-travel snapshot

## FAILURE_AND_COUNTEREVIDENCE
An optional or asynchronous persistence path cannot be treated as if every write had already been confirmed by the backend. The same pinned guide distinguishes Python and JavaScript in its description of the sync mode; this H1 makes no cross-language durability-equivalence claim. A completed node without matching stable custody is not the same evidence as a recoverable checkpoint

## NEXT_HANDOFF
After the original H1 merge and exact main readback, compare the maintainer's explicit replay section and test a bounded control for selecting a recoverable task without manufacturing a time-travel point or an external effect

## BOUNDARY_CHECK
One dated Horizon research record, with no runtime, workflow, checkpointer, public site, or historical change
