# template-repository
Template GitHub repository

## Security gate

`.github/workflows/security.yml` calls the lunarops security gate in `lunarops/ci-platform`. It works only in private repos created from this template: this template is public, and a public repo cannot call a workflow in a private one, so the job is skipped here. Narrow `semgrep_rulesets` to your stack. See the ci-platform README, "Security gates".
