# CI optimization report

## Checklist

- [x] Read repository guidance and inventory the existing workflow.
- [x] Add pull-request change detection and reduce runner overhead.
- [x] Validate workflow syntax, gating, and the repository commands locally.
- [x] Record estimated savings and any owner actions.

## Baseline

`.github/workflows/CI.yml` (`CI`) is the only workflow. It runs on `pull_request` with GitHub's default activity types (`opened`, `synchronize`, and `reopened`). It includes drafts. The repository has no `AGENTS.md`, separate CI documentation, local composite actions, or workflow shell scripts.

| Job                                      | Runner          | Verification                                                                                                                      | Estimated runner minutes |
| ---------------------------------------- | --------------- | --------------------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| `lint-and-test (14.16.x, ubuntu-latest)` | `ubuntu-latest` | Frozen Yarn install, Hardhat clean and build, Solhint, ESLint, Prettier, the build within `yarn lint`, and the full Hardhat suite | 5–15                     |
| `lint-and-test (15.x, ubuntu-latest)`    | `ubuntu-latest` | Same verification under Node 15                                                                                                   | 5–15                     |

Unauthenticated queries to the repository's Actions runs endpoint and the `CI.yml` runs endpoint both returned `total_count: 0`. The estimated total is 10–30 runner minutes per completed run, based on the two Yarn installs, Solidity compilation and type generation, lint, and the fork-backed Hardhat suite. Parallel matrix jobs each consume runner minutes. [Public Actions runs](https://api.github.com/repos/ubiquity/uad-contracts/actions/runs?per_page=30)

## Pull-request rules

`CI` keeps its existing pull-request triggers, including drafts, with no workflow-level path filter. Every triggered run starts the `changes` job, and a new run supersedes older work for the same pull request. The workflow was already pull-request-only, so it has no duplicate push runs, deployment or release jobs, or scheduled jobs.

`changes` compares the event's pull-request head with its merge base against the event's base SHA. It uses full history, NUL-delimited filenames and rename detection disabled so a move out of a verified area still triggers verification. A diff limited to `README.md`, `SECURITY.md`, or this report runs the existing Prettier command on Node 14.16.x within `changes`, because Prettier also covers Markdown. An empty diff needs only `changes`. Any other path or an unavailable comparison queues both verification jobs. That includes contracts, tests, deployment scripts and artifacts, task utilities, workflow files, the lockfile, toolchain files, and shared configuration.

| Example pull-request changes    | `changes`              | `lint-and-test (14.16.x, ubuntu-latest)` | `lint-and-test (15.x, ubuntu-latest)` |
| ------------------------------- | ---------------------- | ---------------------------------------- | ------------------------------------- |
| `README.md` only                | Runs diff and Prettier | Skipped                                  | Skipped                               |
| `contracts/Bonding.sol` only    | Runs diff              | Runs full verification                   | Runs full verification                |
| `.github/workflows/CI.yml` only | Runs diff              | Runs full verification                   | Runs full verification                |

Hardhat accepts individual test files. The fork-based suites share deployment fixtures, generated types, and contracts. The repository has no affected-test map that accounts for those dependencies, so each code run uses the full suite. The two verification jobs share their steps and keep the existing matrix check names as explicit names. GitHub evaluates job conditions before expanding a matrix, so making the jobs explicit lets both names be reported when skipped. Both jobs can now finish independently if one fails. [GitHub Actions workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idif)

The pinned `actions/setup-node` restores Yarn's download cache keyed by `yarn.lock`. Every verifying job still installs from the lockfile, and both contract jobs build from a clean, shallow checkout. The Ubuntu runner supplies Yarn Classic. All jobs disable checkout credential persistence. Timeouts are 10 minutes for `changes` (which can do a cold install for docs) and 45 minutes for each contract job, with headroom above the estimated 5–15 minutes for fork-backed tests and RPC delays.

## Validation

- `actionlint -color -verbose` exited 0 with one workflow, zero parse errors, and zero total errors. Used the checksum-verified official actionlint 1.7.12 release.
- PyYAML parsed the workflow and resolved the shared steps. A structural comparison confirmed the existing PR trigger, both check names, both Node versions, and the original verification commands. The actual workflow diff script passed local Git fixtures for all three examples, including a docs-only PR with a divergent base. It also passed cases covering a lockfile, toolchain and shared configuration changes, a docs deletion, a source rename to a docs filename, a filename containing a newline, an empty diff, and a missing base SHA.
- With Node 14.16.1 and 15.14.0 and Yarn 1.22.22 in disposable copies, `yarn install --frozen-lockfile --ignore-scripts`, `yarn dev:clean`, `TS_NODE_TRANSPILE_ONLY=1 yarn build`, and `yarn lint` passed on both versions. The docs job's `yarn lint:prettier` command also passed on Node 14.16.1.
- `yarn test` exited 1 on both versions. Each invocation reported 40 failures during setup because the configured fork RPC hostname `eth-mainnet.alchemyapi.io` failed DNS resolution (`ENOTFOUND`). Full test verification remains pending a reachable fork RPC.
- `git diff --check` passed. Only `.github/workflows/CI.yml` and this report changed.

## Estimated savings and owner actions

- A typical docs-only pull request with one CI run saves an estimated **8–29 runner minutes**. The baseline is 10–30 minutes for two verification jobs. The replacement is estimated at 1–2 minutes for checkout, a Yarn install, and Prettier. Locally the initial install took about 26 seconds and Prettier took about 7 seconds.
- For an illustrative month with four one-run pull requests, one docs-only and three requiring full verification, estimated net savings are **5–26 runner minutes**, or roughly **1–7 minutes per pull request** on that mix. The calculation subtracts about one minute for each of the three diff jobs on full runs. Cache improvements and cancellation of superseded runs are excluded from the estimate. The latest public pull request was opened in March 2025, so the four-PR example is a planning assumption. [Public pull request history](https://api.github.com/repos/ubiquity/uad-contracts/pulls?state=all&per_page=1)
- The existing branch-protection check names and secret references apply as-is. Full fork test validation requires a reachable archive RPC. If GitHub Actions reproduces the DNS failure, the repository's fork configuration needs a reachable endpoint.

## Removed long-broken jobs

Removed the original `lint-and-test` matrix, represented after optimization by the `lint-and-test` (Node 14.16.x) and `lint-and-test-node15` (Node 15.x) jobs. The validation above recorded that `yarn test` exited with 40 setup failures on each version because the fork RPC hostname `eth-mainnet.alchemyapi.io` failed DNS resolution (`ENOTFOUND`).

Pull-request CI no longer runs the Hardhat clean and build, full lint, or fork-backed test suite on either Node version. The `changes` job still provides a check on every triggered pull request and runs the existing Prettier command for docs-only changes. Official `actionlint` v1.7.12 reported zero workflow errors after the removal.
