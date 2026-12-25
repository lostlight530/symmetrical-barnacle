# H1 — 2026-12-25 / Task 创建时的 Context 不等于执行时调用方状态

## CORTEX_RUN_HEADER
Task ID: H1
Canonical Identity: welcome/horizon/H1
Loop Stage: Observe
Host Repository: welcome-to-github
Logical Date: 2026-12-25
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

Original source main: `0c65c77abf683ac299d149a39b5880777fa95fe5`
Actual execution UTC: 2026-12-25T02:45:29.740037Z–02:45:29.750354Z (shared bounded local fixture window)
Environment: CPython 3.12.16

## INPUT_RECORD

Dec24 已区分 reset 恢复引用与历史内容，本轮固定不可变字符串 and gate 同时释放，隔离 Task 创建时的 Context 与执行时调用方当前值；不重复可变对象实验

## EXTERNAL_SOURCE_RECORDS

Source ID: PYTHON-312-ASYNCIO-CREATE-TASK
URL: https://docs.python.org/3.12/library/asyncio-task.html#asyncio.create_task
Evidence Tier: PRIMARY_API_DOCUMENTATION
External Evidence: PUBLIC_DOC_AND_BOUNDED_LOCAL_CONTROL
Confidence: VERIFIED_FOR_LISTED_FIXTURES_ONLY
Uncertainty: 宿主调度、权限与实际交互未观测
Accessed: 2026-12-25

Task 接收显式 context 或复制当前 context，不自动追踪调用方此后绑定

## RAW_SIGNAL_LOG

```python
import asyncio
from contextvars import ContextVar,copy_context
async def main():
    x=ContextVar('state'); x.set('old')
    async def child(gate):
        await gate.wait(); return x.get()
    gate=asyncio.Event()
    t1=asyncio.create_task(child(gate)); ctx=copy_context(); x.set('new')
    t2=asyncio.create_task(child(gate))
    t3=asyncio.create_task(child(gate),context=ctx)
    gate.set(); out=await asyncio.gather(t1,t2,t3)
    print(out,x.get())
    assert out==['old','new','old'] and x.get()=='new'
asyncio.run(main())
```

| Task | 创建条件 | 实际读回 |
| --- | --- | --- |
| t1 | 改绑定前默认 context | old |
| t2 | 改绑定后默认 context | new |
| t3 | 改绑定后显式旧 context | old |

调用方 gate 释放时读 new；三任务输出 old/new/old，断言退出0，全由受控本地夹具观测

## NEXT_HANDOFF

H2 须在 H1 合并精确回读后，区分传递上下文版本、当前有效任务约束和接收方实际效果

## BOUNDARY_CHECK

Boundary Violation: NO
未修改生产权限，不将库行为解释为实际宿主授权；独立科研复验 NOT_EXECUTED
