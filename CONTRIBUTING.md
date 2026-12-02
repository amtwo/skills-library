# Contributing

Thanks for helping improve this skills marketplace. Contributions should make a skill more useful, accurate, safe, or easier to install and maintain across Codex, Claude Code, and Cursor.

## Before you start

- Search existing skills, issues, and documentation to avoid duplicating work.
- For a substantial change, open an issue first to discuss the intended behavior and scope.
- Do not include credentials, private exports, unpublished customer content, or personal data in skills, examples, issues, or pull requests.
- Keep changes focused and preserve existing behavior unless the change explicitly updates it.

## Add or update a skill

1. Put the skill under the relevant plugin's `skills/<skill-name>/` directory.
2. Name the directory and the YAML frontmatter `name` with the same lowercase, hyphenated identifier. Include a concise, accurate `description`.
3. Keep instructions portable across supported tools unless a behavior is genuinely tool-specific. Keep reusable reference files beside the skill and link to them from `SKILL.md`.
4. Prefer concrete triggers, steps, constraints, and expected outcomes. Remove stale or speculative instructions.
5. Update the root README and plugin documentation when the catalog or usage changes.
6. When a skill is informed by another author's material, credit the author and source collection, then link the specific related works in that skill's references. Write original guidance; do not copy article prose or substantial code samples.

## Add or update a plugin

Each plugin needs matching names in its Codex, Claude Code, and Cursor manifests. Add it to all three marketplace catalogs:

- `.codex-plugin/plugin.json` for Codex, with its `skills` path and listing metadata.
- `.claude-plugin/plugin.json` for Claude Code.
- `.cursor-plugin/plugin.json` for Cursor.
- `.agents/plugins/marketplace.json` for the Codex marketplace.
- `.claude-plugin/marketplace.json` for the Claude Code marketplace.
- `.cursor-plugin/marketplace.json` for the Cursor marketplace.

Keep skills and required supporting files inside the plugin directory so it can be installed independently. Update the install instructions and plugin/skill list in `README.md`.

## Validate changes

From the repository root:

1. Parse every changed JSON manifest and marketplace catalog.
2. Check skill frontmatter, names, descriptions, and referenced files.
3. Check relative Markdown links and run `git diff --check`.
4. If installed, run `claude plugin validate .` for the Claude marketplace. For a plugin-specific check, run `claude plugin validate <plugin-directory>`.
5. For Codex, add the repository as a local marketplace and inspect/install the changed plugin in the Plugins Directory when available.
6. For Cursor, validate the Cursor plugin and marketplace JSON, then import the repository marketplace in Cursor when available.

Report checks that could not be run and why. Do not claim a marketplace install was validated based only on valid JSON.

## Pull requests

- Use a focused branch and pull request with a clear title and summary.
- Explain the user-facing change, affected plugins/skills, and any compatibility implications.
- Include validation performed and limitations.
- Keep the PR open as a draft while work or review is incomplete; mark it ready when it is ready for maintainer review.
- Do not publish a release or merge your own PR unless a maintainer has authorized it.

By contributing, you agree that your contributions are provided under the repository's BSD 3-Clause License.
