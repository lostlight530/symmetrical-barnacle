# bytedance/deer-flow · CHANGELOG.md

> 当前有效引用快照. 完整原文由固定 Git Blob 保存, 当前活动输入不重复内联.

## 一眼看懂

| 字段 | 值 |
| --- | --- |
| 来源仓库 | [bytedance/deer-flow](https://github.com/bytedance/deer-flow) |
| 来源文件 | [CHANGELOG.md](https://github.com/bytedance/deer-flow/blob/9a6a6089b1b911595edbb06b3809a07440abde27/CHANGELOG.md) |
| 来源版本 | `9a6a6089b1b911595edbb06b3809a07440abde27` |
| 来源目录 Tree | `b117eddc9ba2aee99c595f48f7223f2d48c9858d` |
| 来源内容 Blob | `2c4029491190e99413b615ba8c75709d8c2b85b8` |
| 摄取时间 | `2026-12-16T09:42:56.303644+00:00` |
| 归属层 | `complex-agent-systems` |
| 可信度 | `1.0` |
| 记忆实体 | `external_doc_bytedance_deer_flow_changelog_md` |
| 快照模式 | `PINNED_EXTERNAL_REFERENCE` |
| 规范内容 SHA256 | `457c4c7b4e98da016acf7c945d91f0c29b79d5204b59e302e0ae1e3597cff936` |
| 原文字节数 | `1513237` |
| 原文行数 | `23000` |

## 本次变化

- 新增行数 `2253`.
- 删除行数 `30`.
- 完整 Diff 字节数 `189241`.
- 来源变化不等于本仓执行验证或独立研究次数.

## 阅读导航

- Changelog
- [Unreleased]
- Added
- Changed
- Fixed
- Security
- Documentation
- Internal
- [2.2.0] — 2026-10-29
- Added
- Scheduler
- Agents & runtime
- Memory
- Knowledge & retrieval
- Skills
- Models & integrations
- Channels
- Auth & guardrails
- Extensions & plugins
- Persistence
- Frontend
- Changed
- Fixed
- Security

## 原文完整性与取回

- [按固定源提交读取完整原文](https://github.com/bytedance/deer-flow/blob/9a6a6089b1b911595edbb06b3809a07440abde27/CHANGELOG.md).
- 原文由来源 Blob SHA 与规范内容 SHA256 共同识别.
- 被替换的完整活动快照先原样封存到只追加 Archive.
- Diff 过长时只展示有界预览, 预览不代表完整差异.

<details>
<summary>展开有界版本差异</summary>

```diff
--- previous

+++ 2c4029491190e99413b615ba8c75709d8c2b85b8

@@ -11,6 +11,258 @@

 ([2.3.0](https://github.com/bytedance/deer-flow/milestone/4)).
 
 ### Added
+- **scheduler:** Signed-in system administrators with the required route permissions can pass
+  `owner_user_id` to list, inspect or pause another user's scheduled tasks, even if the account
+  is disabled. Selecting an owner returns only the task ID, title, status, next run time and
+  active run status. Pausing a task preserves its execution owner. ([#8620])
+
+- **context:** The composer gains a read-only context ring next to the model picker that decomposes
+  the request the model actually receives, not just checkpoint messages. With `token_usage.enabled`
+  on, opening the ring lists approximate token counts for five groups — system prompt, tools
+  (built-in / MCP), skills, memory & context, conversation — plus the remaining space. A new
+  read-only `ContextUsageMiddleware` captures the snapshot immediately outside
+  `SystemMessageCoalescingMiddleware` so injected messages keep their provenance; it never rewrites
+  the request, counts ride the model node's response, and only integer counts persist. The optional
+  per-model `context_window` field is now exposed via `/api/models`: with a window, every share and
+  the remaining space are relative to it; without one, the ring switches to a dashed track, shares
+  become relative to the tokens already used, and `percentage` and `remaining_tokens` are null. `GET
+  /api/threads/{id}/token-usage` gains an additive nullable `context_usage.breakdown` object, and
+  the `deerflow_context_usage` stamp is server-owned message metadata, stripped at both Gateway
+  input boundaries so a client cannot forge counts. Staleness is fail-closed: manual compaction
+  clears the stamp and a snapshot followed by tool output is skipped until the next model call.
+  Counts use LangChain's character-based approximation (~4 chars/token) and undercount CJK like the
+  existing gauge. Documented in `docs/guide/context.md`. ([#8237])
+
+- **coordination:** Background workers can be referenced directly from the main composer with
+  `@`-mentions or a one-click "Reference in main chat" button on the worker panel and the Session
+  Relations card. The backend verifies each client-supplied `worker_references[].task_id` (up to 8
+  per message) against the owner and `parent_thread_id`, then injects a request-only JSON snapshot
+  of the verified workers as an untrusted `HumanMessage`, tagging the mentioned occurrences with
+  non-colliding `[worker_ref_N]` markers paired to `ref_key` entries so repeated or plain-text
+  occurrences of the same `@Title` stay unambiguous; references persist across linked clarification
+  replies and stop at any terminal assistant reply. The lead prompt gains static guidance to match
+  each marker to its entry and act through the background task tools. Edit-and-rerun tracks selected
+  workers across text edits with UTF-16 `mention_spans` and rejects ambiguous duplicate-title edits
+  with 409 instead of silently rebinding; Input Polish round-trips selected references through
+  reserved `[[DEERFLOW_REF_N]]` placeholders and fails closed if polishing breaks the mapping. The
+  `MentionPicker` gains a searchable Background workers group (by title, status, objective snippet
+  or task ID), sent messages show clickable `WorkerReferenceChip` badges that reopen the worker
+  panel, and busy-turn submission is blocked while a draft still holds inline references. Documented
+  in `docs/guide/knowledge-retrieval.md`. ([#8959])
+
+- **frontend:** Background workers get first-class Web UI surfaces in the main conversation. A
+  `BackgroundTaskReceiptCard` renders on `start_background_task` tool messages with live status
+  updates and a one-click `View` entry, a collapsible floating `SessionRelationsCard` lists the
+  thread's active and previous workers, and a resizable `WorkerThreadPanel` drawer opens the
+  worker's live progress stream with an expanded `Artifacts` download list. A shared
+  `WorkerComposer` keeps worker drafts, attachments and per-pause reply drafts isolated from the
+  parent chat's input state, keyed by task, execution, pause kind and interrupt ID. When a worker
+  waits for a text answer, an explicit reply composer appears with the pending question;
+  clarification cards bind only to the active pause's `request_id`, tool approvals stay inline, and
+  expired worker authorization surfaces a `WorkerAuthorizationAlert` that disables replies until the
+  owner renews via `PUT /api/coordination/tasks/{id}/authorization`. The expanded managed worker
+  view restricts the composer to plain text, aligns Stop with `cancelCoordinationTask`, routes
+  clarification replies through `/resume` with `expectedExecutionId`/`expectedInterruptId`, and
+  shows a "Sending will reopen this worker" notice on settled workers. English and Simplified
+  Chinese copy ship under `coordinationTasks`, and `docs/guide/workspace.md` documents the flows.
+  ([#8958])
+
+- **coordination:** Conversations gain persistent background workers: a lead agent can start a
+  long-running worker task, keep chatting, and be woken when the worker finishes, fails or needs
+  input. New `start_background_task`, `send_task_followup`, `get_background_task` and
+  `cancel_background_task` tools create and manage coordination tasks bound to the parent thread,
+  with message-bound submission keys for idempotent replay. Creation, assignment, grant and initial
+  execution commit in one transaction, so a Gateway restart right after creation recovers cleanly,
+  and managed worker threads are excluded from ordinary thread, project-file and workspace-search
+  listings. Durable parent wakeup events (`completed`, `failed`, `waiting_for_input`) start
+  `coordination_wakeup` runs revalidated under lock at start: a stale wakeup — pause already
+  answered, worker cancelled, newer parent run — retires as `interrupted` without invoking the
+  parent agent, and attempts interrupted by a crash or shutdown retry without duplicating runs.
+  `POST /api/coordination/tasks/{task_id}/resume` requires `expected_execution_id` to reject stale
+  pause cards with 409, and settled workers can be reopened with a follow-up. `GET
+  /api/threads/{thread_id}/coordination-tasks` lists a thread's workers, Gateway admission strips
+  client-forged worker and wakeup metadata and recursive dispatch tools from managed workers, parent
+  thread deletion requires `runs:cancel` to cancel active child workers, and migration
+  `0068_coordination_parent_thread` adds the parent-thread, title and wakeup-state columns.
+  ([#8957])
+
+- **extensions:** Extensions can now provide the run-event store, the same way they already provide
+  knowledge providers. `ExtensionRegistry.run_event_store(name, factory)` joins
+  `deerflow-extension-api` (0.2.13 to 0.2.14, additive; the default returns `False`), and the host
+  collects registered factories into `LoadedExtensions`. `run_events.backend` becomes a
+  syntax-checked name (`^[a-z][a-z0-9_-]{0,63}$`) that the Gateway resolves against its own
+  extension snapshot after `load_extensions()`: an unknown name, or a provider plugin that failed to
+  load, stops startup with a message naming the backend, the extension-provided backends and the
+  failed extensions, and never falls back to another backend. Built-in names (`memory`, `db`,
+  `jsonl`), duplicates and names failing the syntax check are rejected, and `producer_fencing:
+  strict` still requires `db`. Nothing changes for a deployment using a built-in backend. ([#9178])
+
+- **workspace:** Set `sidebar_run_status: true` in `config.yaml` and refresh the workspace to
+  show run markers in Recent Chats and project chats. The feature is off by default. A ring
+  marks queued or running work. Hover over it to tell which. An amber question bubble signals
+  a request for input or approval. A blue dot indicates completion and a red dot indicates
+  failure or timeout. A gray clock marks a schedule waiting to run. Schedules without a chat
+  stay on the Scheduled Tasks page.
... [DIFF_PREVIEW_TRUNCATED]
```

</details>
