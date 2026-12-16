# H1 — 2026-12-17 / 取消清理与释放完成分账

## CORTEX_RUN_HEADER
Task ID: H1
Cortex: horizon-cortex
Host Repository: welcome-to-github
Canonical Identity: welcome/horizon/H1
Cadence: Daily
Loop Stage: Observe
Logical Date: 2026-12-17
Logical Timezone: Asia/Shanghai
Execution Time UTC: 2026-12-16T17:05:42.085Z
Agent: Codex / GPT_NATIVE / HUMAN_REQUESTED
Record Provenance: HUMAN_AUTHORIZED_SUBSTITUTE
Knowledge Source: PINNED_PRIMARY_IMPLEMENTATION_PATCH
Network Status: AVAILABLE_FOR_SELECTED_SOURCE
Source Status: VERIFIED_SOURCE_SCOPE
Task Status: SUCCESS
Source Identity: openai/openai-agents-python@f7ac2cad8e334d781edc43ec7e1b7362093242f1
Source Authority For Claim: PRIMARY_IMPLEMENTATION_SOURCE
Independent Verification: SOURCE_REVIEW_ONLY / UPSTREAM_TESTS_NOT_EXECUTED
Host Applicability: NOT_ESTABLISHED / NO_HOST_ADOPTION
Local Incident Evidence: NOT_ESTABLISHED
Evidence Upgrade Basis: NEW_PINNED_SOURCE_RELATIVE_TO_DEC16_OBSERVATION
Original Execution Status: BOUNDED_SOURCE_REVIEW_EXECUTED
Current Path Status: LOCAL_CANDIDATE_AT_AUTHORING
Repository Inspection: RESEARCH_SURFACE_ONLY
GitHub Actions Inspection: NOT_PERFORMED_FOR_RESEARCH
Write Scope: horizon-cortex/2026-12-17-H1-signal-observe.md
Boundary Violation: NO
Host Repository Change: NO

## INPUT_RECORD
Prior observation: [2026-12-16-H1-signal-observe.md](2026-12-16-H1-signal-observe.md), blob 3c01cdbc0f74e3000da0fa812d91b85065db3527; frozen main 9588c72c32177078587b35a4955484e0c504b70b
Read current research README/evidence policy, latest W50 H4 and November H6 baseline. Their constraints retain named identity, effect receipts and uncertainty; no durable promotion follows
Prior Dec16 observation focused cancel reply loss / original task reconciliation. Today's teardown interruption is a different implementation predicate, not a repetition of those claims

## EXTERNAL_SOURCE_RECORDS
Source ID: H1-20261217-TEARDOWN
Publisher: OpenAI SDK maintainers
URL: https://github.com/openai/openai-agents-python/commit/f7ac2cad8e334d781edc43ec7e1b7362093242f1
Published or Updated Date: 2026-12-16T07:36:10Z (commit time, not release/deployment)
Date Checked: 2026-12-17
Source Type: fixed implementation and regression-test patch
Evidence Tier: PRIMARY_SOURCE_FOR_CODE_CLAIM
External Evidence: FIXED_IMPLEMENTATION_ONLY
Confidence: bounded source control-flow claim
Uncertainty: installed version, repeated cancellation and receiver effects not measured
Claim Not Supported: all resources always released; host adoption; production incident rate
Independent Source: NO / implementation and tests share one publisher lineage
Source blob: 1b47d3acb1d8d82dfc8b7efcd83bd7222f8f2aa9 (src/agents/run.py)

## RAW_SIGNAL_LOG
固定实现把模型清理放进外层 try/finally，并把 computer disposal 和 span 收尾嵌套在资源清理后的 finally 内. 这扩大了取消时尝试执行后续清理的路径覆盖，不保证异步清理永不再次被取消

## FAILURE_AND_COUNTEREVIDENCE
A try/finally establishes attempted control flow when unwinding reaches it; a second cancellation at a later await or process termination can still prevent completion. The upstream test source cancels once and checks named fake-resource counters; it is not a crash-durability or remote-effect test. No upstream suite or external service was executed here
The four named source test stages are model, memory, pre_stop and dispose; the implementation and its own test are not independent reproductions

## EVIDENCE_DELTA
NEW_EVIDENCE: exact changed finally nesting and named regression scenario
NEW_COUNTEREVIDENCE: cleanup invocation is not cleanup completion or effect reversal
UNCHANGED_BOUNDARY: no host adoption, operational defense claim, independent runtime replication or long-term promotion

## NEXT_HANDOFF
Orient must wait for this original Observe PR merge and fresh exact-body readback. Independently check language cancellation semantics, distinguish source execution intent from effect completion, and retain one-publisher lineage. W51 and December remain OPEN; W50 is retained, not rerun

## BOUNDARY_CHECK
Only one current dated research record; no host implementation, private prompt, archive, workflow, scheduler, dependency or permission modification
