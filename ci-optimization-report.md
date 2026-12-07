# CI optimization report

## Checklist

- [x] Read repository guidance, CI documentation and the active workflow. Record baseline timing.
- [x] Implement change detection and consolidate verification while retaining the main deployment.
- [ ] Lint and parse the workflow. Run the change detector and local verification commands.
- [ ] Record savings, check-name changes and owner actions.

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
