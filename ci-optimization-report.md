# CI optimization report

## Checklist

- [x] Read repository guidance and inventory the existing workflow.
- [x] Add pull-request change detection and reduce runner overhead.
- [ ] Validate workflow syntax, gating, and the repository commands locally.
- [ ] Record estimated savings and any owner actions.

## Baseline

`.github/workflows/CI.yml` (`CI`) is the only workflow. It runs on `pull_request` with GitHub's default activity types (`opened`, `synchronize`, and `reopened`). It includes drafts. The repository has no `AGENTS.md`, separate CI documentation, local composite actions, or workflow shell scripts.

| Job | Runner | Verification | Estimated runner minutes |
| --- | --- | --- | --- |
| `lint-and-test (14.16.x, ubuntu-latest)` | `ubuntu-latest` | Frozen Yarn install, Hardhat clean and build, Solhint, ESLint, Prettier, the build within `yarn lint`, and the full Hardhat suite | 5–15 |
| `lint-and-test (15.x, ubuntu-latest)` | `ubuntu-latest` | Same verification under Node 15 | 5–15 |

Unauthenticated queries to the repository's Actions runs endpoint and the `CI.yml` runs endpoint both returned `total_count: 0`. The estimated total is 10–30 runner minutes per completed run, based on the two Yarn installs, Solidity compilation and type generation, lint, and the fork-backed Hardhat suite. Parallel matrix jobs each consume runner minutes. [Public Actions runs](https://api.github.com/repos/ubiquity/uad-contracts/actions/runs?per_page=30)

## Pull-request rules

`CI` keeps its existing pull-request triggers, including drafts, with no workflow-level path filter. Every triggered run starts the `changes` job, and a new run supersedes older work for the same pull request. The workflow was already pull-request-only, so it has no duplicate push runs, deployment or release jobs, or scheduled jobs.

`changes` compares the event's pull-request head with its merge base against the event's base SHA. It uses full history, NUL-delimited filenames and rename detection disabled so a move out of a verified area still triggers verification. A diff limited to `README.md`, `SECURITY.md`, or this report runs the existing Prettier command on Node 14.16.x within `changes`, because Prettier also covers Markdown. An empty diff needs only `changes`. Any other path or an unavailable comparison queues both verification jobs. That includes contracts, tests, deployment scripts and artifacts, task utilities, workflow files, the lockfile, toolchain files, and shared configuration.

| Example pull-request changes | `changes` | `lint-and-test (14.16.x, ubuntu-latest)` | `lint-and-test (15.x, ubuntu-latest)` |
| --- | --- | --- | --- |
| `README.md` only | Runs diff and Prettier | Skipped | Skipped |
| `contracts/Bonding.sol` only | Runs diff | Runs full verification | Runs full verification |
| `.github/workflows/CI.yml` only | Runs diff | Runs full verification | Runs full verification |

Hardhat accepts individual test files. The fork-based suites share deployment fixtures, generated types, and contracts. The repository has no affected-test map that accounts for those dependencies, so each code run uses the full suite. The two verification jobs share their steps and keep the existing matrix check names as explicit names. GitHub evaluates job conditions before expanding a matrix, so making the jobs explicit lets both names be reported when skipped. [GitHub Actions workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idif)

The pinned `actions/setup-node` restores Yarn's download cache keyed by `yarn.lock`. Every verifying job still installs from the lockfile, and both contract jobs build from a clean, shallow checkout. The Ubuntu runner supplies Yarn Classic. All jobs disable checkout credential persistence. Timeouts are 10 minutes for `changes` (which can do a cold install for docs) and 45 minutes for each contract job, with headroom above the estimated 5–15 minutes for fork-backed tests and RPC delays.
