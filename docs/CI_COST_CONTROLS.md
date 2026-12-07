# CI cost controls across projects

This is my standing reference for keeping GitHub Actions, hosting automation and AI-assisted development inexpensive across existing and future projects.

**Baseline: bundle v7. Shared policy revision: December 5, 2026.**

Read the [shared all-agent policy](ALL-AGENTS-CI-COST-POLICY.md) for the full working agreement. Before changing a project, follow its current instructions and canonical CI runbook, along with later owner-approved updates and release gates.

## Controls to preserve

| Area | Working rule |
| --- | --- |
| Local validation and batching | Finish related edits and relevant local checks before meaningful pushes. Coordinate one integration owner. |
| Evidence reuse | Reuse valid results for the exact revision, environment and workflow context. Matching SHAs alone do not prove equivalent coverage. |
| Draft PRs | Keep expensive draft checks off where supported; retain useful cheap scope, contract, governance and security feedback. Validate the final candidate as required. |
| Change scope | Skip only with proof. Check rename sources and destinations. Unknown or incomplete scope falls back to validation. Keep repo-script checks relevant to docs changes. |
| Required checks and releases | Preserve required check names, security coverage, deployment, cleanup and release gates. Record deferred coverage accurately. |
| Cancellation | Cancel only safely superseded PR verification. Preserve main, deployments, manual runs, cleanup and distinct operational signals. Cancelled elapsed work still counts as consumed. |
| Profiling and storage | Keep profiling opt-in through `vars.CI_PROFILE == 'true'` where it exists. Use appropriate artifact retention and valid cache keys. |
| Other automation | Review schedules, dependency bots, preview/deploy builds and automatic AI reviews. Retain useful health, security, backup and drift signals. |
| Inactive projects | Avoid adding CI for uniformity. Keep passive forks disabled and archived projects archived; reassess before activation. The self-hosted runner pilot remains deferred. |
| Accounting | Separate Actions, hosting and AI-provider charges; separate estimates from measured savings and count shared changes once. |

A draft flag or branch name alone does not guarantee that a push is cheap. Read the actual event rules before pushing, marking ready or dispatching a workflow.

## How to review costs across projects

1. Refresh the owned-repository inventory when reviewing the fleet, including new projects and automation added since the previous snapshot.
2. Inspect workflow triggers and scope rules, required checks, schedules, dependency bots, preview/deploy builds, artifact retention and automatic AI reviews.
3. Check that supported drafts remain cheap, profiling stays opt-in, evidence is reused appropriately and distinct deployment or operational signals still finish.
4. Review GitHub Actions billed usage and storage separately from hosting/previews and AI-provider or token charges. Standard public hosted-runner execution may be free; other runner classes and services have separate billing.
5. Compare equivalent before/after windows and account for event mix, runner types, repository visibility and later interventions before attributing savings.

Use read-only usage and billing evidence for a cost review. Do not trigger CI or repeat completed administration just to acknowledge adoption.

## Measurement status

Cost-control changes have been delivered, but monetary and AI-token savings remain **unmeasured** in the December 6, 2026 rollout snapshot. A saved estimate or a skipped job is not newly executed coverage or verified money saved.

The repository assessment and the historical run-level usage audit have different scopes. Detailed inventories, per-project adoption receipts, billing evidence and contribution ledgers remain private supporting records. Companion filenames mentioned in the shared policy refer to those records, not public files in this repository.

## Agent adoption

Each agent working on a project should load that repository's actual instructions, normally `AGENTS.md`, and its canonical CI runbook, commonly `docs/ops/CI_COST_CONTROLS.md` or `docs/CI_COST_CONTROLS.md`.

Record the version, repo/ref, actual evidence and persistence scope when handing work between tools. A profile README is a reference point; it does not automatically install or enforce instructions in every repository, tool account or machine. Shared enforcement belongs in versioned project guidance and the applicable tool entry points.

## Policy identity

- Shared policy: [ALL-AGENTS-CI-COST-POLICY.md](ALL-AGENTS-CI-COST-POLICY.md)
- Prepared: December 5, 2026
- Original file size: 7,292 bytes
- SHA-256: `7d62aa11e21d9c41f0ee3c1ba9d87172ac0b811cfe20a209eb8f0a7f05839048`

The shared policy text is unchanged from its earlier v3 copy; v7 identifies the rollout bundle. Follow current project guidance and later owner-approved policy updates for live state.
