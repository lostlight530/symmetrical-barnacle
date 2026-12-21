# MoonshotAI/kimi-code · docs/en/guides/migration.md

> 当前有效快照. 中文说明只使用英文句号. 外部原文保持来源原貌.

## 一眼看懂

| 字段 | 值 |
| --- | --- |
| 来源仓库 | [MoonshotAI/kimi-code](https://github.com/MoonshotAI/kimi-code) |
| 来源文件 | [docs/en/guides/migration.md](https://github.com/MoonshotAI/kimi-code/blob/9d2c7eaff94cf2a22d519b87e862a2412cb59c0e/docs/en/guides/migration.md) |
| 来源版本 | `9d2c7eaff94cf2a22d519b87e862a2412cb59c0e` |
| 来源目录 Tree | `3df42e0b250dd2ad99d40c55990140c562d7a8c4` |
| 来源内容 Blob | `dcf7beb2ebd09df59ebcbb3c4f88485ad4c6ef49` |
| 摄取时间 | `2026-12-21T00:56:46.453239+00:00` |
| 归属层 | `complex-agent-systems` |
| 可信度 | `1.0` |
| 记忆实体 | `external_doc_moonshotai_kimi_code_docs_en_guides_migration_md` |

## 本次变化

- 新增行数 `2`.
- 删除行数 `2`.
- 内容哈希变化时才生成新快照.

## 阅读导航

- Migrating from kimi-cli
- What's new
- How to migrate
- What happens during migration

<details>
<summary>展开完整外部原文</summary>

# Migrating from kimi-cli

::: info
Kimi Code CLI has gone through a major version upgrade — moving from Python/uv to Node.js, bringing a simpler install experience, faster startup, and a redesigned terminal UI. The legacy version will gradually be phased out, so we recommend upgrading as soon as possible.
:::

If you are migrating from the legacy version, follow the steps below — a single command migrates your config, MCP servers, and session history to the new version.

## What's new

- **No more Python / uv**: Rebuilt on Node.js — no Python environment needed, simpler to install
- **Native binary, works out of the box**: Faster startup, lighter footprint
- **Redesigned terminal UI**: Smoother, more responsive experience
- **Full data migration**: Config, MCP servers, and session history all carry over seamlessly

## How to migrate

If `kimi --version` still shows the Python version after installing with npm, [repair the npm command](./getting-started.md#check-the-npm-command) first. Switching launchers leaves your configuration and sessions in place. There are two ways to migrate the data.

The **first time you run `kimi`** after installing kimi-code, it automatically checks whether kimi-cli data exists under `~/.kimi/`. If it finds any, a migration prompt appears, and you can choose to migrate now, do it later, or never be asked again.

You can also **run it manually at any time**:

```sh
kimi migrate
```

You can choose whether to migrate chat sessions as well. If you don't need the history yet, pick **Config only**; otherwise pick **Config + N sessions** to bring everything across in one go. A summary is printed at the end.

## What happens during migration

**What gets migrated**: configuration (`config.toml`), MCP server configuration, input history, and whichever chat sessions you chose to migrate.

**What does not get migrated**: OAuth login credentials and MCP service authorizations are not copied, so you will need to run `/login` again and re-authorize MCP servers after migrating. Legacy [`[experimental]`](../configuration/config-files.md#experimental) flags in `config.toml` and kimi-cli plugins are also not migrated; configure current experimental features in `~/.kimi-code/config.toml` or with `/lab` after migrating.

::: tip
Migration **never modifies or deletes** any of the old data under `~/.kimi/`. Keeping the launcher does not restore features disabled in the retired Python CLI. Migration can also be run repeatedly — sessions that have already been migrated are not imported again.
:::

After migration, sessions imported from kimi-cli are tagged with `[imported]` in the session picker so you can tell them apart from new ones.

</details>

<details>
<summary>展开完整版本差异</summary>

```diff
--- previous

+++ dcf7beb2ebd09df59ebcbb3c4f88485ad4c6ef49

@@ -15,7 +15,7 @@

 
 ## How to migrate
 
-There are two ways to migrate.
+If `kimi --version` still shows the Python version after installing with npm, [repair the npm command](./getting-started.md#check-the-npm-command) first. Switching launchers leaves your configuration and sessions in place. There are two ways to migrate the data.
 
 The **first time you run `kimi`** after installing kimi-code, it automatically checks whether kimi-cli data exists under `~/.kimi/`. If it finds any, a migration prompt appears, and you can choose to migrate now, do it later, or never be asked again.
 
@@ -34,7 +34,7 @@

 **What does not get migrated**: OAuth login credentials and MCP service authorizations are not copied, so you will need to run `/login` again and re-authorize MCP servers after migrating. Legacy [`[experimental]`](../configuration/config-files.md#experimental) flags in `config.toml` and kimi-cli plugins are also not migrated; configure current experimental features in `~/.kimi-code/config.toml` or with `/lab` after migrating.
 
 ::: tip
-Migration **never modifies or deletes** any of the old data under `~/.kimi/`. kimi-cli keeps working as before, and the two do not interfere with each other. Migration can also be run repeatedly — sessions that have already been migrated are not imported again.
+Migration **never modifies or deletes** any of the old data under `~/.kimi/`. Keeping the launcher does not restore features disabled in the retired Python CLI. Migration can also be run repeatedly — sessions that have already been migrated are not imported again.
 :::
 
 After migration, sessions imported from kimi-cli are tagged with `[imported]` in the session picker so you can tell them apart from new ones.
```

</details>
