# CI runners

How private repositories pick a runner for each job ([ADR-0021](adr/0021-route-ci-jobs-by-included-allowance-host-load-and-ubicloud.md)).
Public repositories are out of scope: standard GitHub-hosted runners are free there, so they stay on `ubuntu-latest`.

Concrete hosts, repositories and thresholds live with the host setup in the owner's private configuration, not here.

## Goals

In priority order:

1. Coding agents keep priority on the build hosts. CI uses a build host only while it has spare capacity.
2. The plan's included Actions compute is used every month, and GitHub overage is never paid.
3. Overflow goes to Ubicloud, not to the build hosts.
4. Self-hosted runners only where a job needs a specific machine.

## Runner classes

Every job belongs to exactly one **runner class**, which decides how its `runs-on` is written.

| Class | Runs on | `runs-on` | Typical jobs |
|---|---|---|---|
| `ci` | GitHub-hosted, a build host or Ubicloud, chosen by the runner router | `${{ fromJSON(vars.CI_RUNNER \|\| '"ubuntu-latest"') }}` | Lint, tests, builds, Docker builds, Playwright, path filters, changeset and time checks, deploys that only call cloud APIs |
| `host` | One named self-hosted runner | A label only that runner has | `docker compose up` on a server, jobs that need the tailnet, the LAN or host paths |
| `macos` | The Mac mini | `[self-hosted, macOS, ARM64]` plus a capability label | Xcode builds, Apple checks, iOS releases |
| `dependabot` | See [Dependabot](#dependabot) | Repository setting, not YAML | Dependabot update jobs |

Rules:

- A job is `ci` unless it needs a specific machine. A warm cache on a build host is not such a need; `actions/cache` replaces it.
- `host` jobs never use bare `[self-hosted, Linux]`, because that label set also matches the build hosts' CI runners.
- `ci` never resolves to a production host. Fork pull requests never run on self-hosted runners ([ADR-0015](adr/0015-use-manual-trusted-mac-mini-fallback-for-pr-validation.md) still holds for that boundary).

## Routing order for `ci`

1. **GitHub-hosted** (`ubuntu-latest`) while the month's Actions compute is below a threshold that leaves headroom under the included amount, because billing data lags and runs already in flight still count.
2. **Build host** (`["self-hosted","Linux","ci"]`) only while it is *spare*.
3. **Ubicloud** (`ubicloud-standard-2`) otherwise.

Using an idle build host before the included compute was considered and rejected.
The included compute expires monthly, so spending it first costs nothing, and a job admitted to an idle host keeps running when an agent starts minutes later.

| Runner | $/min | Notes |
|---|---|---|
| `ubuntu-latest` (private) | 0.006 | Draws from the included compute, then billed |
| `ubuntu-slim` (private) | 0.002 | 1 vCPU container without Docker, for tiny jobs |
| `ubicloud-standard-2` | 0.00125 | 2 vCPU, 8 GB, Germany; 1,250 free minutes a month |
| `ubicloud-standard-4` / `-8` | 0.0025 / 0.005 | Heavy end-to-end or Docker builds |
| Ubicloud premium | +60 % | On by default for new accounts; turn it off unless single-thread speed matters |
| Build hosts, Mac mini | 0 | Until GitHub's postponed self-hosted fee lands |

If GitHub revives the $0.002/min self-hosted fee, it also applies to Ubicloud, which registers as self-hosted.

## Mechanism

### Workflows

```yaml
jobs:
  test:
    runs-on: ${{ fromJSON(vars.CI_RUNNER || '"ubuntu-latest"') }}
```

- `CI_RUNNER` always holds JSON: a quoted string (`"ubuntu-latest"`) or an array (`["self-hosted","Linux","ci"]`). An unquoted value fails the run, so only the router writes it, after validating it.
- Reusable workflows take the raw string as an input and call `fromJSON(inputs.runs-on)` inside.
- A repository that needs bigger runners for some jobs adds `CI_RUNNER_LARGE`; tiny jobs may use `CI_RUNNER_SMALL` (`"ubuntu-slim"` while hosted). Add them only when a repository needs them.
- Steps that depend on the runner check `runner.name`, not the variable, because the variable can change while a job runs.
- No router job inside the workflow: a job on a hosted runner bills at least one minute per run.

### Labels on the build hosts

Build-host runners carry the pool label `ci` and the host name.
Labels match with AND, so `["self-hosted","Linux","ci","<host>"]` narrows the pool to one host when only that one is spare.

### Runner router

A script on a systemd timer, every two minutes, outside the runner user.
It reads two kinds of signals:

| Signal | Source |
|---|---|
| Actions compute this month | Billing usage summary API for the account, compute SKUs only. Needs a fine-grained token with "Plan: read", or a classic token with the `user` scope. |
| CPU pressure | `/proc/pressure/cpu`, `some avg60` |
| Memory | `MemAvailable` and `/proc/pressure/memory` |
| Load per core | `loadavg / nproc` |
| Active agent sessions | Agent scopes in the user manager, agent processes |
| Busy runners | `pgrep -c Runner.Worker` |

The number of worktrees is not a signal; most of them are idle.

Host state with hysteresis:

| State | Enter when |
|---|---|
| *tight* | Any limit exceeded: CPU pressure, free memory, load per core, active agents or busy runners |
| *spare* | All signals well below the limits for 10 minutes |
| in between | Keep the previous state |

```text
if compute < threshold and month not marked exhausted -> hosted
elif a build host is spare                            -> build host
else                                                  -> ubicloud
```

- Billing only grows within a month, so leaving `hosted` for budget reasons marks the month exhausted. A new month starts in `hosted`.
- At least 15 minutes between state changes.
- Writes `CI_RUNNER` only on change, to each private repository that opts in with the topic `ci-router`. A personal account has no account-level variables, so this is one API call per repository per change.
- A repository without the Ubicloud app never receives the Ubicloud value.
- `--dry-run` logs decisions and inputs without writing.

### Backstop

Set the Actions budget to $0 with "stop usage when budget limit is reached".
If the router is late or down, hosted jobs stop instead of being billed.

### Limits

- `runs-on` is evaluated when a job becomes ready. Queued and running jobs keep their runner, and jobs of one run can land in different places after a change.
- A job queued for the build-host pool waits up to 24 hours if the host fills up or dies after the change. Entering the build-host state only from *spare* and keeping few runners per host limit this.
- GitHub's cache and Ubicloud's cache are separate; the first runs after a change start cold.
- Job names do not change, so required checks keep matching.

## Capacity protection on build hosts

Routing decides where new jobs go; the host still has to protect agents from jobs it already accepted.

1. **Few runners per repository**, two at most. A personal account cannot share runners across repositories.
2. **A top-level `ci.slice`.** cgroup weights compete only among siblings, so the slice sits next to `user.slice` and `system.slice`, and every runner service gets `Slice=ci.slice`:

   ```ini
   [Slice]
   CPUWeight=20
   IOWeight=20
   MemoryHigh=<about a third of RAM>
   MemoryMax=<about half of RAM>
   TasksMax=4096
   ```

3. **The runner user's rootless Docker** runs containers in that user's slice, not in the runner service. It needs the same limits, or CI containers bypass the slice.
4. **Agents** keep the default weight of 100, so under contention they get about five times the CPU of CI. `MemoryHigh` makes CI reclaim memory first; `MemoryMax` makes the OOM killer pick CI.

## Dependabot

Dependabot update jobs ignore `CI_RUNNER`. They run on GitHub-hosted runners unless the repository setting "Dependabot version updates → Runner type" is set to **Labeled runner** (label `dependabot`).

1. Cut volume first: `rebase-strategy: disabled` where nightly [dependency maintenance](dependency-maintenance.md) merges updates, because every automatic rebase reruns the whole CI.
2. Then give one build-host runner per repository the extra label `dependabot` and switch the setting. The runner needs Linux x64 and Docker. There is no fallback: if the host is down, updates wait.

Ubicloud cannot take Dependabot jobs: it registers runners just in time, but the setting needs an existing labelled runner.

## Moving a job to `ci`

- [ ] No host state: no caches under `$HOME`, no named Docker volumes, no tools assumed installed. Use setup actions.
- [ ] No `sudo` on build hosts: `playwright install --with-deps` works only on GitHub-hosted and Ubicloud runners, so on a build host the OS packages must already be there.
- [ ] Docker is rootless on build hosts and rootful elsewhere; check bind-mount ownership and published ports.
- [ ] No tailnet on GitHub-hosted or Ubicloud runners. Anything that needs it is a `host` job.
- [ ] Caches through `actions/cache` or setup actions, on when not on a build host. Ubicloud's transparent cache serves them.
- [ ] Deploys that only call cloud APIs stay `ci` unless a target allowlists source IPs.
- [ ] `timeout-minutes` set; a cold Ubicloud run is slower than a warm build host.
- [ ] Job names unchanged.

## Organization or personal account

| Option | Cost per year | Included compute | Runners | Variables |
|---|---|---|---|---|
| Personal Pro | $48 | $18/month | Per repository | Per repository |
| Team organization, personal account on Free | $48 | Team's own allowance | Shared runner groups | Organization-level |
| Free organization | $0 | Free allowance | Shared | Organization-level, but private repositories lose branch protection and required checks |

Stay on the personal account: routing and the slice limits solve the capacity problem, and the savings come from Ubicloud, not from the plan.
Revisit when the self-hosted fee lands, or when per-repository runner registration becomes the bottleneck.

## Rollout

1. **Prerequisites:** Ubicloud app on the opted-in repositories, premium runners decided, Actions budget at $0, build-host runners with the `ci` label in `ci.slice`, a token for the router.
2. **One repository first:** set `CI_RUNNER` by hand, move its jobs to the classes above, run the router with `--dry-run` for a week, then let it write.
3. **Repositories with their own runner selection:** replace it with `CI_RUNNER`.
4. **The remaining private repositories**, following the checklist.
5. **Dependabot**, as above.

## Sources

- [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- [GitHub-hosted runners](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)
- [Contexts available in `runs-on`](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts)
- [Billing usage REST API](https://docs.github.com/en/rest/billing/usage)
- [Fine-grained token permissions](https://docs.github.com/en/rest/authentication/permissions-required-for-fine-grained-personal-access-tokens)
- [Dependabot on self-hosted runners](https://docs.github.com/en/code-security/dependabot/maintain-dependencies/managing-dependabot-on-self-hosted-runners)
- [Postponed self-hosted fee](https://github.blog/changelog/2025-12-16-coming-soon-simpler-pricing-and-a-better-experience-for-github-actions/)
- [Ubicloud runner types](https://www.ubicloud.com/docs/github-actions-integration/runner-types), [pricing](https://www.ubicloud.com/docs/about/pricing), [cache](https://www.ubicloud.com/docs/github-actions-integration/ubicloud-cache)
