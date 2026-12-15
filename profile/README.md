# Qualor

**Stop paying for lines of code.**

Qualor is a self-hosted SonarQube alternative for GitHub, GitLab and Azure DevOps.
Run quality gates on branches and pull requests, check coverage and track security issues.
Community is free for commercial use, with unlimited projects, developers and lines of code.

[Get started free](https://qualor.dev/docs/quick-start?utm_source=github&utm_medium=referral&utm_campaign=profile) ·
[Live demo](https://review.qualor.dev) ·
[Compare with SonarQube](https://qualor.dev/sonarqube-alternative?utm_source=github&utm_medium=referral&utm_campaign=profile) ·
[Plans and pricing](https://qualor.dev/enterprise?utm_source=github&utm_medium=referral&utm_campaign=profile#pricing)

## Before you renew SonarQube

**1 million lines or 10 million.** Business costs **$4,900 a year** for one production instance,
including SSO, audit logs, vulnerability alerts and SBOM export. Enterprise costs **$12,000 per
production instance per year** and adds SCIM, SIEM streaming and portfolio and compliance reports.

1. [Compare your renewal quote](https://qualor.dev/sonarqube-alternative?utm_source=github&utm_medium=referral&utm_campaign=profile#calculator) over one and three years. Your figures stay in your browser.
2. [Run Qualor with Docker](https://qualor.dev/docs/quick-start?utm_source=github&utm_medium=referral&utm_campaign=profile) and [preview the import](https://qualor.dev/docs/migrate-from-sonarqube?utm_source=github&utm_medium=referral&utm_campaign=profile). See which gates, profiles and rules map without changing either server.
3. [Add the GitHub Action](https://github.com/qualor-dev/scan-action) to one repository. Compare both tools on the same pull request before you switch.

[See sample exports](https://qualor.dev/enterprise?utm_source=github&utm_medium=referral&utm_campaign=profile#samples) ·
[Try Business free for 30 days](https://qualor.dev/trial?plan=business&utm_source=github&utm_medium=referral&utm_campaign=profile) ·
[Try Enterprise free for 30 days](https://qualor.dev/trial?plan=enterprise&utm_source=github&utm_medium=referral&utm_campaign=profile)

## AI review in a real pull request

**50 invoices. Zero exported rows.** In our demo pull request,
[Qualor caught a CSV export that skipped the last page](https://github.com/qualor-dev/invoices-demo/pull/2#discussion_r4400363157)
but kept the total. When the developer asked whether the fix could wait,
[the reviewer explained the impact on accounting](https://github.com/qualor-dev/invoices-demo/pull/2#discussion_r4400390335).
AI review and Task check are optional in Community and run on a model you choose.

## Repositories

| Repository | What it is |
| --- | --- |
| [qualor](https://github.com/qualor-dev/qualor) | Server, scanner, CLI, web UI, editor extensions and coding agent hooks |
| [scan-action](https://github.com/qualor-dev/scan-action) | The GitHub Action |
| [qualor-rules](https://github.com/qualor-dev/qualor-rules) | Source-available security and code quality rules |
| [invoices-demo](https://github.com/qualor-dev/invoices-demo) | A public pull request with Qualor's review |
| [gitlab.com/qualor/qualor](https://gitlab.com/qualor/qualor) | The GitLab CI/CD component |

Images on Docker Hub: [`qualor/server`](https://hub.docker.com/r/qualor/server),
[`qualor/scanner`](https://hub.docker.com/r/qualor/scanner),
[`qualor/scanner-dotnet`](https://hub.docker.com/r/qualor/scanner-dotnet).
