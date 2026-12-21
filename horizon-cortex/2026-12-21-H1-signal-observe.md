# H1 — 2026-12-21 / 回调的上下文取决于注册时机与显式参数

## CORTEX_RUN_HEADER
Task ID: H1
Canonical Identity: welcome/horizon/H1
Loop Stage: Observe
Host Repository: welcome-to-github
Logical Date: 2026-12-21
Logical Timezone: Asia/Shanghai
Record Provenance: HUMAN_AUTHORIZED_SUBSTITUTE
Task Status: BOUNDED_LOCAL_OBSERVATION_COMPLETE
Source Status: VERIFIED_SOURCE_SCOPE
Current Path Status: REVIEW_CANDIDATE
Source Identity: CPython 3.12.16 asyncio.Future.add_done_callback documentation
Source Authority For Claim: PRIMARY_LANGUAGE_LIBRARY_DOCUMENTATION_FOR_LIBRARY_SEMANTICS_ONLY
Independent Verification: NOT_EXECUTED_AS_INDEPENDENT_THIRD_PARTY
Host Applicability: RESEARCH_ONLY_NOT_TESTED_ON_HOST
Original Execution Status: BOUNDED_LOCAL_CPYTHON_CONTROL_EXECUTED
Evidence Upgrade Basis: BOUNDED_LIBRARY_CONTROL_NOT_HOST_EVIDENCE

实际执行：2026-12-21T03:22:15Z / 北京时间 11:22:15；独立临时环境，CPython 3.12.16；来源由维护协调端按官方文档复核
执行身份：Relay 委派的本地受控验证，不能证明 GitHub Actions、宿主生产运行、外部系统写入或独立第三方复现
Source main: `824a60d52e5aad56539df8125a99435c95614416`

## INPUT_RECORD

输入范围：官方固定版本文档与单进程本地合成夹具，无待合并上游依赖；先观察原始返回，再记录边界

## EXTERNAL_SOURCE_RECORDS

Source ID: PYTHON-312-ASYNCIO-FUTURE
URL: https://docs.python.org/3.12/library/asyncio-future.html#asyncio.Future.add_done_callback
Evidence Tier: PRIMARY_API_DOCUMENTATION
External Evidence: PUBLIC_DOC_AND_BOUNDED_LOCAL_CONTROL
Confidence: VERIFIED_FOR_LISTED_FIXTURES_ONLY
Uncertainty: 真实宿主、外部接收端与独立复现尚未验证

## RAW_SIGNAL_LOG

[CPython 3.12 Future.add_done_callback](https://docs.python.org/3.12/library/asyncio-future.html#asyncio.Future.add_done_callback) 描述默认采用调用时的当前上下文，可显式指定另一上下文；且已经完成的 Future 仍调度回调，而非让回调自动继承更早的提交来源

| 受控条件 | 回调实际读到 |
| --- | --- |
| 挂起时注册，未传 context | register-scope |
| 挂起时注册，传指定 context | explicit-scope |
| 已解决后才注册，随后调用方再次改值 | completion-scope |

第三组反驳了“哪怕事后才注册，也会自动读取原任务启动时上下文”的强说法；变量名 completion-scope 表示本地实验中的注册时读值，不表示回调核验了任何真实执行者身份

本地载荷是为了看清 API 语义；源文档不是本仓部署规范. 本次没有验证持久化、ACL、跨进程传播或原任务的外部副作用. H2 只能继承这一条外部证据谱系，不能把转述算作独立证实

## NEXT_HANDOFF

H2 只能继承这条证据链，另记录本地抽象控制，不增加独立来源

## BOUNDARY_CHECK

Boundary Violation: NO
无独立第三方、生产验收或宿主状态结论
