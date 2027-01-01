---
title: "Building a Governed, Self-Updating Release Documentation Pipeline with Claude Code and GitHub Actions"
description: "An end-to-end Docs-as-Code architecture using Claude Code GitHub Actions, CLAUDE.md governance, independent AI accuracy audits, and CODEOWNERS sign-off gates."
---

# Building a Governed, Self-Updating Release Documentation Pipeline with Claude Code and GitHub Actions

## Executive Summary

Documentation drift is a primary source of friction in rapid release cycles, often leaving technical teams manually reconciling code changes against outdated guides. This reference architecture demonstrates a **governed, self-updating Docs-as-Code pipeline** powered by **Claude Code (`claude-code-action`)** and **GitHub Actions**. Rather than allowing unverified AI edits to reach production, the workflow separates generation from verification: release tags automatically trigger Claude to inspect `git diff` changes against repository-level governance rules (`CLAUDE.md`) and open an isolated pull request; an independent AI reviewer audits the drafted Markdown against source schemas; and GitHub `CODEOWNERS` plus branch rulesets block merging until an engineer signs off. The result is continuous, schema-accurate documentation with a full human-in-the-loop audit trail.

---

## Architecture Overview

This pipeline splits documentation automation into four distinct layers so that AI accelerates drafting without bypassing human governance:

```mermaid
flowchart LR
    Release[Release Published: v*] -->|push tag| Dispatch[Job 1: Trigger Dispatch]
    Dispatch -->|workflow_dispatch| Drafter[Job 2: Claude Release Drafter]
    Drafter -->|Reads rules| Governance[(CLAUDE.md)]
    Drafter -->|Opens PR| PR[Pull Request: docs/release-v*]
    PR -->|pull_request| Auditor[Job 3: Independent AI Reviewer]
    Auditor -->|Posts audit| PR
    PR -->|CODEOWNERS + Ruleset| EngSignOff{Engineering Sign-Off}
    EngSignOff -->|Approved| Main[(main branch)]
```

## Prerequisites

Before configuring the workflows, prepare your repository and authentication:
1. Install the Claude GitHub App: Install the Claude GitHub App on your target repository so Claude can read diffs, push branches, and open pull requests.
2. Configure Repository Permissions: In your repository, go to Settings → Actions → General → Workflow permissions, select Read and write permissions, and check Allow GitHub Actions to create and approve pull requests.
3. Add Your Authentication Secret: Go to Settings → Secrets and variables → Actions → New repository secret and add:
CLAUDE_CODE_OAUTH_TOKEN (generated via claude setup-token on a Claude Pro, Max, Team, or Enterprise plan)

```
# Step 1: Define Governance & Style Rules (CLAUDE.md)

Claude Code automatically loads CLAUDE.md from the root of your repository on every CI run. Use it to enforce your information architecture (such as the Diátaxis framework), voice, and anti-hallucination guardrails.
Create CLAUDE.md in your repository root:
### Documentation Standards & Governance

## 1. Repository Map
- `src/` & `tools-schema.json`: Source code and tool schemas (Source of Truth).
- `docs/tutorials/`: Step-by-step learning lessons for new users.
- `docs/how-to/`: Task-oriented guides for solving specific problems.
- `docs/reference/`: Technical specifications, CLI flags, and API/MCP schemas.
- `docs/explanation/`: Conceptual architecture and background context.

## 2. Information Architecture & Style (Diátaxis)
- Classify every new or updated page into one of the four Diátaxis quadrants; never mix reference tables into tutorials.
- Use active voice, present tense, and second-person ("you").
- Keep configuration snippets minimal, self-contained, and runnable.

## 3. Anti-Hallucination & Accuracy Guardrails
- **Strict Grounding:** Never invent CLI flags, environment variables, parameters, or default values not explicitly defined in the source diff.
- **Source Verification:** Before modifying any doc file, read the corresponding source or schema file to verify parameter names, data types, and defaults.
- **Human Escalation Tag:** If code behavior is ambiguous or a breaking change lacks context, do NOT guess. Insert `<!-- TODO(eng-review): [Specific question for engineer] -->` directly above the affected paragraph.

## 4. Pull Request Output Format
- Summarize all updated files by Diátaxis quadrant in the PR description.
- List every `TODO(eng-review)` item in a dedicated verification checklist for engineering sign-off.
```

## Step 2: Automate Release Drafting & Refreshing

