# Qualor

**One quality server. For code people and agents write.**

Every merge request on GitLab, GitHub and Azure DevOps checked against its task, its tests and your quality gate: quality gates on new code, an AI reviewer on your own model, the code and the test for every requirement of the linked task, and new vulnerabilities flagged in the releases you already shipped. Free, with no lines-of-code licence.

[Website](https://qualor.dev) · [Documentation](https://qualor.dev/docs) ·
[Live demo](https://review.qualor.dev)

## Start in one step

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0
    persist-credentials: false
    ref: ${{ github.event.pull_request.head.sha || github.sha }}
- uses: qualor-dev/scan-action@v0.20
  with:
    server-url: ${{ vars.QUALOR_URL }}
    token: ${{ secrets.QUALOR_TOKEN }}
```

Run the server with Docker in a few minutes: [quick start](https://qualor.dev/docs/quick-start).

## What you get

- **GitLab, GitHub and Azure DevOps**, cloud or self-hosted: review comments, AI review and fix
  pull requests on each.
- **AI code review on your own model**: threads, one-click suggestions and answers to replies.
- **The task, checked**: every requirement of the linked GitHub or GitLab issue, Azure Boards work
  item or Jira issue, with the code and the test behind it.
- **Tests, protected**: a test switched off, a finding silenced or a folder excluded fails the gate
  until a person says yes. Your AI agent cannot accept it through MCP.
- **Local agent checks (`qualor check`)**: Stop hooks for Claude Code and OpenHands catch security
  issues, bugs, leaked secrets and weakened tests on uncommitted changes before the agent finishes,
  with no server required.
- **Qualor in VS Code and Visual Studio**: your Qualor server's issues and quality gate in your
  editor, with Qualor's security rules, secret detection and live local checks as you type and
  save.
- **Dependency vulnerabilities in the releases you ship**: your main branch and released versions
  are re-checked against fresh vulnerability data with no new scan, and your team triages each
  vulnerability once, with VEX reasons.
- **Fix merge requests**: on a click, or by themselves for new vulnerabilities, Qualor opens the
  merge request that bumps a vulnerable dependency, lockfile included. You review and merge.
- **SBOM upload and where used**: track container images and software you do not build, point
  existing Dependency-Track upload steps straight at Qualor with the drop-in SBOM API, and find
  every project, branch and version that uses a package.
- **Jira or Azure Boards**: code issues and vulnerabilities become Jira issues or Azure Boards work
  items, with their status beside each finding.
- **Quality gates on new code** for every merge request and pull request, with review comments on
  the changed lines.
- **Security analysis** with Qualor's own taint rules for JavaScript, TypeScript, Python, Java, Go
  and C#, plus secrets, infrastructure as code, vulnerable dependencies and licence policy.
- **Your AI agent fixes what Qualor finds**: connect Claude Code, Cursor or any MCP client with one
  URL.
- **Slack and Microsoft Teams** notifications and a weekly security digest.
- **Set up in minutes**: pick your GitLab, GitHub or Azure DevOps repositories, and Qualor opens
  the pull request that adds the scan to CI.
- **Migrate from SonarQube** in one command.

## Repositories

| Repository | What it is |
| --- | --- |
| [qualor](https://github.com/qualor-dev/qualor) | The server, the scanner, the CLI and the web UI |
| [scan-action](https://github.com/qualor-dev/scan-action) | The GitHub Action |
| [gitlab.com/qualor/qualor](https://gitlab.com/qualor/qualor) | The GitLab CI/CD component |

Images on Docker Hub: [`qualor/server`](https://hub.docker.com/r/qualor/server),
[`qualor/scanner`](https://hub.docker.com/r/qualor/scanner),
[`qualor/scanner-dotnet`](https://hub.docker.com/r/qualor/scanner-dotnet).
