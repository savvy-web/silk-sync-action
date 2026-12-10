---
"@savvy-web/silk-sync-action": patch
---

## Refactoring

The `pre` and `main` steps now read only `GITHUB_REPOSITORY_OWNER` from the runner context instead of decoding the whole `github` context, using `ActionEnvironment.pickGitHub` from `@effected/github-actions` 0.42. On a GitHub-hosted or self-hosted runner nothing changes, because every context variable is set.
