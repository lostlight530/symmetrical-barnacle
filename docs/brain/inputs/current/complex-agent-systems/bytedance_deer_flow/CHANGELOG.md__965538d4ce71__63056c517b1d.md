# bytedance/deer-flow · CHANGELOG.md

> 当前有效引用快照. 完整原文由固定 Git Blob 保存, 当前活动输入不重复内联.

## 一眼看懂

| 字段 | 值 |
| --- | --- |
| 来源仓库 | [bytedance/deer-flow](https://github.com/bytedance/deer-flow) |
| 来源文件 | [CHANGELOG.md](https://github.com/bytedance/deer-flow/blob/63056c517b1d2de8f37438528c0eb4a146206acf/CHANGELOG.md) |
| 来源版本 | `63056c517b1d2de8f37438528c0eb4a146206acf` |
| 来源目录 Tree | `d693347ecc20d6b98a3a8b0c2ade62e3641c1b52` |
| 来源内容 Blob | `965538d4ce71b585e29087bc2fd75a805aaecba2` |
| 摄取时间 | `2026-12-21T00:56:34.217573+00:00` |
| 归属层 | `complex-agent-systems` |
| 可信度 | `1.0` |
| 记忆实体 | `external_doc_bytedance_deer_flow_changelog_md` |
| 快照模式 | `PINNED_EXTERNAL_REFERENCE` |
| 规范内容 SHA256 | `cd3f44291dfbba88f2446d2d29d9200ebd08202e5f407a13c2e4e991fef5f994` |
| 原文字节数 | `1513455` |
| 原文行数 | `23004` |

## 本次变化

- 新增行数 `4`.
- 删除行数 `0`.
- 完整 Diff 字节数 `642`.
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

- [按固定源提交读取完整原文](https://github.com/bytedance/deer-flow/blob/63056c517b1d2de8f37438528c0eb4a146206acf/CHANGELOG.md).
- 原文由来源 Blob SHA 与规范内容 SHA256 共同识别.
- 被替换的完整活动快照先原样封存到只追加 Archive.
- Diff 过长时只展示有界预览, 预览不代表完整差异.

<details>
<summary>展开有界版本差异</summary>

```diff
--- previous

+++ 965538d4ce71b585e29087bc2fd75a805aaecba2

@@ -4366,6 +4366,10 @@

   so a larger chart was skipped before upload and the turn arrived without it.
   The cap now matches the platform's 10 MB for images; the 20 MB file limit is
   unchanged. ([#8174])
+
+- **sandbox:** AIO sandboxes are recycled when a Bash command may still be
+  running and its session cannot be closed, preventing late writes after warm
+  reuse. Commands confirmed to have terminated remain reusable.
 
 - **threads:** Deleting a conversation on Windows no longer fails with
   `Failed to delete local thread data.` when the workspace holds a file whose
```

</details>
