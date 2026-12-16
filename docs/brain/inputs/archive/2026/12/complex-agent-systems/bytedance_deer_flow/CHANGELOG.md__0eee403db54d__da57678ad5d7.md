# bytedance/deer-flow · CHANGELOG.md

> 当前有效引用快照. 完整原文由固定 Git Blob 保存, 当前活动输入不重复内联.

## 一眼看懂

| 字段 | 值 |
| --- | --- |
| 来源仓库 | [bytedance/deer-flow](https://github.com/bytedance/deer-flow) |
| 来源文件 | [CHANGELOG.md](https://github.com/bytedance/deer-flow/blob/da57678ad5d70705060a577de193f5e92a0b3f22/CHANGELOG.md) |
| 来源版本 | `da57678ad5d70705060a577de193f5e92a0b3f22` |
| 来源目录 Tree | `5d84c02102c4c4b724ae1e1da504ae72d01be830` |
| 来源内容 Blob | `0eee403db54d78f47f752750b2713c288cbd5c02` |
| 摄取时间 | `2026-12-10T10:11:21.003825+00:00` |
| 归属层 | `complex-agent-systems` |
| 可信度 | `1.0` |
| 记忆实体 | `external_doc_bytedance_deer_flow_changelog_md` |
| 快照模式 | `PINNED_EXTERNAL_REFERENCE` |
| 规范内容 SHA256 | `06721feeeea44c28355846e9a88b6e50290de059895a8c5a4c24734e62fc3073` |
| 原文字节数 | `1339636` |
| 原文行数 | `20777` |

## 本次变化

- 新增行数 `12`.
- 删除行数 `0`.
- 完整 Diff 字节数 `1327`.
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

- [按固定源提交读取完整原文](https://github.com/bytedance/deer-flow/blob/da57678ad5d70705060a577de193f5e92a0b3f22/CHANGELOG.md).
- 原文由来源 Blob SHA 与规范内容 SHA256 共同识别.
- 被替换的完整活动快照先原样封存到只追加 Archive.
- Diff 过长时只展示有界预览, 预览不代表完整差异.

<details>
<summary>展开有界版本差异</summary>

```diff
--- previous

+++ 0eee403db54d78f47f752750b2713c288cbd5c02

@@ -798,6 +798,17 @@

   ([#7986])
 
 ### Fixed
+
+- **agents:** A skipped or failed compaction no longer leaves a long thread
+  unable to call the model. Before a model request,
+  `ContextBudgetMiddleware` compares the request's approximate token count with
+  the model entry's declared `context_window` less room for the completion, and
+  trims only the outgoing request copy. It preserves system messages and the
+  current user turn, keeps tool-call/tool-result pairs together, shortens older
+  tool output before dropping old turns, and leaves checkpoints and displayed
+  history unchanged. If a provider still reports a context-overflow
+  400/413/422, `LLMErrorHandlingMiddleware` retries once against the provider's
+  stated limit (or a conservative fraction of the rejected request). ([#9099])
 
 - **knowledge:** A retrieval entry can no longer survive a budget cut without the evidence it
   cites. A provider can declare a hit's required evidence with `RetrievalHit.depends_on` (unique
@@ -20763,3 +20774,4 @@

 [#8867]: https://github.com/bytedance/deer-flow/pull/8867
 [#8870]: https://github.com/bytedance/deer-flow/pull/8870
 [#8884]: https://github.com/bytedance/deer-flow/pull/8884
+[#9099]: https://github.com/bytedance/deer-flow/issues/9099
```

</details>
