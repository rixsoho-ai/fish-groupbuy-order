# Security scanning

This repository uses one adaptive GitHub Actions workflow for Bandit, Snyk, and
SonarQube Cloud. The same workflow can be called by other repositories owned by
`rixsoho-ai`.

## What runs

- SonarQube Cloud analyzes all source files when `SONAR_TOKEN` is configured.
- Bandit automatically runs when Python files are present.
- Snyk Open Source automatically runs when Python or Node dependency manifests
  are present.
- Snyk IaC automatically runs when Terraform, Serverless, or common cloud
  template files are present.
- Snyk Container automatically builds and scans a root-level `Dockerfile`.
- SARIF results from Bandit and Snyk are uploaded to GitHub code scanning.

Missing optional secrets cause the corresponding external scan to be skipped,
so pull requests from forks and initial setup do not fail unexpectedly.

## Required GitHub configuration

Create these repository secrets under **Settings > Secrets and variables >
Actions**:

| Secret | Purpose |
| --- | --- |
| `SNYK_TOKEN` | Authenticates Snyk CLI dependency, IaC, and container scans. |
| `SONAR_TOKEN` | Authenticates SonarQube Cloud analysis. |

Optional repository variables:

| Variable | Default | Purpose |
| --- | --- | --- |
| `SONAR_ORGANIZATION` | `rixsoho-ai` | SonarQube Cloud organization key. |
| `SONAR_PROJECT_KEY` | `rixsoho-ai_fish-groupbuy-order` | SonarQube Cloud project key. |

The repository is public, so SonarQube Cloud's Free plan is sufficient. Import
the GitHub repository into SonarQube Cloud before adding `SONAR_TOKEN`. If the
generated organization or project key differs from the defaults, add the two
repository variables above.

## Reuse from another repository

Create a small caller workflow in the other repository:

```yaml
name: Security

on:
  push:
  pull_request:
  workflow_dispatch:

jobs:
  security:
    uses: rixsoho-ai/fish-groupbuy-order/.github/workflows/security.yml@main
    secrets: inherit
```

The caller repository must define its own `SNYK_TOKEN` and `SONAR_TOKEN` and,
when needed, its own SonarQube Cloud variables.

## Local commands

The developer workstation has the three scanners available user-wide:

```powershell
bandit -r .
snyk test --all-projects
sonar-scanner-npm -Dsonar.projectKey=<key> -Dsonar.organization=<org>
```

Snyk and SonarQube Cloud require authentication. Store tokens in environment
variables or a secret manager; never commit them.

## Recommended branch protection

After the first successful workflow run, protect `main` and require:

- pull requests before merge;
- at least one approval;
- conversation resolution;
- the `Security Gate` status check;
- the SonarQube Cloud quality gate status check after the GitHub integration is
  enabled;
- branches to be up to date before merging.

Start Snyk gating at `high` severity, as configured here. Tighten it after the
initial backlog is reviewed instead of blocking all work on pre-existing lower
severity findings.
