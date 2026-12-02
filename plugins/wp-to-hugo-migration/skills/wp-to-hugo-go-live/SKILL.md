---
name: wp-to-hugo-go-live
description: Prepare and verify a WordPress-to-Hugo production cutover using explicit owner approval, deployment evidence, route checks, and a recovery plan.
---

# WordPress-to-Hugo Go-Live

Use this skill when a migrated Hugo site is approaching production launch. From this skill's directory, read `../../docs/MIGRATION_PLAYBOOK.md` and keep `../../docs/templates/go-live-checklist.md` current. Follow the target repository's own operating instructions; they take precedence.

## Readiness

1. Confirm every in-scope content item has a recorded outcome from both cleanup passes. Resolve or document exceptions.
2. Review beta behavior across representative pages, feeds, search, forms, comments, images, redirects, accessibility, and mobile layouts.
3. Verify the latest production deployment's branch, exact commit, status, build command, output, and served runtime marker.
4. Test high-value legacy routes and their redirects on beta. Confirm drafts and future-dated posts are not exposed early.
5. Record current DNS, origin, TLS, proxy, redirect, and Pages settings in approved private storage. Confirm the owner can restore the prior site.
6. Identify remaining launch risks and get an explicit owner decision for each.

## Cutover

The site owner makes the go/no-go decision and chooses the cutover time. Do not change production DNS or routing before that approval.

When authorized, apply only the approved DNS and custom-domain changes. Keep mail-related DNS records unchanged. Record the change time, then verify DNS resolution, Pages hostname association, TLS, redirects, and representative legacy paths from an external client.

## Verify and recover

- Confirm production deployment ID, environment, branch, exact commit, and status.
- Read the served Hugo generator marker from the production hostname.
- Check the actual content returned by the homepage and key routes, feeds, redirects, comments, forms, search, and any stats service.
- Ask the owner to inspect the permanent site and record acceptance and any deferred work.
- If the artifact is faulty, roll back to the last known-good Pages deployment. If DNS, TLS, or origin routing is faulty, restore only the captured settings needed to return traffic to WordPress. Verify HTTPS and representative WordPress routes after recovery.

Record evidence, unresolved checks, and recovery outcomes in the checklist. A successful local build or deployment alone does not establish a healthy launch.
