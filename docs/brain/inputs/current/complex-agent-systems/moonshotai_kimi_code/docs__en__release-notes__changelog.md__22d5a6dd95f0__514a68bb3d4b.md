# MoonshotAI/kimi-code · docs/en/release-notes/changelog.md

> 当前有效引用快照. 完整原文由固定 Git Blob 保存, 当前活动输入不重复内联.

## 一眼看懂

| 字段 | 值 |
| --- | --- |
| 来源仓库 | [MoonshotAI/kimi-code](https://github.com/MoonshotAI/kimi-code) |
| 来源文件 | [docs/en/release-notes/changelog.md](https://github.com/MoonshotAI/kimi-code/blob/514a68bb3d4b3916065f008af87512af2271f8a4/docs/en/release-notes/changelog.md) |
| 来源版本 | `514a68bb3d4b3916065f008af87512af2271f8a4` |
| 来源目录 Tree | `0b281b7d801f68885e2d5ac14488e4170bf300df` |
| 来源内容 Blob | `22d5a6dd95f047130155b0f769d36d734eee955b` |
| 摄取时间 | `2026-12-24T02:17:02.326196+00:00` |
| 归属层 | `complex-agent-systems` |
| 可信度 | `1.0` |
| 记忆实体 | `external_doc_moonshotai_kimi_code_docs_en_release_notes_changelog_md` |
| 快照模式 | `PINNED_EXTERNAL_REFERENCE` |
| 规范内容 SHA256 | `19360c6b1d4b520d9aad760f433b3c10fbe8840ecd84cbdd2ed38529f5cb9fb6` |
| 原文字节数 | `135311` |
| 原文行数 | `2160` |

## 本次变化

- 新增行数 `23`.
- 删除行数 `0`.
- 完整 Diff 字节数 `1995`.
- 来源变化不等于本仓执行验证或独立研究次数.

## 阅读导航

- Changelog
- 2.11.0 (2026-12-23)
- Polish
- Bug Fixes
- 2.10.2 (2026-12-21)
- Bug Fixes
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

## 原文完整性与取回

- [按固定源提交读取完整原文](https://github.com/MoonshotAI/kimi-code/blob/514a68bb3d4b3916065f008af87512af2271f8a4/docs/en/release-notes/changelog.md).
- 原文由来源 Blob SHA 与规范内容 SHA256 共同识别.
- 被替换的完整活动快照先原样封存到只追加 Archive.
- Diff 过长时只展示有界预览, 预览不代表完整差异.

<details>
<summary>展开有界版本差异</summary>

```diff
--- previous

+++ 22d5a6dd95f047130155b0f769d36d734eee955b

@@ -6,6 +6,29 @@

 
 This page documents the changes in each Kimi Code CLI release.
 
+## 2.11.0 (2026-12-23)
+
+### Polish
+
+- Polish subagent model configuration rules and interactions via the `/secondary-model` command
+- Add `--stdin` and `--file` flags to `kimi -p` to read prompts from stdin or a UTF-8 file
+- Support installing plugins from Git repository URLs or GitHub and GitLab monorepo subdirectories with `/plugins install`
+- Support receiving and inserting follow-up messages during a turn in `kimi acp`
+- Remove the default 10-minute timeout for background Bash tasks
+- Switch terminal theme automatically with terminal light/dark mode when `theme = auto` is set
+- Support running `/goal resume` during a turn or foreground `!` command to continue the goal once it finishes
+- Support `[model_overrides] stream = false` in `config.toml` for non-streaming model requests
+- Reduce memory usage from heavy streaming tool output in long sessions
+- Experimental: add Tool approval review, where a separate model reviews Bash and MCP tool calls in Ask When Needed and Never Ask modes
+- Experimental: enable New fullscreen renderer (Beta) in `/lab` for modal model and status panels and improved mouse interaction and image previews
+
+### Bug Fixes
+
+- Fix incomplete MCP tool pagination and duplicate tool calls after dropped responses or malformed results
+- Fix losing the latest instruction when reopening or forking a session compacted after an interrupted tool call
+- Fix empty error messages on non-JSON gateway error pages and auto-compact oversized images before retrying
+- Fix occasional crashes when exiting CLI right after a reply and pixel misalignment when pasting images with `Alt+V` on Windows
+- Make various refinements and fix known issues. See the full changelog on [GitHub](https://github.com/MoonshotAI/kimi-code/blob/main/apps/kimi-code/CHANGELOG.md)
 ## 2.10.2 (2026-12-21)
 
 ### Bug Fixes
```

</details>
