# template-repository
Template GitHub repository

## Security gate

`.github/workflows/security.yml` calls the lunarops security gate in `lunarops/ci-platform`. It works only in private repos created from this template. This template is public, and a public repo cannot call a workflow in a private one, so here the file has a manual trigger only.

In a new repo created from this template, do this first:

1. **Edit** `.github/workflows/security.yml` and replace its `on:` block with the one in the file's header comment.
2. **Narrow** `semgrep_rulesets` to your stack. Keep `p/security-audit` and `p/secrets`.

Done when: the `security` checks run on your first pull request.
