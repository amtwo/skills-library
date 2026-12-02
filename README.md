# Andy Mallon's skill library

A small catalog of reusable AI skills for Codex, Claude Code, and Cursor. It currently contains three plugins: prose writing, WordPress-to-Hugo migration, and SQL Server T-SQL code quality.

## Plugins and skills

### Prose Writing

- [Clear, Concise, Complete, and Correct](plugins/prose-writing/skills/clear-concise-technical-writing/SKILL.md) — a framework for useful technical writing that preserves necessary detail.

### WP to Hugo Migration

- [Planning](plugins/wp-to-hugo-migration/skills/wp-to-hugo-planning/SKILL.md) — plan the beta, backup, inventory, scope, and import.
- [Migration Cleanup and Polish](plugins/wp-to-hugo-migration/skills/migration-cleanup-and-polish/SKILL.md) — repair imported content, then convert suitable HTML to Markdown.
- [Go-Live](plugins/wp-to-hugo-migration/skills/wp-to-hugo-go-live/SKILL.md) — prepare, verify, and recover a production cutover.

The [migration kit documentation](plugins/wp-to-hugo-migration/docs/README.md) includes the longer playbook, templates, and optional inventory tool.

### SQL Server Code Quality

- [T-SQL Authoring](plugins/sql-server-code-quality/skills/tsql-authoring/SKILL.md) — write correct, safe, maintainable T-SQL for the target SQL Server version.
- [T-SQL Code Review](plugins/sql-server-code-quality/skills/tsql-code-review/SKILL.md) — review queries and database code for correctness, safety, performance, and maintainability.
- [T-SQL Upserts and MERGE](plugins/sql-server-code-quality/skills/tsql-upserts-and-merge/SKILL.md) — choose and verify safe insert-or-update patterns under concurrency.
- [T-SQL Date and Range Queries](plugins/sql-server-code-quality/skills/tsql-date-and-range-queries/SKILL.md) — handle date/time boundaries and conversions.
- [T-SQL Dynamic SQL Safety](plugins/sql-server-code-quality/skills/tsql-dynamic-sql-safety/SKILL.md) — parameterize values and protect dynamic identifiers.
- [T-SQL Join Cardinality](plugins/sql-server-code-quality/skills/tsql-join-cardinality/SKILL.md) — reason about row counts and avoid hiding join errors with `DISTINCT`.
- [T-SQL Read Isolation](plugins/sql-server-code-quality/skills/tsql-read-isolation/SKILL.md) — evaluate `NOLOCK`, dirty reads, and blocking tradeoffs.
- [T-SQL NULL Semantics](plugins/sql-server-code-quality/skills/tsql-null-semantics/SKILL.md) — reason about NULL values, three-valued logic, and NULL-sensitive comparisons.
- [T-SQL Counting](plugins/sql-server-code-quality/skills/tsql-counting/SKILL.md) — choose counting expressions that match the intended rows and NULL behavior.

The SQL Server plugin includes focused checklists and per-skill reading links crediting Aaron Bertrand and his *Bad Habits and Best Practices* series.

## Install in Codex

Add this repository as a plugin marketplace, then install **Prose Writing**, **WP to Hugo Migration**, or **SQL Server Code Quality** from the Plugins Directory. The Codex marketplace catalog is `.agents/plugins/marketplace.json`; its entries point to this GitHub repository.

For a hosted repository, add it with:

```sh
codex plugin marketplace add amtwo/skills-library
```

For local development, run `codex plugin marketplace add .` from the repository root.

## Install in Claude Code

Add the GitHub repository as a marketplace, then install a plugin:

```text
/plugin marketplace add amtwo/skills-library
/plugin install prose-writing@amtwo-skills
/plugin install wp-to-hugo-migration@amtwo-skills
/plugin install sql-server-code-quality@amtwo-skills
```

The Claude Code catalog is `.claude-plugin/marketplace.json`.

## Install in Cursor

Import this GitHub repository as a marketplace from Cursor's Customize page. Cursor reads `.cursor-plugin/marketplace.json` at the repository root and lists the Prose Writing, WP to Hugo Migration, and SQL Server Code Quality plugins.

## Add a skill

Create `skills/<skill-name>/SKILL.md` inside the appropriate plugin directory with YAML frontmatter containing a lowercase, hyphenated `name` and a concise `description`. Keep reusable supporting files inside that plugin and link to them from `SKILL.md`. Add the skill to this README. Keep tool-specific manifests in each plugin's `.codex-plugin/`, `.claude-plugin/`, and `.cursor-plugin/` directories, and update all marketplace catalogs when adding a plugin.

Before publishing changes, validate JSON syntax and skill frontmatter, then run `claude plugin validate .` when the Claude Code CLI is available. Check the Codex plugin from a local marketplace in the Codex Plugins Directory.

## Contributing and support

See [CONTRIBUTING.md](CONTRIBUTING.md) for skill and plugin conventions, validation steps, and pull request guidance. Read [SUPPORT.md](SUPPORT.md) for questions and bug reports, [SECURITY.md](SECURITY.md) for private vulnerability reporting, and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for participation expectations. User-facing changes are tracked in [CHANGELOG.md](CHANGELOG.md). This repository is distributed under the [BSD 3-Clause License](LICENSE).
