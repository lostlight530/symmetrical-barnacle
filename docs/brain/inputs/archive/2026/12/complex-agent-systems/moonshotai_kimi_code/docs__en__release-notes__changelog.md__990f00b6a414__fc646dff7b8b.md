# MoonshotAI/kimi-code · docs/en/release-notes/changelog.md

> 当前有效引用快照. 完整原文由固定 Git Blob 保存, 当前活动输入不重复内联.

## 一眼看懂

| 字段 | 值 |
| --- | --- |
| 来源仓库 | [MoonshotAI/kimi-code](https://github.com/MoonshotAI/kimi-code) |
| 来源文件 | [docs/en/release-notes/changelog.md](https://github.com/MoonshotAI/kimi-code/blob/fc646dff7b8b6cedcb88584ea57d421268eab165/docs/en/release-notes/changelog.md) |
| 来源版本 | `fc646dff7b8b6cedcb88584ea57d421268eab165` |
| 来源目录 Tree | `b801a33da9208f92f5debc9e5975b5b187a7d71e` |
| 来源内容 Blob | `990f00b6a4142a385d3992d299a60791c5e11969` |
| 摄取时间 | `2026-12-11T11:25:21.019991+00:00` |
| 归属层 | `complex-agent-systems` |
| 可信度 | `1.0` |
| 记忆实体 | `external_doc_moonshotai_kimi_code_docs_en_release_notes_changelog_md` |
| 快照模式 | `PINNED_EXTERNAL_REFERENCE` |
| 规范内容 SHA256 | `8be3db1d837e37e1819398a5ea98583c2d78f3911686cef5a79af43997f19f10` |
| 原文字节数 | `132160` |
| 原文行数 | `2111` |

## 本次变化

- 新增行数 `19`.
- 删除行数 `0`.
- 完整 Diff 字节数 `1480`.
- 来源变化不等于本仓执行验证或独立研究次数.

## 阅读导航

- Changelog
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
- Features
- Bug Fixes
- 2.6.3 (2026-11-17)

## 原文完整性与取回

- [按固定源提交读取完整原文](https://github.com/MoonshotAI/kimi-code/blob/fc646dff7b8b6cedcb88584ea57d421268eab165/docs/en/release-notes/changelog.md).
- 原文由来源 Blob SHA 与规范内容 SHA256 共同识别.
- 被替换的完整活动快照先原样封存到只追加 Archive.
- Diff 过长时只展示有界预览, 预览不代表完整差异.

<details>
<summary>展开有界版本差异</summary>

```diff
--- previous

+++ 990f00b6a4142a385d3992d299a60791c5e11969

@@ -5,6 +5,25 @@

 # Changelog
 
 This page documents the changes in each Kimi Code CLI release.
+
+## 2.10.0 (2026-12-10)
+
+### Polish
+
+- Experimental: batch-schedule Tower subagents via scripts to reduce token usage.
+- Improve execution ordering for parallel tool calls.
+- Apply changes to `hooks` in `config.toml` automatically without manual reloading.
+- Make agent responses more direct, with fewer unnecessary disclaimers and redundant explanations.
+- Remove global full-text search (`/api/v1/search` and its configuration options are no longer available).
+
+### Bug Fixes
+
+- Fix MCP servers and background command processes remaining running after exiting the CLI.
+- Fix tasks still running when stopped immediately after approving a command or sending a message.
+- Fix valid `config.toml` configurations causing errors during sign-in, sign-out, or workspace switching, and other service configurations being removed on sign-out.
+- Fix occasional failures when compacting long conversations and when resuming older sessions with images, videos, or audio.
+- Fix multiple Windows compatibility issues across sign-in, path completion, `worktree` cleanup, and status line commands.
+- Fix several known issues and make various refinements. See the [changelog on GitHub](https://github.com/MoonshotAI/kimi-code/blob/main/apps/kimi-code/CHANGELOG.md) for more technical entries.
 
 ## 2.9.1 (2026-12-07)
```

</details>
