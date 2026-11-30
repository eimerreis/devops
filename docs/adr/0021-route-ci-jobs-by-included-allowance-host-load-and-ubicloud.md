# Route CI jobs by included allowance, host load and Ubicloud

Status: Accepted, 2026-11-30. Supersedes the manual runner switch of ADR-0015; its trust boundary stays.

ADR-0015 chose a manual switch to the Mac mini when the included Actions allowance runs out, and no automatic billing router.
In practice the allowance runs out every month, overage was billed before anyone switched, and the Linux build hosts that took over CI also run coding agents, which CI bursts now starve.

Private repositories now write `runs-on` for portable jobs from one repository variable, `CI_RUNNER`.
A runner router on a timer sets it: GitHub-hosted while the month's compute is below a threshold, a build host only while it is spare, Ubicloud otherwise.
Jobs that need a specific machine keep fixed labels. Build hosts put their runners in a low-weight cgroup slice so agents keep priority for jobs already admitted.
See [CI runners](../ci-runners.md).

## Consequences

- An Actions budget of $0 stops hosted jobs if the router lags, instead of billing them.
- Ubicloud costs about a fifth of GitHub's per-minute rate and becomes the paid overflow.
- A change of the variable affects only jobs that become ready afterwards; a job queued for a build host that then fills up waits.
- The router holds a token that writes repository variables and reads the account's billing data.
- Fork pull requests and production hosts stay off routed runners, as ADR-0015 requires.
