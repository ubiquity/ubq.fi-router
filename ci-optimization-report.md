# CI optimization report

## Checklist

- [x] Read repository guidance, CI documentation and the active workflow. Record baseline timing.
- [x] Implement change detection and consolidate verification while retaining the main deployment.
- [x] Lint and parse the workflow. Run the change detector and local verification commands.
- [x] Record savings, check-name changes and owner actions.

If work restarts, read this checklist and `git log -5 --oneline` first.

## Baseline inventory

`CI` (`.github/workflows/ci.yml`) ran on every push to `main` and on pull requests targeting `main` with the default `opened`, `synchronize` and `reopened` activity types. It included draft pull requests. The README documents the router health dashboard's reliance on the latest `CI` push result on `main`.

| Job | Runner | What it verified or did | Median successful duration |
| --- | --- | --- | --- |
| `test` | `ubuntu-latest` | Checked out the code, set up Bun 1.2.17, installed with the frozen lockfile, type-checked and ran the full Bun suite | 10 s (17 jobs, 6–15 s) |
| `build` | `ubuntu-latest` | Waited for `test`, repeated checkout, Bun setup and installation, bundled the Worker, listed `dist/` and measured `dist/worker.js` | 9 s (17 jobs, 5–25 s) |
| `deploy` | `ubuntu-latest` | Ran on `main` pushes after `build`, verified Cloudflare authentication with `wrangler whoami` and deployed the Worker with Wrangler 4.20.3 and the push SHA | 14 s (3 jobs, 11–16 s) |

A successful pull-request run used approximately 19 runner-seconds. A successful push run used approximately 33 runner-seconds, based on the sum of the individual job medians. The sample is the latest 30 runs returned on December 7, 2026, with 24 pull-request runs and six push runs. Durations use the successful jobs' `started_at` and `completed_at` timestamps from their public jobs endpoints. [GitHub Actions run history](https://api.github.com/repos/ubiquity/ubq.fi-router/actions/runs?per_page=30)

The workflow calls package scripts in `package.json`. It uses no local composite action or shell script. `scripts/smoke.sh` is a manual development utility. There is no matrix, schedule, release job, tag run or feature-branch push run.

## Change detection and job behavior

- `changes` runs on each pull-request CI run targeting `main`, including drafts, and reports a check even for documentation-only changes. It uses a single-CPU GitHub-hosted `ubuntu-slim` runner with Git and Bash preinstalled. It checks out the PR history and compares the PR head with its merge base using the base and head SHAs from the event. [Ubuntu Slim runner image](https://github.com/actions/runner-images/blob/main/images/ubuntu-slim/ubuntu-slim-Readme.md)
- `test` skips only after the detector successfully reports that all changed paths are `README.md`, `docs/**/*.md` (including Markdown immediately inside `docs/`), or `ci-optimization-report.md`. Every other path triggers verification. That includes source, tests, workflows, local actions, the lockfile, toolchain versions, shared configuration and new inputs. Renames count as changes to both the old and the new path. An empty diff can skip verification. A failed comparison, missing result or failed detector leaves verification enabled.
- `test` runs the frozen install, type check, full Bun suite, bundle build and build-output checks in a single `ubuntu-latest` job. Bun 1.2.17 has no `bun test --changed` option, and the tests share the Worker entry point and use configuration such as `wrangler.toml`. The full suite runs whenever verification is needed.
- Every `main` push runs full verification and then `deploy` on `ubuntu-latest`, including for docs-only pushes. The deployed Worker exposes the push SHA in its revision header, and the repository has used `.github/deploy-trigger.txt` to request a redeploy. The verification result also feeds the dashboard through the `CI` push run.
- Concurrency cancels superseded runs of the same PR. The `main` group lets an active run finish, including its deployment. GitHub's default concurrency queue keeps one pending run, so a later push can replace an older pending run before it starts. [GitHub Actions concurrency](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency)
- The package cache stores Bun downloads by OS, architecture, Bun version and `bun.lock` hash. Each run still executes the frozen install and rebuilds the bundle. Verification and deploy use the checkout action's default one-commit depth. All checkouts disable Git credential persistence. The 3-minute detector, 5-minute verification and 10-minute deploy timeouts allow for runner, registry and Cloudflare delays above the short baseline durations.

| Change set | PR `changes` | PR `test` (type check, tests and build) | PR `deploy` | `main` push jobs |
| --- | --- | --- | --- | --- |
| `README.md` and `docs/sitemap.md` | Runs | Skipped | Skipped | `test`, then `deploy` |
| `src/health-dashboard/api.ts` | Runs | Runs | Skipped | `test`, then `deploy` |
| `.github/workflows/ci.yml` | Runs | Runs | Skipped | `test`, then `deploy` |

In all three `main` examples `changes` is skipped and `deploy` runs after successful verification.

## Validation

- `actionlint -color=false .github/workflows/ci.yml` using the checksum-verified official actionlint v1.7.12 Linux release exited 0 with no diagnostics. It covered the only workflow file, with ShellCheck available.
- PyYAML `BaseLoader` parsed the workflow. Assertions confirmed the push and PR triggers, the job list and a timeout on every job.
- The detector script was extracted from the workflow and executed against temporary Git histories. All 19 cases passed, including the three examples, nested Markdown, source and test changes, lockfile and configuration changes, renames in both directions, source deletion, a newline in a filename, divergent base history, an unchanged tree and an unavailable base SHA.
- In a clean checkout export using Bun 1.2.17, `bun install --frozen-lockfile --no-progress`, `bun run type-check`, `bun run test`, `bun run build`, `ls -la dist/` and `du -h dist/worker.js` passed. Bun reported 169 passing tests across six files, zero failures and a 29.71 KB Worker bundle. Verification also passed with a warmed Bun package cache and a fresh `node_modules`. The Cloudflare publication step was reviewed in the workflow and was outside the local verification run.

## Estimated savings and owner actions

- For a typical code PR with one successful CI run, estimate **0.07 runner-minutes** saved. For a docs-only PR, estimate **0.27 runner-minutes** saved. The calculation uses the historical 9-second `build` job and 19-second combined verification baseline, with provisional estimates of 3 seconds for `changes` and 2 seconds of net cache overhead per verification. The cache timing includes an assumed transfer cost for an archive that compressed to 55 MiB locally. Hosted timings are pending.
- At November 2026 volume, estimate **0.4 runner-minutes saved per month** before any savings from cancellation. Nine successful PR runs and four push runs reached the old build job. Eight PR runs started and failed verification, two failed before starting any job, and all ten PRs opened on `main` that month had code or configuration changes. The estimate is `13 × 9 − 17 × 3 − 21 × 2 = 24` runner-seconds saved. Months with more docs-only runs save more. Months with many early failures or a slower detector can use slightly more runner time. Standard GitHub-hosted runners on this public repository are free. [November Actions runs](https://api.github.com/repos/ubiquity/ubq.fi-router/actions/runs?per_page=100&created=2026-11-01..2026-11-30) · [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- If a branch protection rule or ruleset requires `build` (displayed under CI), replace that requirement with `test`, which now includes all build steps. This is the only check-name migration. Secret or other repository-setting changes are unnecessary.
