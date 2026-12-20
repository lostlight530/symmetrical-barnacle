# H1 — 2026-12-20 / 上下文副本与对象隔离分开验证

## CORTEX_RUN_HEADER
Task ID: H1
Canonical Identity: welcome/horizon/H1
Loop Stage: Observe
Execution Time UTC: 2026-12-20T01:31:40.011710+00:00
Execution Time Asia/Shanghai: 2026-12-20T09:31:40.011710+08:00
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
Knowledge Source: PRIMARY_DOCUMENTATION
Source Identity: Python 3.12 asyncio and contextvars official documentation
Source Authority For Claim: PRIMARY_LANGUAGE_REFERENCE
Evidence Class: EXTERNAL_SOFTWARE_DOCUMENTATION
Independent Verification: SAME_AUTHOR_CONTROL / INDEPENDENT_REPLICATION_NOT_EXECUTED
Evidence Upgrade Basis: CONTEXT BINDING AND REFERENCED MUTABLE STATE
Original Execution Status: BOUNDED_LOCAL_CONTROL_EXECUTED
Write Scope: horizon-cortex/2026-12-20-H1-signal-observe.md

## INPUT_RECORD
- Observation main: `2fbebf788a99258680ad632739b58932b51d6ca2`
- [Dec19 H1](2026-12-19-H1-signal-observe.md) 区分 pending write 与完整检查点；本轮区分捕获绑定与被引用对象，不把内存复制当作持久化
- W51 和 12 月为 OPEN

## EXTERNAL_SOURCE_RECORDS
Source ID: H1-20261220-PY-CONTEXT
Publisher: Python documentation
Date Checked: 2026-12-20T01:31:40.011710+00:00
Source Type: official public reference
Evidence Tier: PRIMARY_SOURCE_FOR_DOCUMENTED_CONTRACT
URL: https://docs.python.org/3.12/library/asyncio-task.html#creating-tasks
Companion: https://docs.python.org/3.12/library/contextvars.html#contextvars.Context.copy
Confidence: 只覆盖默认任务创建与浅复制语义
Limitations: 未运行第三方 Agent、进程隔离或外部持久化

## RAW_SIGNAL_LOG
CPython 3.12.16 单循环，子任务在 Event 后读取 ContextVar. 创建任务后，父任务改绑标量，并在旧列表追加元素再将父绑定改为新列表. 子任务读到旧标量 parent-0、旧列表的新增元素 shared-mutation；子任务重绑标量后，父任务仍是 parent-1，仍指向新列表. 三条断言通过

## FAILURE_AND_COUNTEREVIDENCE
隔离 ContextVar 绑定不等于冻结可变引用；这个反例只覆盖浅复制与明确定序，不是安全沙箱或持久检查点证据

## NEXT_HANDOFF
等 H1 实际进入 main 并精确回读后，H2 再比较不可变载荷和显式对象复制，分别核验引用隔离与持久化

## BOUNDARY_CHECK
只增一个 Horizon 研究记录，无工作流、运行时、部署、历史或调度变更
