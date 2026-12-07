# CI optimization report

## Checklist

- [x] Read repository guidance and inventory the existing workflow.
- [ ] Add pull-request change detection and reduce runner overhead.
- [ ] Validate workflow syntax, gating, and the repository commands locally.
- [ ] Record estimated savings and any owner actions.

## Baseline

`.github/workflows/CI.yml` (`CI`) is the only workflow. It runs on `pull_request` with GitHub's default activity types (`opened`, `synchronize`, and `reopened`). It includes drafts. The repository has no `AGENTS.md`, separate CI documentation, local composite actions, or workflow shell scripts.

| Job | Runner | Verification | Estimated runner minutes |
| --- | --- | --- | --- |
| `lint-and-test (14.16.x, ubuntu-latest)` | `ubuntu-latest` | Frozen Yarn install, Hardhat clean and build, Solhint, ESLint, Prettier, the build within `yarn lint`, and the full Hardhat suite | 5–15 |
| `lint-and-test (15.x, ubuntu-latest)` | `ubuntu-latest` | Same verification under Node 15 | 5–15 |

Unauthenticated queries to the repository's Actions runs endpoint and the `CI.yml` runs endpoint both returned `total_count: 0`. The estimated total is 10–30 runner minutes per completed run, based on the two Yarn installs, Solidity compilation and type generation, lint, and the fork-backed Hardhat suite. Parallel matrix jobs each consume runner minutes. [Public Actions runs](https://api.github.com/repos/ubiquity/uad-contracts/actions/runs?per_page=30)
