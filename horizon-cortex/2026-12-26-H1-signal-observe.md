# H1 — 2026-12-26 / 显式共享 Context 与逐任务隔离

## CORTEX_RUN_HEADER
Task ID: H1
Canonical Identity: welcome/horizon/H1
Loop Stage: Observe
Host Repository: welcome-to-github
Logical Date: 2026-12-26
Logical Timezone: Asia/Shanghai
Record Provenance: HUMAN_AUTHORIZED_SUBSTITUTE
Task Status: BOUNDED_LOCAL_OBSERVATION_COMPLETE
Source Status: VERIFIED_SOURCE_SCOPE
Current Path Status: REVIEW_CANDIDATE
Source Identity: CPython 3.12 asyncio.create_task context
Source Authority For Claim: PRIMARY_LANGUAGE_LIBRARY_DOCUMENTATION_FOR_LIBRARY_SEMANTICS_ONLY
Independent Verification: NOT_EXECUTED_AS_INDEPENDENT_THIRD_PARTY
Host Applicability: RESEARCH_ONLY_NOT_TESTED_ON_HOST
Original Execution Status: BOUNDED_LOCAL_CPYTHON_CONTROL_EXECUTED
Evidence Upgrade Basis: BOUNDED_LIBRARY_CONTROL_NOT_HOST_EVIDENCE

Original source main: `c77725b1bd79078791a08cda9a1d9b9ee72f1b18`
Delivery base: `59a8c2cfaae3c60ae7240b8ca55aa852830464a7` after A1 #1258 merge
Actual execution UTC: 2026-12-26T02:25:40.757166Z–02:25:40.764500Z (shared bounded local fixture window, before A1 delivery)
Environment: CPython 3.12.16

## INPUT_RECORD

Dec25 Task 创建时绑定与当前调用者状态不同；今天用 gate 顺序固定，区分共享与独立 Context

## EXTERNAL_SOURCE_RECORDS

Source ID: PYTHON-312-ASYNCIO-CREATE-TASK
URL: https://docs.python.org/3.12/library/asyncio-task.html#asyncio.create_task
Evidence Tier: PRIMARY_API_DOCUMENTATION
External Evidence: PUBLIC_DOC_AND_BOUNDED_LOCAL_CONTROL
Confidence: VERIFIED_FOR_LISTED_FIXTURES_ONLY
Uncertainty: 实际宿主调度、权限未观测
Accessed: 2026-12-26 (earlier read-only task)

## RAW_SIGNAL_LOG

```python
import asyncio
from contextvars import ContextVar,Context
async def run():
 x=ContextVar('x',default='initial')
 for mode in ('default','shared','separate'):
  gate=asyncio.Event()
  async def a():x.set('changed');gate.set()
  async def b():await gate.wait();return x.get()
  ctx=Context()
  if mode=='default':tasks=[asyncio.create_task(a()),asyncio.create_task(b())]
  elif mode=='shared':tasks=[asyncio.create_task(a(),context=ctx),asyncio.create_task(b(),context=ctx)]
  else:tasks=[asyncio.create_task(a(),context=Context()),asyncio.create_task(b(),context=Context())]
  out=await asyncio.gather(*tasks);print(mode,out[1],x.get());assert out[1]==('changed' if mode=='shared' else 'initial')
asyncio.run(run())

```

| 条件 | reader | parent |
| --- | --- | --- |
| default | initial | initial |
| shared | changed | initial |
| separate | initial | initial |

3/3 actual assertions passed; first shell escaping SyntaxError corrected before execution

## NEXT_HANDOFF

H2 须在 H1 合并精确回读后，将观察共享与授权实际效果分开

## BOUNDARY_CHECK

Boundary Violation: NO
独立科研复验、宿主应用 NOT_EXECUTED
