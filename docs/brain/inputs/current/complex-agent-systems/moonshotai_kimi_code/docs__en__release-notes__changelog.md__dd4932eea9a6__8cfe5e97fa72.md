# MoonshotAI/kimi-code · docs/en/release-notes/changelog.md

> 当前有效引用快照. 完整原文由固定 Git Blob 保存, 当前活动输入不重复内联.

## 一眼看懂

| 字段 | 值 |
| --- | --- |
| 来源仓库 | [MoonshotAI/kimi-code](https://github.com/MoonshotAI/kimi-code) |
| 来源文件 | [docs/en/release-notes/changelog.md](https://github.com/MoonshotAI/kimi-code/blob/8cfe5e97fa720932a48b0f9eed3b013ff8e70935/docs/en/release-notes/changelog.md) |
| 来源版本 | `8cfe5e97fa720932a48b0f9eed3b013ff8e70935` |
| 来源目录 Tree | `6493c310c35f72e69f00e689b0a6b2eebfddc976` |
| 来源内容 Blob | `dd4932eea9a6dc0778366f232b06907f9a3b0838` |
| 摄取时间 | `2026-12-15T15:56:33.820503+00:00` |
| 归属层 | `complex-agent-systems` |
| 可信度 | `1.0` |
| 记忆实体 | `external_doc_moonshotai_kimi_code_docs_en_release_notes_changelog_md` |
| 快照模式 | `PINNED_EXTERNAL_REFERENCE` |
| 规范内容 SHA256 | `1b1eca46037d051a3f9498dcbe81ae787621863edc490b8780877f1768c6acf3` |
| 原文字节数 | `133194` |
| 原文行数 | `2130` |

## 本次变化

- 新增行数 `19`.
- 删除行数 `0`.
- 完整 Diff 字节数 `1237`.
- 来源变化不等于本仓执行验证或独立研究次数.

## 阅读导航

- Changelog
- 2.10.1 (2026-12-15)
- Polish
- Bug Fixes
- 2.10.0 (2026-12-10)
- Polish
- Bug Fixes
- 2.9.1 (2026-12-07)
- Bug Fixes
- 2.9.0 (2026-12-03)
- Features
- Bug Fixes
- 2.8.1 (2026-11-26)
- Bug Fixes
- 2.8.0 (2026-11-25)
- Polish
- Bug Fixes
- 2.7.3 (2026-11-24)
- Bug Fixes
- 2.7.2 (2026-11-20)
- Bug Fixes
- 2.7.1 (2026-11-20)
- Bug Fixes
- 2.7.0 (2026-11-19)

## 原文完整性与取回

- [按固定源提交读取完整原文](https://github.com/MoonshotAI/kimi-code/blob/8cfe5e97fa720932a48b0f9eed3b013ff8e70935/docs/en/release-notes/changelog.md).
- 原文由来源 Blob SHA 与规范内容 SHA256 共同识别.
- 被替换的完整活动快照先原样封存到只追加 Archive.
- Diff 过长时只展示有界预览, 预览不代表完整差异.

<details>
<summary>展开有界版本差异</summary>

```diff
--- previous

+++ dd4932eea9a6dc0778366f232b06907f9a3b0838

@@ -5,6 +5,25 @@

 # Changelog
 
 This page documents the changes in each Kimi Code CLI release.
+
+## 2.10.1 (2026-12-15)
+
+### Polish
+
+- Compact the context automatically after the current turn when `/compact` is sent during a reply.
+- Apply new or updated MCP server configurations automatically.
+- Support case-insensitive matching in `@` file completion, with exact matches shown first.
+- Preserve original image resolution when reading and pasting images.
+- Preserve the entire first user message during context compaction.
+- Support disabling specific skills in `config.toml`.
+
+### Bug Fixes
+
+- Fix context compaction failing repeatedly or triggering unexpectedly.
+- Fix background commands being interrupted by oversized output and background processes crashing unexpectedly after exit.
+- Fix certain MCP tools causing persistent session errors.
+- Fix styling on overly wide lines overflowing onto the next line in fullscreen mode.
+- Fix several known issues and make various refinements. See the [changelog on GitHub](https://github.com/MoonshotAI/kimi-code/blob/main/apps/kimi-code/CHANGELOG.md) for more technical entries.
 
 ## 2.10.0 (2026-12-10)
```

</details>
