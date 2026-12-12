# Trustabl Probe: agent tool network allow list

Check an AI agent tool in CI before you ship it. [Trustabl Probe](https://github.com/trustabl/agent-network-access-probe) reads a directory of agent tool code (Python, Go, JavaScript/TypeScript, Ruby, Shell) and:

- drafts the **least-privilege network allow list** the tool needs (an OpenShell `network_policies` YAML),
- gives a **production readiness score** (0 to 100),
- flags problems such as missing timeouts, hardcoded credentials and unfiltered tool output, each with a fix hint.

With `sandbox: true` it also runs the tool with its network blocked in Docker, which catches problems that only show up at runtime. It makes no model call and needs no API key.

## Usage

```yaml
name: Probe
on: [pull_request]

jobs:
  probe:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: trustabl/trustabl-probe-action@v0.1.1
        with:
          source: tools/weather
          fail-on: critical
```

Findings show as annotations on the pull request, and the job summary lists the score, the allow list and every finding.

### Run the tool in the sandbox

```yaml
      - uses: trustabl/trustabl-probe-action@v0.1.1
        with:
          source: tools/weather
          entrypoints: tool.py
          sandbox: true
```

The first sandbox run pulls the base images (`python:3-slim`, `node:20-slim`, `golang:1.25-alpine`, `ruby:3-slim`). Tools that look destructive (network writes, deletes, payments) are analyzed statically only unless you set `allow-write-tools: true`. If you do, give the job staging credentials.

### Keep the reports

Probe writes its reports into the source directory. Upload them if you want to keep them:

```yaml
      - uses: actions/upload-artifact@v4
        with:
          name: probe-reports
          path: |
            tools/weather/network_policies.draft.yaml
            tools/weather/probe.findings.json
            tools/weather/autofix-attestation.json
```

## Inputs

| Input | Default | Description |
|---|---|---|
| `source` | `.` | Directory of the agent tool to check. |
| `entrypoints` | | Entry point files, separated by spaces or new lines. Empty = Probe finds them. |
| `sandbox` | `false` | Also run the tool in a network-blocked Docker sandbox. |
| `allow-write-tools` | `false` | Let the sandbox run tools that look destructive. |
| `allow-list` | | Path to a declared allow list (one host, CIDR or `*.suffix` per line). Observed destinations not on it are flagged. |
| `fail-on` | `none` | Fail the step on findings at or above this severity: `critical`, `warning` or `none`. |
| `version` | `latest` | Probe release to run. `latest` resolves the newest release at run time; set an exact tag such as `v0.5.1` to pin one. |

## Outputs

| Output | Description |
|---|---|
| `readiness-score` | Production readiness score, 0 to 100. |
| `critical` | Number of critical findings. |
| `warnings` | Number of warning findings. |
| `allow-list` | Observed destinations as `host:port`, comma separated. |
| `policy-path` | Path of `network_policies.draft.yaml`. |
| `findings-path` | Path of `probe.findings.json`. |

## How it installs Probe

By default (`version: latest`) the action runs the newest Probe release from [GitHub Releases](https://github.com/trustabl/agent-network-access-probe/releases), so new releases are picked up automatically with no change to this action. `latest` is resolved at run time from the redirect at `.../releases/latest`, not the GitHub API, so it is not subject to API rate limits, and it never picks a prerelease. The resolved version is printed in the step log (`Probe version: v0.5.1 (resolved from latest)`). If `latest` cannot be resolved the step fails with a clear message.

The download is checked against that release's `checksums.txt` before it runs. A mismatch stops the job. It runs on Linux, macOS and Windows runners.

To pin Probe for reproducible results, set the version:

```yaml
      - uses: trustabl/trustabl-probe-action@v0.1.1
        with:
          version: v0.5.1
```

## Related

- [Trustabl](https://github.com/marketplace/actions/trustabl-fix-agent-reliability-issues): scan agent, tool and MCP-server code for reliability issues.
- [Trustabl Forge](https://github.com/trustabl/trustabl-forge-action): generate a pre-coding reliability skill for your repo.
- [trustabl.ai](https://trustabl.ai)

## License

Apache-2.0
