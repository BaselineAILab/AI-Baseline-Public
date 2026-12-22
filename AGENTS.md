# Agent instructions

## Task workspace lifecycle

Create native Git worktrees only under `<primary-checkout-parent>/worktrees/<repo>-<task>`.
Resolve that parent from the primary checkout, not the current task worktree; do not create
nested `worktrees/worktrees/`, loose sibling task folders, or persistent task checkouts in
`/tmp`. Reuse the same worktree and its own environment until the task is finished.

Cleanup is a required completion step after the task's PRs merge and its processes and
task-owned services stop. Preserve necessary evidence, check tracked, untracked, and ignored
files, then remove the exact task worktree with `git worktree remove` from outside it.
Remove task-owned scratch artifacts too. Never remove a primary checkout, another task's
workspace, or the shared `worktrees/` directory. If ownership, activity, or retained files
block safe removal, report the exact blocker and retained path instead of silently leaving it.

## Repository scope

This repository publishes public AI Baseline examples and packaged integration
artifacts. Keep changes inside this repository unless the user explicitly
authorizes another repository. Preserve unrelated work and never read or commit
credentials, local environment files, private data, or generated notebook output.

Packaged Claude assets are archived artifacts built from upstream product sources.
Do not hand-edit or rebuild them unless the task explicitly includes that artifact
update and its source change.

## Resilient contracts and operational decoupling

Verify semantic invariants rather than incidental representations. Protect security boundaries,
routing, schema semantics, and runtime contracts directly instead of hashing full manifests,
pod specs, engine-rendered DDL/schema text, or raw source strings. Routine operational changes
(resource tuning, benign sidecars, whitespace, comments, or declaration ordering) must not
invalidate verification, while real semantic or security drift must still fail closed.

- Separate target identity from credentials and ephemeral state: normalize endpoint/database
  identity without embedding secrets or unrelated query parameters so credential rotation does
  not break identity checks.
- Design internal credentials and tokens for zero-downtime rotation and node clock skew:
  support bounded overlap (`active` + optional `previous`) with atomic file reload rather than
  startup-only single-key locks, and allow bounded clock-skew leeway on short-lived internal
  tokens without extending token lifetimes.
- Avoid brittle format, provider, and patch pins: validate secrets and external configs with
  explicit allowlists and structural checks instead of vendor prefixes or single-provider
  assumptions; pin immutable digests for deployed workloads, but use compatible semver ranges
  for CLI/packaging tools rather than exact patch equality.
- Keep shared configuration objects bounded: do not store unbounded per-tenant state in
  fixed-size cluster config objects when an authoritative store exists, and avoid conditional
  legacy mounts that shadow rotated split secrets.
- Keep cloud-specific IAM, secret-store, and networking wiring behind explicit adapters so
  application and orchestration contracts work identically across deployment environments.

## Temporary implementation plans

Implementation plans are temporary working documents for unfinished changes, not permanent
documentation or a second backlog. Create one only when the change warrants it. Code, tests,
runbooks, and contributor guides must not depend on a plan.

Before completing work that used a plan:

1. Reconcile the plan with the implementation. Move lasting decisions, contracts, procedures,
   rollback guidance, and known limitations into the existing canonical documentation. Do not
   copy execution logs or superseded proposals into the guides.
2. Put remaining work in the issue tracker and distinguish completed validation from pending
   acceptance. Preserve useful evidence and an immutable Git link to the final committed plan
   in the owning issue or pull request before deleting it; commit any needed uncommitted history
   first.
3. Delete the completed plan and related temporary reviews or handoffs, preferably in the final
   implementation PR, or in a focused cleanup PR if implementation has already merged. Replace
   incoming links with canonical documentation or an explicitly historical commit link.

Keep a plan only while its work remains unfinished. Do not retain completed plans in place or
move them to an in-repository archive. Git and the linked issue or PR preserve execution history.

## Git workflow

Use a task-specific branch from the latest `origin/main` and open a pull request
into `main`. Never push or merge directly into `main`. Record the manual
validation appropriate to the changed public artifact, require one approving
review, resolve review conversations, and use squash merge.

An LLM agent may use the administrator PR-only exception to bypass the
approving-review requirement and squash-merge a pull request limited to a bug
fix and its directly related documentation. Complete all applicable validation,
resolve every review conversation, and record
"LLM bug-fix self-merge: <reason>" in the PR first. A bug fix restores documented
or previously working behavior. LLM agents must leave new features, behavior
expansions, mixed changes, and unclear classifications open for a human to merge.
The exception never permits a direct `main` push or bypassing failed validation.

## Pragmatic review triage

Independent code reviews (such as Codex passes) are valuable for catching genuine bugs,
security gaps, race conditions, and broken contracts—fix clear high-value bugs directly.
However, do not blindly implement every suggestion: before introducing extra state, tight
couplings, new abstractions, or complex defenses for rare or theoretical edge cases,
surface the finding and its trade-offs to the user and get confirmation first.
