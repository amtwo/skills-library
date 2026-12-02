---
name: wp-to-hugo-planning
description: Plan and start a WordPress-to-Hugo migration with a beta site, safe backups, a complete inventory, and owner-approved scope.
---

# Plan a WordPress-to-Hugo Migration

Use this skill to begin a migration and guide its planning and import milestones. The detailed operational guidance and reusable templates are in the plugin's `docs/` directory. From this skill's directory, read `../../docs/MIGRATION_PLAYBOOK.md`, `../../docs/SECURITY_AND_ACCESS.md`, and the target site's own instructions before making changes.

## Work with the site owner

1. Establish the owner's goals, comfort level, preferred pace, and the source and target repositories.
2. Agree on the beta hostname, source-site continuity, target theme approach, optional stats work, and who owns approvals.
3. Keep the existing WordPress site serving production throughout beta work. Do not change production DNS as part of planning or import.
4. Have the owner authenticate directly with providers. Never ask for passwords, recovery codes, tokens, cookies, or private keys in chat.
5. Inspect the machine before recommending setup. Explain only the tools the selected architecture needs, and let the owner choose installation pace.

## Establish the migration baseline

- Read repository instructions, contribution guidance, maintenance notes, and go-live requirements.
- Record branch, commit, dirty worktree state, build/runtime versions, active hosts, and deployment identity. Preserve existing changes and distinguish existing failures from regressions.
- Create a private project profile, content inventory, decision log, cleanup tracker, and living go-live checklist from the templates in `../../docs/templates/`.
- Count all posts and pages intended to remain on the new site. Record owner-approved exclusions and reasons; do not silently omit content.
- Keep filled inventories and source exports private. They can contain unpublished titles, URLs, personal data, or media paths.

## Plan and import

Follow Milestones 1 and 2 in `../../docs/MIGRATION_PLAYBOOK.md`:

- Establish a beta deployment and preview pipeline; verify the exact deployed commit and host. Treat previews as public unless access protection is tested.
- Obtain a safe working copy of the source backup. Preserve originals. Never upload raw backups, private media, or personal data to an AI service.
- Inventory content, media, routes, redirects, dates, publication states, taxonomies, comments, and plugin/theme behavior.
- Preserve valid public URLs and publication metadata. Keep drafts and private material out of production unless the owner directs otherwise.
- Record feature decisions and unresolved issues instead of dropping content or behavior silently.

Do not move to cleanup until the import is reconciled against its source and renders on beta. Then use the `migration-cleanup-and-polish` skill for the two content review passes. Use `wp-to-hugo-go-live` for production readiness and cutover.
