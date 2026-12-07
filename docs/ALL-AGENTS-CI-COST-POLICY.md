# Shared CI cost policy for all K-owned projects

Prepared December 5, 2026. Applies to Codex, Claude Code, Grok, Cursor, GitHub
Copilot, other agents and human automation working on K's projects, including
future repositories. K requested this scope; this file is a portable handoff,
not evidence that it has already been installed or enforced in every repo.

## Use one durable policy

Keep the adopted policy in each project's versioned guidance, normally
`AGENTS.md` with an accompanying `docs/ops/CI_COST_CONTROLS.md`. Point
`CLAUDE.md`, `.cursor/rules/`, Copilot instructions and other agent entry points
to that same document where those files are actually used. Preserve existing
guidance and update integrity manifests when required. Do not create competing
policy copies or rely on an individual agent's private memory. A GitHub profile
README or a personal `.github` repo does not automatically enforce this in
every owned repository.

Suggested guidance insertion, after adapting the path:

> Follow `docs/ops/CI_COST_CONTROLS.md` for local validation, draft CI, safe
> scoping, batching and paid automation. This applies to every agent working in
> this repository. Read the current workflow and release rules before pushing.
> Record the exact candidate and actual checks in the shared rollout ledger.

## Working rules

1. **Inspect before changing.** Read project instructions, workflow triggers,
   required checks, release/deploy gates and existing in-flight work. One
   integration owner coordinates a repo's batch. Reuse valid evidence from
   other agents on the same revision and environment instead of rerunning it.
2. **Validate locally and batch meaningful updates.** Finish related edits and
   relevant local checks before a push. Start with a draft PR where the repo
   supports cheap drafts. Check its actual event paths: a branch name or draft
   flag alone does not guarantee that CI, previews or AI reviews are free.
   Do not mark ready, dispatch a workflow or repeatedly push just to obtain a
   status update. Preserve K's existing release and ready-for-review gates.
3. **Keep expensive draft checks off where appropriate.** Keep essential cheap
   scope, repo-script, contract, governance and security checks. Run the
   required application suites for the final ready candidate and new relevant
   revisions. Persistent force-full settings must not silently defeat a draft
   guard. Document intentional per-run manual overrides and their cost.
4. **Skip only with proof.** Adapt docs/path scoping to each repo's consumers;
   docs can build a website or supply executable/configuration inputs. Do not
   copy Dugout's `docs/**` rule everywhere. Unknown or mixed paths, malformed
   paths, missing/truncated API data, moving snapshots and uncertain equivalence
   fall back to full CI. Inspect both sides of renames. Preserve relevant
   repo-script/contract checks on docs-only changes.
5. **Preserve required check names and enforcement.** Keep check contexts,
   aggregates, merge-queue events, security and release gates valid. A proven
   intentional no-op can satisfy a scope path; report it as deferred coverage.
   Missing, cancelled or failed required dependencies must not become fake
   success. Matching head SHAs alone do not prove two workflow contexts or
   merge trees equivalent.
6. **Cancel safely and remove proven duplication.** Scope concurrency to the
   workflow and PR/ref. Preserve production deployments, cleanup and other
   operations that must finish. Cache dependencies using valid lockfile and
   runtime keys. Consolidate unnecessary installs, duplicate test invocations
   and compatible dependency updates without losing distinct coverage or
   delaying urgent security fixes. Cancellation does not refund elapsed time.
7. **Keep profiling opt-in.** If resource profiling exists, start, finish and
   profile uploads require `vars.CI_PROFILE == 'true'`, off by default. Keep
   cleanup and useful workload diagnostics independent. Add a profiler only
   for a bounded investigation, not to standardize inactive projects. Retain
   useful artifacts for an appropriate short period; preserve release evidence.
8. **Account for all automation.** Inspect scheduled workflows, dependency
   bots, deploy/preview builds and automatic AI reviews. Retain useful health,
   security, drift, backup and release signals. Record Actions, hosting and
   model-provider spend separately. Standard public hosted-runner execution may
   be free; larger runners, storage and other services have separate billing.
9. **Leave inactive projects inexpensive.** Do not add CI to a project without
   active workflows just for uniformity, enable passive forks, unarchive repos
   or initialize probes for this rollout. K already requested Actions disabled
   on the five passive forks: complete and read back that authorized setting
   using available admin access; otherwise mark it blocked, not done. Pages,
   Dependabot and other providers require separate assessment. Keep Dugout's
   self-hosted pilot deferred on its existing unmerged branch.
10. **Report facts and carry the policy forward.** Record repo, owner, adopted
    policy version, branch/PR/SHA, local results, actual hosted coverage and
    remaining work in the shared matrix. Count shared implementations once.
    Label estimated minutes and savings; require comparable after-period data
    for measured savings and billing evidence for money saved. Add every new
    owned repo to the inventory and perform this assessment at project setup.

## Adoption and verification

For each active project, make a repo-specific draft batch that combines useful
controls with the shared guidance. Use its existing local workflow/contract
checks and add meaningful regressions for any scope or event logic introduced.
Compare required check names before and after. Record draft, ready, subsequent
push, protected-branch push, manual, schedule and merge-queue behavior where
those events exist. Run hosted validation for the candidate when it is needed;
do not trigger another run merely to confirm a report. Deploy/merge under the
project's current authorized process.

Adoption is complete only when the control changes and agent entry points are
on the branch agents actually use, appropriate local/hosted checks have passed,
and repository/provider settings have been read back where needed. An assessed
no-change project is complete for its current state but must be reassessed
before adding automation. Private agent memories and local copies of this
handoff do not establish fleet-wide enforcement.

Use reusable workflow components or a template only where the project fits.
Pin dependencies appropriately and retain small per-repo adapters for check
names, paths, platforms and releases. The common behavior is the standard;
identical YAML across unrelated projects is not a completion criterion.

## Current evidence and work register

Use `all-repository-coverage.md` and `repo-adoption-matrix.csv` for the 25-repo
snapshot and remaining owners/actions. Use `combined-report.md` and its
33-row contribution ledger for historical work, PRs, stories and attribution.
This policy adds an operating standard; it creates no extra implementation PR
or monetary-savings claim.