Because anthropics/claude-code-action@v1 supports workflow_dispatch rather than raw release or push events, use a two-job pattern in .github/workflows/release-docs.yml. Job 1 catches the v* tag created when you publish a release and forwards it cleanly to Job 2 via workflow_dispatch.
Create .github/workflows/release-docs.yml:
```
name: Refresh Docs on Release

on:
  push:
    tags:
      - 'v*'
  workflow_dispatch:
    inputs:
      tag_name:
        description: 'Release tag to document (e.g., v0.4.0)'
        required: true

permissions:
  contents: write
  pull-requests: write
  issues: write
  actions: write
  id-token: write

jobs:
  # Job 1: Catches the v* tag push from a Release and triggers workflow_dispatch
  trigger-dispatch:
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    steps:
      - name: Trigger workflow_dispatch for tag
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          gh workflow run release-docs.yml -f tag_name="${{ github.ref_name }}"

  # Job 2: Runs Claude Code under the supported workflow_dispatch event
  draft-release-docs:
    if: github.event_name == 'workflow_dispatch'
    runs-on: ubuntu-latest
    timeout-minutes: 20
    steps:
      - name: Checkout repository with full tag history
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Run Claude Code to update docs
        uses: anthropics/claude-code-action@v1
        with:
          claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
          claude_args: "--max-turns 15"
          prompt: |
            A new release (${{ inputs.tag_name }}) was just published.
            1. Find the previous Git tag and run `git diff <previous-tag>..${{ inputs.tag_name }}` to inspect all code and schema changes.
            2. Follow all rules in CLAUDE.md to update affected Markdown documentation in `docs/` (or `README.md`). Do not modify application source code.
            3. Create a new branch named `docs/release-${{ inputs.tag_name }}`, commit your changes, push the branch, and open a pull request against `main` using `gh pr create`.
            4. In the PR description, include a checklist of updated files, modified endpoints/parameters, and any `TODO(eng-review)` items for engineering sign-off.
```

## Step 3: Run an Independent AI Accuracy Review

Separating the writer from the reviewer prevents the model from rubber-stamping its own assumptions. Create .github/workflows/review-docs.yml so a second, independent Claude pass audits every documentation pull request against your source schemas and posts inline review feedback.
```
name: AI Docs Accuracy Review

on:
  pull_request:
    types: [opened, synchronize, reopened]
    paths:
      - 'docs/**'
      - 'README.md'
      - 'DESIGN_NOTES.md'

permissions:
  contents: read
  pull-requests: write
  issues: write
  id-token: write

jobs:
  audit-docs:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - name: Checkout PR branch
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Audit docs against source schemas and CLAUDE.md
        uses: anthropics/claude-code-action@v1
        with:
          claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
          claude_args: "--max-turns 10"
          prompt: |
            Perform an independent technical accuracy and governance audit on pull request #${{ github.event.pull_request.number }}.
            1. Inspect the PR diff (`gh pr diff ${{ github.event.pull_request.number }}`) and compare every changed documentation line against `tools-schema.json`, `src/`, and the rules in `CLAUDE.md`.
            2. Verify that every parameter name, data type, default value, enum option, and CLI/JSON example matches the source schema exactly.
            3. Check that Diátaxis categorization, active voice, and negative constraints ("when NOT to use") are preserved without unverified claims.
            4. Use `gh pr review` or `gh pr comment` to post a structured audit report listing any discrepancies, missing edge cases, or a clear sign-off recommendation for the human reviewer.
```

## Step 4: Enable Interactive @claude PR Revisions

Allow technical writers and reviewing engineers to request inline edits directly from pull request comments by adding .github/workflows/claude-pr-assist.yml:
```
name: Claude PR Comment Assistant

on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
  pull_request_review:
    types: [submitted]

permissions:
  contents: write
  pull-requests: write
  issues: write
  id-token: write

jobs:
  respond-to-mention:
    if: |
      contains(github.event.comment.body, '@claude') ||
      contains(github.event.review.body, '@claude')
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Run Claude Code on PR comment
        uses: anthropics/claude-code-action@v1
        with:
          claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
          claude_args: "--max-turns 10"
```
When an engineer comments "@claude update the default timeout to 30s", Claude pushes the fix to the PR branch, automatically re-triggering the AI Docs Accuracy Review check.


## Step 5: Enforce Engineering Sign-Off Gates

To ensure zero unverified documentation reaches production, combine .github/CODEOWNERS with a GitHub branch ruleset:
1. Create .github/CODEOWNERS:
```
# Require engineering or technical lead approval on all doc and schema changes
/docs/ @shilpakaul11
README.md @shilpakaul11
tools-schema.json @shilpakaul11
CLAUDE.md @shilpakaul11
```
(In a multi-person engineering organization, replace @shilpakaul11 with your engineering team handle such as @org/engineering-lead.)

2. **Activate Branch Protection (`protect-main`):**
   * Navigate to **Settings → Rules → Rulesets → New branch ruleset**.
   * Target the default branch (`main`) and set **Enforcement status** to **Active**.
   * Enable **Require a pull request before merging** and check **Require review from Code Owners**.
   * Enable **Require status checks to pass** and add `audit-docs`.
   * *(Solo maintainer tip: Add **Repository admin** to the ruleset's **Bypass list** so you can merge your own pull requests when testing solo.)*
