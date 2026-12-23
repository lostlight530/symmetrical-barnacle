# H1 — 2026-12-23 / 恢复 Token 合法不等于嵌套作用域已经恢复

## CORTEX_RUN_HEADER
Task ID: H1
Canonical Identity: welcome/horizon/H1
Loop Stage: Observe
Host Repository: welcome-to-github
Logical Date: 2026-12-23
Logical Timezone: Asia/Shanghai
Record Provenance: HUMAN_AUTHORIZED_SUBSTITUTE
Task Status: BOUNDED_LOCAL_OBSERVATION_COMPLETE
Source Status: VERIFIED_SOURCE_SCOPE
Current Path Status: REVIEW_CANDIDATE
Source Identity: CPython 3.12 contextvars.ContextVar.reset
Source Authority For Claim: PRIMARY_LANGUAGE_LIBRARY_DOCUMENTATION_FOR_LIBRARY_SEMANTICS_ONLY
Independent Verification: NOT_EXECUTED_AS_INDEPENDENT_THIRD_PARTY
Host Applicability: RESEARCH_ONLY_NOT_TESTED_ON_HOST
Original Execution Status: BOUNDED_LOCAL_CPYTHON_CONTROL_EXECUTED
Evidence Upgrade Basis: BOUNDED_LIBRARY_CONTROL_NOT_HOST_EVIDENCE

Original source main: `0f29efef1496b89243227f49c84fe2506af62c56`
Delivery base after scheduled Daily merge: `f85110692d08078ddbd7b90d823b792471e4c7ab`
Actual execution UTC: 2026-12-23T04:22:16.516555+00:00–2026-12-23T04:22:16.516709+00:00
Environment: CPython 3.12.16, isolated in-memory control

## INPUT_RECORD

Dec20 区分副本与对象隔离；Dec21 观察回调注册上下文；Dec22 观察 Task 创建时的上下文来源，本轮改为固定同一 Context 内两个有效 Token 的恢复先后次序，同时对照其他 Context 尝试使用及重复使用

研究假设：只要每个 Token 都有效，任意恢复顺序均还原初始状态，若出现合法调用却有不同最终状态则否证

## EXTERNAL_SOURCE_RECORDS

Source ID: PYTHON-312-CONTEXTVARS
URL: https://docs.python.org/3.12/library/contextvars.html#contextvars.ContextVar.reset
Evidence Tier: PRIMARY_API_DOCUMENTATION
External Evidence: PUBLIC_DOC_AND_BOUNDED_LOCAL_CONTROL
Confidence: VERIFIED_FOR_LISTED_FIXTURES_ONLY
Uncertainty: 真实 Agent 的 scope 栈、授权主体与跨进程传播未观察
Accessed: 2026-12-23

文档定义 reset 恢复相应 set 之前的变量值而非普遍恢复初始全局状态；两个局部变量的测试不证明任意嵌套系统性质

## RAW_SIGNAL_LOG

固定默认 absent；每例新建变量，先设置 outer，再设置 inner；顺序为唯一变量，分别使用反向及正向的两个 Token；读取每次实际值；另在复制 Context 使用原 Token，最后复用已消耗 Token

| 场景 | 初始观察 | 首次 reset 后 | 第二次 reset 后 |
| --- | --- | --- | --- |
| LIFO | inner | outer | absent |
| out-of-order | inner | absent | outer |

复制 Context 中调用原 Token：ValueError；成功 reset 后再次使用：RuntimeError；四项断言退出 0

复演片段：

```python
from contextvars import ContextVar
v=ContextVar("scope",default="absent")
t1=v.set("outer"); t2=v.set("inner")
v.reset(t1); assert v.get()=="absent"
v.reset(t2); assert v.get()=="outer"
```

观察否证任意顺序均恢复初始状态；成功 reset 不足以推出嵌套作用域恢复，因为恢复的是对应操作的旧值，单次合法调用与整体逆序可撤销是不同约束

## NEXT_HANDOFF

H2 只能在本日 H1 实际合并且从新 main 读取精确 blob 后执行；未来研究将 Token 所属 Context、恢复顺序、外部效果证据及当前权限独立记录

## BOUNDARY_CHECK

Boundary Violation: NO
无宿主改动、生产授权、网络效果或独立第三方复验
