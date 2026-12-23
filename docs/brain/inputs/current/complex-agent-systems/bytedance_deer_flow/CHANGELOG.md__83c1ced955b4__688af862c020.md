# bytedance/deer-flow · CHANGELOG.md

> 当前有效引用快照. 完整原文由固定 Git Blob 保存, 当前活动输入不重复内联.

## 一眼看懂

| 字段 | 值 |
| --- | --- |
| 来源仓库 | [bytedance/deer-flow](https://github.com/bytedance/deer-flow) |
| 来源文件 | [CHANGELOG.md](https://github.com/bytedance/deer-flow/blob/688af862c020daa933c52ead6864549982d79403/CHANGELOG.md) |
| 来源版本 | `688af862c020daa933c52ead6864549982d79403` |
| 来源目录 Tree | `7f3467cfa593109c6a143ff97c9e39347654908c` |
| 来源内容 Blob | `83c1ced955b4f8d3f41d2c3d540e87888e2d9042` |
| 摄取时间 | `2026-12-23T01:58:42.644843+00:00` |
| 归属层 | `complex-agent-systems` |
| 可信度 | `1.0` |
| 记忆实体 | `external_doc_bytedance_deer_flow_changelog_md` |
| 快照模式 | `PINNED_EXTERNAL_REFERENCE` |
| 规范内容 SHA256 | `38336aeb4f7b6203cbd02d8ba543dedf4278b80095ec973f55dd25fcef93b712` |
| 原文字节数 | `1609325` |
| 原文行数 | `24233` |

## 本次变化

- 新增行数 `1234`.
- 删除行数 `5`.
- 完整 Diff 字节数 `106207`.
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

- [按固定源提交读取完整原文](https://github.com/bytedance/deer-flow/blob/688af862c020daa933c52ead6864549982d79403/CHANGELOG.md).
- 原文由来源 Blob SHA 与规范内容 SHA256 共同识别.
- 被替换的完整活动快照先原样封存到只追加 Archive.
- Diff 过长时只展示有界预览, 预览不代表完整差异.

<details>
<summary>展开有界版本差异</summary>

```diff
--- previous

+++ 83c1ced955b4f8d3f41d2c3d540e87888e2d9042

@@ -11,6 +11,194 @@

 ([2.3.0](https://github.com/bytedance/deer-flow/milestone/4)).
 
 ### Added
+- **search:** Serply `web_search` supports deployment-level `include_domains` and
+  `exclude_domains` filters on the `search`, `news` and `scholar` verticals, following the
+  shared DuckDuckGo domain rules: up to 10 domains per list, exact host or subdomain match with
+  exclusion taking precedence. Filtering happens locally on the original result URLs before
+  `max_results` is applied, keeping the original order without rewriting the query or sending
+  extra requests, so an active filter can return an empty `results: []` envelope while with
+  both lists disabled an empty search still returns the `No results found` error. On Scholar
+  the article link decides the row and `pdf_url` is cleared when the PDF link falls outside the
+  filters, and invalid domain lists fail before any request. Documented in
+  `docs/guide/skills-and-tools.md` and `backend/docs/CONFIGURATION.md`. ([#9570])
+
+- **loop-detection:** Loop detection gains two stagnation layers next to the exact-call hash
+  layer. `pingpong_cycle` catches period-2/3 alternations such as `bash` → `read_file` →
+  `bash` → `read_file` that never produce two identical consecutive calls, and
+  `jitter_stagnation` catches both near-duplicate retries (normalized token similarity at or
+  above 0.55 on tracked tools) and widely divergent commands that keep hitting the same
+  concrete error signature with no intervening file write or success. Error signatures keep
+  the most specific exception name or HTTP status, so `ImportError` turning into an
+  `AssertionError` after a file edit counts as progress and resets the streak, while edits
+  that only churn through error classes on the same target with zero passing runs still
+  escalate. `read_file` stays outside jitter tracking so sequential page reads never warn.
+  Stagnation detection is on by default and can be disabled by setting
+  `loop_detection.stagnation_detection_enabled` to `false`; thresholds are
+  `pingpong_warn_cycles` (2), `pingpong_hard_cycles` (3), `jitter_warn_threshold` (3),
+  `jitter_hard_limit` (5) and `jitter_similarity_threshold` (0.55). Documented in
+  `backend/docs/LOOP_DETECTION.md`. ([#9375])
+
+- **computer-use:** Computer Use Phase 2 adds a live desktop view with human takeover in the web
+  UI, a Capability Center setup panel, approval-gated secret typing, a Kubernetes desktop
+  template and a pure-MIT desktop runtime. A thread with an active desktop session ends in a
+  Desktop panel showing controller state, the lease countdown and live frames from
+  `/computer/stream`; a `computer_takeover` request renders a card with Take over, Release,
+  Done and Cancel, and pointer and keyboard input reaches the desktop only while this browser
+  holds control (`local_cua_driver` sessions show "Live view unavailable"). The Capability
+  Center gains a Computer Use panel with the runtime, readiness, every blocker under a stable
+  code and an Install button only where the backend allows a host install; the capability
+  listing carries an optional `computer_use` object whose install gate both the listing and
+  `install()` share. Operators map secret references to environment variable names in
+  `computer_use.secrets`. When `computer_type_secret` runs, the Gateway reads the referenced
+  value and sends it to the desktop runtime. The typing tool keeps the value out of its
+  arguments, approval card, `ToolMessage`, checkpoints, guardrail input, traces and logs.
+  In later observations, DeerFlow redacts only exact matches of current secret values in
+  accessibility-tree text. Screenshots can still show secrets, and changing or unsetting the
+  variable stops redaction of its old value. Registration requires `computer_type_secret` in
+  `hitl_approval.always_ask_tools`.
+  For Kubernetes, `docker/provisioner/desktop.py` and the Helm chart under `computerUse.desktop`
+  render an unprivileged desktop Deployment and a Service. Both always include ingress and
+  egress NetworkPolicies. Isolation depends on the cluster's CNI enforcing them. Egress
+  allows DNS and public internet access with built-in exclusions for private, link-local,
+  metadata, loopback and NAT64-mapped ranges. Add any Pod or Service CIDRs outside those
+  ranges to `computerUse.desktop.networkPolicy.extraBlockedCIDRs` in Helm or
+  `DESKTOP_EGRESS_BLOCKED_CIDRS` in the provisioner. Operators supply the desktop image.
+  `docker/desktop-bridge/` adds a pure-MIT `remote_cua` runtime
+  — Firefox ESR on Xvfb driving the MIT `cua-driver` behind a
+  bridge that serves the surface `CuaRemoteBackend` already speaks, keeps one driver
+  connection per session label, forwards only the eight tools with their arguments, delivers
+  input in the foreground, turns typing by element token into click-then-type, and resets the
+  application after each conversation; an opt-in Compose overlay builds it locally and no
+  image is published. Documented in `docs/guide/computer-use.md`,
+  `backend/docs/CONFIGURATION.md` and `docs/capability-center.md`. ([#9105])
+
+- **extensions:** Extensions can register converters for upload formats DeerFlow does not
+  read itself. A new `DocumentConverterRegistry` capability in `deerflow-extension-api`
+  (0.2.15 to 0.2.16, additive) lets `install()` call `document_converter(name, suffixes,
+  convert)` with a synchronous callable that turns one file into Markdown text; the registry
+  rejects a malformed name or suffix, a suffix DeerFlow converts itself, the `.md` companion
+  suffix and a duplicate converter name or suffix, and a registration that fails stops the
+  extension load with the cause. DeerFlow handles formats in `CONVERTIBLE_EXTENSIONS` whenever
+  conversion runs. Gateway uploads and project document reads require
+  `uploads.auto_convert_documents: true` to generate Markdown for both built-in and
+  extension formats. The embedded client's `upload_files` applies this setting only to
+  extension converters and attempts built-in conversion even when the setting is off.
+  If a converter is installed or removed between staging and publication, queued uploads
+  still publish the original files. No Markdown companion is generated for those files.
+  `TestRegistry(document_converters=True)` records registrations for extension tests.
+  Documented in `backend/docs/FILE_UPLOAD.md`,
+  `backend/docs/API.md` and the frontend extensions reference. ([#9465])
+
+- **middleware:** The context-budget guard calibrates its token estimate with the provider's
+  own usage reports and counts bound tool schemas. `ContextBudgetMiddleware` previously
+  compared a raw character-based estimate against the model's `context_window`; multibyte
+  text (CJK in particular) made that estimate undercount, so a request could pass the guard
+  and still be rejected by the provider with a 400 context-length error. The guard now counts
+  the request messages, the static system prompt and the bound tool schemas together, and
+  when a prior assistant message carries the provider's reported usage totals it scales the
+  estimate up (clamped to 1.25x) the same way `SummarizationMiddleware` already does, so
+  undercounted requests are trimmed before they reach the provider instead of failing the
+  turn. `trim_messages_to_budget` and the tool-output digest step accept the guard's counter
+  to keep estimates consistent throughout trimming. Built-in counters can skip full recounts
+  after dropping a unit. Custom `token_counter=` callables still receive the complete list
+  of remaining messages. Documented in `backend/docs/summarization.md`. ([#9415])
+
+- **extensions:** Extensions can now discover optional host registration capabilities
+  explicitly instead of stubbing unrelated registry methods, and test that path without the
+  harness. `deerflow-extension-api` 0.2.15 (additive; `ExtensionRegistry` is unchanged, so
+  independent structural registries and existing hosts keep working) adds the runtime-checkable
... [DIFF_PREVIEW_TRUNCATED]
```

</details>
