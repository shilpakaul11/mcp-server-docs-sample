# Incident Triage MCP Server

A Model Context Protocol (MCP) server that connects AI hosts (Claude Desktop, Cursor, or custom agents) to production incident logs and runbooks. It enables on-call engineers to query active alerts, correlate error spikes with recent deployments, and retrieve approved remediation steps.

## Architecture Overview

```mermaid
flowchart LR
    User([On-Call Engineer]) <--> Host[AI Host: Claude Desktop]
    Host <-->|JSON-RPC over stdio| MCP[Incident Triage MCP Server]
    MCP -->|Read-Only REST API| Obs[(Observability Platform)]
    MCP -->|Reads Markdown| Runbooks[(SOP Runbooks)]
