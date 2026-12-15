# H1 — 2026-12-15 / 取消来源与流式异常交付

## CORTEX_RUN_HEADER
Task ID: H1
Cortex: horizon-cortex
Host Repository: welcome-to-github
Canonical Identity: welcome/horizon/H1
Cadence: Daily
Loop Stage: Observe
Logical Date: 2026-12-15
Logical Timezone: Asia/Shanghai
Execution Time UTC: 2026-12-15T02:06:44.578Z
Execution Time Asia/Shanghai: 2026-12-15T10:06:44.579+08:00
Agent: Codex / GPT_NATIVE / HUMAN_REQUESTED
Record Provenance: HUMAN_AUTHORIZED_SUBSTITUTE
Knowledge Source: PINNED_PRIMARY_PATCH
Network Status: AVAILABLE_FOR_SELECTED_SOURCE
Source Status: VERIFIED_SOURCE_SCOPE
Task Status: SUCCESS
Source Identity: openai/openai-agents-python@27255a638b5075005cc2ce20d6256202713b693a
Source Authority For Claim: PRIMARY_IMPLEMENTATION_AND_TEST_SOURCE
Evidence Class: EXTERNAL_SOFTWARE_SOURCE
Independent Verification: SOURCE_REVIEW_ONLY / UPSTREAM_TESTS_NOT_EXECUTED
Host Applicability: NOT_ESTABLISHED / NO_HOST_ADOPTION
Local Incident Evidence: NOT_ESTABLISHED
Evidence Upgrade Basis: NEW_PINNED_IMPLEMENTATION_DIFF
Original Execution Status: BOUNDED_SOURCE_REVIEW_EXECUTED
Current Path Status: LOCAL_CANDIDATE_AT_AUTHORING
Repository Inspection: RESEARCH_SURFACE_ONLY
GitHub Actions Inspection: NOT_PERFORMED_FOR_RESEARCH
Write Scope: horizon-cortex/2026-12-15-H1-signal-observe.md
Boundary Violation: NO
Host Repository Change: NO

## INPUT_RECORD
- horizon-cortex/2026-11-H6-horizon-memorize.md | blob 39a5a2a0d4793c11baab89e5c580c47e447700dc | prior boundary and handoff review
- horizon-cortex/2026-12-14-H1-signal-observe.md | blob 38879ce38ea74eb457f1294345293d1f02f43f30 | prior boundary and handoff review
- horizon-cortex/2026-12-14-H2-horizon-orient.md | blob 290a5fa17f4b5e3abd988d6ab628fb8bc966e03a | prior boundary and handoff review
- horizon-cortex/2026-W49-H4-narrative-act.md | blob 89b7ece4dac54ac6f2cc38e22acfb85ed8c5f71a | prior boundary and handoff review
最近H4/A4强调先固定对象与原始状态，再解释回执；月度基线保留来源、执行与效果分离，不晋升长期结论
昨日对象是工具历史裁剪示例；今日为不同的实现及测试差异，不是重复报道昨日文档
检索范围：上游最近三条提交，重点查看取消传播、异步错误处理及工具结果身份；不宣称已覆盖所有协议、厂商、产品或生态变化

## EXTERNAL_SOURCE_RECORDS
Source ID: SDK-27255a63
Title: fix(handoff): Surface cancelled input checks in streamed runs (#6738)
Publisher: OpenAI repository maintainers
URL: https://github.com/openai/openai-agents-python/commit/27255a638b5075005cc2ce20d6256202713b693a
Published or Updated Date: 2026-12-15T01:39:29Z
Date Checked: 2026-12-15T02:06:44.578Z
Source Type: primary implementation and test patch
Evidence Tier: PRIMARY_SOURCE_FOR_CODE_CLAIM
Access Status: PATCH_OPENED_AND_INSPECTED
Independent Source: ONE_PUBLISHER_LINEAGE
Claim Supported: 固定差异将 CancelledError 分支放在普通 Exception 分支之前；新增 hybrid 多继承异常控制，保留调用方 immediate 取消与依赖取消的不同流式行为
Claim Not Supported: 安装版实际行为、发布包覆盖、宿主采用、生产恢复和外部效果
Relevance: 取消来源与流式异常交付
Confidence: HIGH_FOR_INSPECTED_DIFF_ONLY
Limitations: 未安装或执行上游SDK，未运行上游pytest，测试断言属于发布者源码，不能记作本地执行

## RAW_SIGNAL_LOG
Signal ID: H1-20261215-27255a63
Signal: 固定差异将 CancelledError 分支放在普通 Exception 分支之前；新增 hybrid 多继承异常控制，保留调用方 immediate 取消与依赖取消的不同流式行为
Source IDs: SDK-27255a63
What Changed: 具体分支或异常观测路径及其有限测试控制，而不是全局可靠性升级
Why It May Matter: 相同表面返回或日志状态可能来自不同执行路径，解释时应保留来源及调用边界
Evidence Tier: PRIMARY_IMPLEMENTATION_AND_TEST_SOURCE
Freshness: source committed on Dec15 Asia/Shanghai, checked at the timestamp above
Possible Noise: 测试及实现的有限更改不证明生产事故频率
Needs H2 Verification: YES
Uncertainty: 包版本、运行条件、外部effect与生产场景均未测量

## FAILURE_AND_COUNTEREVIDENCE
HybridCancellation 同时属于 CancelledError 和 Exception，分支顺序影响分类；同样的取消表象不证明此前副作用被回滚
External Risk: 对错误传播或诊断静默作超出证据的完成推断
Local Incident: NOT_ESTABLISHED
Existing Defense: NOT_MEASURED
Measured Effectiveness: NOT_COMPUTED

## EVIDENCE_DELTA
NEW_EVIDENCE: 新固定提交的实现及测试差异
CORRECTED_INTERPRETATION: 源码测试断言不是本次上游运行回执
UNCHANGED_BOUNDARY: 同一发布者谱系不构成独立重复验证
NEW_COUNTEREVIDENCE: HybridCancellation 同时属于 CancelledError 和 Exception，分支顺序影响分类；同样的取消表象不证明此前副作用被回滚
UNKNOWN_RETAINED: 安装版、调用轨迹、实际接收端和效果
NEXT_RETEST_CONDITION: 固定运行版本与完整输入，分别观察调用取消、依赖取消、错误消费和外部接收端

## NEXT_HANDOFF
同日H2必须等待本原始PR合并并从最新main回读，重新检查反例与适用性
本观察不做周决策，不实施宿主机制，不压缩长期记忆
W50 原生周任务独立记账，十二月 OPEN；没有把自然周关闭写作研究验收

## BOUNDARY_CHECK
只新增当天研究文件，未修改旧日期、其他作者记录、宿主实现、Actions、依赖、归档、前端或权限
维护层的远端版本检查与本研究的证据人口分开；没有将其他仓的运行结果当作本研究验证
