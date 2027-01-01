## Incident Triage MCP Server

A Model Context Protocol (MCP) server that connects AI hosts (Claude Desktop, Cursor, or custom agents) to production incident logs and runbooks. It enables on-call engineers to query active alerts, correlate error spikes with recent deployments, and retrieve approved remediation steps.

### Architecture Overview

```mermaid
flowchart LR
    User([On-Call Engineer]) <--> Host[AI Host: Claude Desktop]
    Host <-->|JSON-RPC over stdio| MCP[Incident Triage MCP Server]
    MCP -->|Read-Only REST API| Obs[(Observability Platform)]
    MCP -->|Reads Markdown| Runbooks[(SOP Runbooks)]
```
## Automated Docs-as-Code & AI Governance

This repository also serves as a live reference implementation for a **governed, self-updating release documentation pipeline** powered by Claude Code (`claude-code-action`) and GitHub Actions:

* **Governance as Code (`CLAUDE.md`):** Enforces Diátaxis information architecture, active-voice standards, and strict schema grounding across automated runs.
* **Automated Release Drafting (`.github/workflows/release-docs.yml`):** Compares release tags against prior versions (`git diff`) and opens isolated documentation pull requests instead of pushing directly to `main`.
* **Independent AI Accuracy Audits (`.github/workflows/review-docs.yml`):** Runs a separate read-only Claude review pass to verify parameter names, types, and defaults against `tools-schema.json`.
* **Human-in-the-Loop Sign-Off (`.github/CODEOWNERS`):** Blocks merges to `main` via branch rulesets until engineering approves the diff.

For the full architecture diagram, YAML configurations, and setup walkthrough, see **[Building a Governed, Self-Updating Release Documentation Pipeline](docs/explanation/automated-release-docs-pipeline.md)**.
