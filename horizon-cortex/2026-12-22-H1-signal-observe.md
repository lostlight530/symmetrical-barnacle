# H1 — 2026-12-22 / 创建 Task 时固定的上下文不是父调用的当前状态

## CORTEX_RUN_HEADER
Task ID: H1
Canonical Identity: welcome/horizon/H1
Loop Stage: Observe
Host Repository: welcome-to-github
Logical Date: 2026-12-22
Logical Timezone: Asia/Shanghai
Record Provenance: HUMAN_AUTHORIZED_SUBSTITUTE
Task Status: BOUNDED_LOCAL_OBSERVATION_COMPLETE
Source Status: VERIFIED_SOURCE_SCOPE
Current Path Status: REVIEW_CANDIDATE
Source Identity: CPython 3.12 asyncio.create_task
Source Authority For Claim: PRIMARY_LANGUAGE_LIBRARY_DOCUMENTATION_FOR_LIBRARY_SEMANTICS_ONLY
Independent Verification: NOT_EXECUTED_AS_INDEPENDENT_THIRD_PARTY
Host Applicability: RESEARCH_ONLY_NOT_TESTED_ON_HOST
Original Execution Status: BOUNDED_LOCAL_CPYTHON_CONTROL_EXECUTED
Evidence Upgrade Basis: BOUNDED_LIBRARY_CONTROL_NOT_HOST_EVIDENCE

Source main: `921fab7892c33c23d99201c886c736738b860d8f`
Actual execution UTC: 2026-12-22T03:56:18.706028+00:00–2026-12-22T03:56:18.707003+00:00
Environment: CPython 3.12.16; local bounded fixture; no hosted execution

## INPUT_RECORD

官方文档与本地合成输入；前置今日 Parallax/Ballast 远端交付仍未观察，本记录仅准备独立 Observe 候选，不启动同日依赖 Orient

## EXTERNAL_SOURCE_RECORDS

Source ID: PYTHON-312-ASYNCIO-TASK
URL: https://docs.python.org/3.12/library/asyncio-task.html#asyncio.create_task
Evidence Tier: PRIMARY_API_DOCUMENTATION
External Evidence: PUBLIC_DOC_AND_BOUNDED_LOCAL_CONTROL
Confidence: VERIFIED_FOR_LISTED_FIXTURES_ONLY
Uncertainty: 跨进程传播、权限及实际宿主未执行

## RAW_SIGNAL_LOG

使用 ContextVar scope，父任务置 before；创建普通任务并以 Event 阻塞，再复制当前 context 并设置 specified 创建显式上下文任务. 父任务随后置 after 并释放 Event，读取返回

| 读者 | 实际值 |
| --- | --- |
| 默认 create_task | before |
| 显式 context | specified |
| 父任务当前值 | after |

三项断言实际通过. 前日控制对象为回调注册时绑定，此次为 Task 创建时的上下文与随后父任务改变的区别，不把回调和 Task 生命周期混为一体. 反例：父任务当前值 after 不等于早先创建的任务看到的 before

判断：观察到的是本地上下文拷贝及显式参数边界，未观察生产授权、任务接收、跨环境或外部效果. 真实任务若使用动态授权，应另取目标版本、授权时点与接收端证据

## NEXT_HANDOFF

仅待 H1 真实合并并回读后方可执行同日 H2，不能因本地文件存在就满足前置闸门

## BOUNDARY_CHECK

Boundary Violation: NO
无宿主改动、网络效果或独立复验
