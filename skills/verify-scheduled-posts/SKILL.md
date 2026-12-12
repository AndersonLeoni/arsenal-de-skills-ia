---
name: verify-scheduled-posts
description: "Confirm a scheduled social post actually went live before reporting it as published, and recover without duplicating."
---
# Verify Scheduled Posts

Use whenever a post, reel, carousel or story is scheduled for later instead of published immediately.

## Rules
1. An accepted schedule request means "scheduled", never "published".
2. After the scheduled time, read the account's recent posts back and confirm the live post matches the approved media, order, caption and account.
3. Report three states distinctly: **scheduled** (accepted, not yet live), **live** (confirmed by reading it back, with the link), **missing** (time passed, no matching live post).
4. Set a check for just after the scheduled time when the work is delegated, so verification happens even with no conversation open.
5. If missing: check recent posts and scheduled content before reposting, warn about duplicate risk, repost manually only after the missing state is confirmed, then read the new post back and return its live link.
6. Name the failure plainly: what was checked and what was done next.
