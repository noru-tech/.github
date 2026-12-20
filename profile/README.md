<div align="center">

# Noru

**Compliance you can verify, from the code up.**

Open-source tools that turn a repository into audit evidence: change control for AI coding agents,
personal-data flows and privacy data maps from source code, and GRC checks that run in CI.

[Website](https://noru.tech) ·
[Homebrew tap](https://github.com/noru-tech/homebrew-tap) ·
[Reference blueprint](https://github.com/noru-tech/sdlc-blueprint) ·
[Security](https://github.com/noru-tech/.github/blob/main/SECURITY.md)

<br>

<a href="https://github.com/noru-tech/agent-change-control"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/noru-tech/.github/main/profile/assets/agent-change-control-dark.png"><img src="https://raw.githubusercontent.com/noru-tech/.github/main/profile/assets/agent-change-control.png" alt="agent-change-control" width="150"></picture></a>
<a href="https://github.com/noru-tech/change-risk"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/noru-tech/.github/main/profile/assets/change-risk-dark.png"><img src="https://raw.githubusercontent.com/noru-tech/.github/main/profile/assets/change-risk.png" alt="change-risk" width="150"></picture></a>
<a href="https://github.com/noru-tech/privacy-flow"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/noru-tech/.github/main/profile/assets/privacy-flow-dark.png"><img src="https://raw.githubusercontent.com/noru-tech/.github/main/profile/assets/privacy-flow.png" alt="privacy-flow" width="150"></picture></a>
<a href="https://github.com/noru-tech/fideslang-tools"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/noru-tech/.github/main/profile/assets/fideslang-tools-dark.png"><img src="https://raw.githubusercontent.com/noru-tech/.github/main/profile/assets/fideslang-tools.png" alt="fideslang-tools" width="150"></picture></a>
<a href="https://github.com/noru-tech/noru-grc-engineering"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/noru-tech/.github/main/profile/assets/noru-grc-engineering-dark.png"><img src="https://raw.githubusercontent.com/noru-tech/.github/main/profile/assets/noru-grc-engineering.png" alt="noru-grc-engineering" width="150"></picture></a>
<br>
<a href="https://github.com/noru-tech/compliance-audit-skill"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/noru-tech/.github/main/profile/assets/compliance-audit-skill-dark.png"><img src="https://raw.githubusercontent.com/noru-tech/.github/main/profile/assets/compliance-audit-skill.png" alt="compliance-audit-skill" width="150"></picture></a>
<a href="https://github.com/noru-tech/compliance-assistant"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/noru-tech/.github/main/profile/assets/compliance-assistant-dark.png"><img src="https://raw.githubusercontent.com/noru-tech/.github/main/profile/assets/compliance-assistant.png" alt="compliance-assistant" width="150"></picture></a>
<a href="https://github.com/noru-tech/sdlc-blueprint"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/noru-tech/.github/main/profile/assets/sdlc-blueprint-dark.png"><img src="https://raw.githubusercontent.com/noru-tech/.github/main/profile/assets/sdlc-blueprint.png" alt="sdlc-blueprint" width="150"></picture></a>
<a href="https://github.com/noru-tech/homebrew-tap"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/noru-tech/.github/main/profile/assets/homebrew-tap-dark.png"><img src="https://raw.githubusercontent.com/noru-tech/.github/main/profile/assets/homebrew-tap.png" alt="homebrew-tap" width="150"></picture></a>

</div>

## Start here

| If you want to | Use |
| --- | --- |
| Require independent human approval for agent-written code | [agent-change-control](https://github.com/noru-tech/agent-change-control) |
| Give each change a risk tier and the controls it must meet | [change-risk](https://github.com/noru-tech/change-risk) |
| See where personal data goes in your code | [privacy-flow](https://github.com/noru-tech/privacy-flow) |
| Harden Alchemy TypeScript IaC stacks (Cloudflare, AWS, GCP) | [alchesec](https://github.com/noru-tech/alchesec) |
| Validate, merge and graph Fides data maps | [fideslang-tools](https://github.com/noru-tech/fideslang-tools) |
| Find out what your code proves about SOC 2 and ISO 27001 | [compliance-audit-skill](https://github.com/noru-tech/compliance-audit-skill) |
| Keep compliance records in the repository and enforce them in CI | [noru-grc-engineering](https://github.com/noru-tech/noru-grc-engineering) |
| See all of it wired into one repository | [sdlc-blueprint](https://github.com/noru-tech/sdlc-blueprint) |

## Command-line tools

Offline and deterministic: the same input always gives the same result, with no model in the loop.

| Tool | What it is | Install |
| --- | --- | --- |
| [alchesec](https://github.com/noru-tech/alchesec) | Security scanner, blast-radius analyzer, Effect policy guardrail (`alchesec/policy`), and MCP server for Alchemy TypeScript IaC stacks (50 rules across Alchemy Core, Cloudflare, AWS, and GCP; SOC 2 / ISO 27001 + SARIF). | `bunx alchesec` / `npx alchesec` |
| [agent-change-control](https://github.com/noru-tech/agent-change-control) (`acc`) | Change control for code written by AI coding agents. Checks each change for independent human approval and emits SARIF and in-toto statements. | `brew install noru-tech/tap/acc` |
| [change-risk](https://github.com/noru-tech/change-risk) (`crisk`) | Risk tiers from changed paths, a sensitivity map and declared facts, as an in-toto predicate that `acc` reads to apply each tier's requirements. | `brew install noru-tech/tap/crisk` |
| [privacy-flow](https://github.com/noru-tech/privacy-flow) (`piiflow`) | Finds where personal data goes in TypeScript, JavaScript and Python: logs, third-party SDKs, LLM providers and outbound HTTP. Every hop cited, with SARIF and Fides output. | `brew install noru-tech/tap/piiflow` |
| [fideslang-tools](https://github.com/noru-tech/fideslang-tools) (`fl`) | Fideslang privacy taxonomies and Fides manifests. Browse, validate, merge, convert and graph data maps. | `brew install noru-tech/tap/fl` |

## Agent plugins and skills

For Claude Code, Codex and other coding agents.

| Plugin | What it is | Install |
| --- | --- | --- |
| [noru-grc-engineering](https://github.com/noru-tech/noru-grc-engineering) | Last-mile GRC engineering: AI inventory, privacy data maps, infrastructure checks and change control, recorded in Noru. | `/plugin marketplace add noru-tech/noru-grc-engineering` |
| [compliance-audit-skill](https://github.com/noru-tech/compliance-audit-skill) | Audits a repository against SOC 2 and ISO 27001 and reports, control by control, what the code proves. Every verdict cites files and lines. Early. | `/plugin marketplace add noru-tech/compliance-audit-skill` |
| [compliance-assistant](https://github.com/noru-tech/compliance-assistant) | Guides SOC 2, ISO 27001 and other framework work through Noru's MCP server. For Noru customers. | `/plugin marketplace add noru-tech/compliance-assistant` |

## GitHub Actions

Each usable on its own.

| Action | What it does on a pull request |
| --- | --- |
| [`noru-tech/agent-change-control`](https://github.com/noru-tech/agent-change-control/blob/main/docs/github-action.md) | Flags an agent-written change until a human independent of its author or operator approves the current head, with SARIF output. |
| [`noru-tech/change-risk`](https://github.com/noru-tech/change-risk/blob/main/docs/github-action.md) | Assesses the change's risk tier from the target branch's map and policy, and reports the reasons. |
| [`noru-tech/privacy-flow`](https://github.com/noru-tech/privacy-flow/blob/main/docs/github-action.md) | Reports the personal-data flows a pull request introduces as code-scanning alerts. |
| [`noru-tech/alchesec`](https://github.com/noru-tech/alchesec) | Scans Alchemy TypeScript IaC stacks for 50 security and compliance rules, posts sticky PR comments, and uploads SARIF to code scanning. |
| [`noru-tech/noru-ci-action`](https://github.com/noru-tech/noru-ci-action) | Re-checks a committed Noru compliance manifest and fails when it drifts from the code. Offline by default. |
| [`noru-tech/noru-review-action`](https://github.com/noru-tech/noru-review-action) | Routes the diff to the affected Noru compliance checks and reports findings. Read-only. |
| [`noru-tech/noru-enforce-action`](https://github.com/noru-tech/noru-enforce-action) | Makes committed compliance records a merge condition across every configured piece. |

## How they fit together

```mermaid
flowchart LR
    PR([Pull request])

    PR --> crisk[change-risk]
    crisk -- "risk tier, in-toto" --> acc[agent-change-control]
    acc --> verdict[/"Approval verdict: SARIF, in-toto"/]

    PR --> piiflow[privacy-flow]
    piiflow --> alerts[/"Data-flow alerts: SARIF"/]
    piiflow -- "Fides" --> fl[fideslang-tools]
    fl --> datamap[/"Validated data map"/]

    PR --> grc[noru-grc-engineering actions]
    grc --> gate[/"Compliance records as a merge condition"/]
```

## See it running

- [alchesec playground](https://noru-tech.github.io/alchesec/): 100% client-side browser playground
  for testing and auto-hardening Alchemy stacks across all 50 rules. Nothing to install.
- [agent-change-control-demo](https://github.com/noru-tech/agent-change-control-demo): ten pull
  requests that stay open, each showing one `acc` verdict. Nothing to install.
- [sdlc-blueprint](https://github.com/noru-tech/sdlc-blueprint): a reference repository with SDLC,
  privacy data map and AI inventory evidence collection set up end to end.

## Verify what you install

Every release binary carries a GitHub artifact attestation and a checksum, and the
[Homebrew tap](https://github.com/noru-tech/homebrew-tap) installs those binaries pinned by
SHA-256. To check a download yourself:

```bash
gh attestation verify <archive> --repo noru-tech/<repo>
```

## About Noru

[Noru](https://noru.tech) is a continuous compliance platform. It collects evidence, monitors
controls and keeps teams audit-ready across SOC 2, ISO 27001, GDPR, NIS2 and other frameworks by
syncing the tools they already use (AWS, GCP, Azure, GitHub, GitLab, Slack, Google Workspace and
more). The tools above work without a Noru account unless their description says otherwise.

## Contributing and security

These policies apply to every repository in the organization unless a repository has its own.

- [How to contribute](https://github.com/noru-tech/.github/blob/main/CONTRIBUTING.md)
- [Reporting a vulnerability](https://github.com/noru-tech/.github/blob/main/SECURITY.md): use
  the repository's **Security > Report a vulnerability** form for private reporting
- [Getting help](https://github.com/noru-tech/.github/blob/main/SUPPORT.md)
- [Code of conduct](https://github.com/noru-tech/.github/blob/main/CODE_OF_CONDUCT.md)
