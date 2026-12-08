---
inlined-imports: true
description: "Analyze failed branch CI runs and create or update a tracking issue"
imports:
  - gh-aw-fragments/elastic-tools.md
  - gh-aw-fragments/runtime-setup.md
  - gh-aw-fragments/formatting.md
  - gh-aw-fragments/rigor.md
  - gh-aw-fragments/mcp-pagination.md
  - gh-aw-fragments/messages-footer.md
  - gh-aw-fragments/safe-output-create-issue.md
  - gh-aw-fragments/previous-findings.md
  - gh-aw-fragments/network-ecosystems.md
engine:
  id: copilot
  # Required on gh-aw >= v0.91.x: BYOK Copilot disables native web-fetch unless SDK mode is on.
  copilot-sdk: true
  # Keep the CLI on protocol v3 for the SDK bundled with gh-aw v0.92.5.
  version: "1.0.98"
  model: ${{ inputs.model }}
on:
  stale-check: false
  workflow_call:
    inputs:
      model:
        description: "AI model to use"
        type: string
        required: false
        default: "gpt-5.3-codex"
      additional-instructions:
        description: "Repo-specific instructions appended to the agent prompt"
        type: string
        required: false
        default: ""
      setup-commands:
        description: "Shell commands to run before the agent starts (dependency install, build, etc.)"
        type: string
        required: false
        default: ""
      allowed-bot-users:
        description: "Allowed bot actor usernames (comma-separated)"
        type: string
        required: false
        default: "github-actions[bot]"
      messages-footer:
        description: "Footer appended to all agent comments and reviews"
        type: string
        required: false
        default: ""
      title-prefix:
        description: "Title prefix for created issues (e.g. '[branch-actions-detective]')"
        type: string
        required: false
        default: "[branch-actions-detective]"
      report-failure-as-issue:
        description: "When true, agent failures are reported as GitHub issues"
        type: boolean
        required: false
        default: true
  roles: [admin, maintainer, write]
  bots:
    - "${{ inputs.allowed-bot-users }}"
concurrency:
  group: ${{ github.workflow }}-branch-actions-detective-${{ github.event.workflow_run.id }}
  cancel-in-progress: false
permissions:
  copilot-requests: write
  actions: read
  contents: read
  issues: read
tools:
  github:
    min-integrity: approved
    trusted-users: ${{ inputs.allowed-bot-users }}
    toolsets: [repos, issues, search, actions]
  bash: true
  web-fetch:
strict: false
safe-outputs:
  activation-comments: false
  noop:
  create-issue:
    max: 1
    title-prefix: "${{ inputs.title-prefix }} "
    close-older-key: "${{ inputs.title-prefix }}"
    close-older-issues: true
    expires: 7d
timeout-minutes: 60
steps:
  - name: Repo-specific setup
    if: ${{ inputs.setup-commands != '' }}
    env:
      SETUP_COMMANDS: ${{ inputs.setup-commands }}
      GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
    run: eval "$SETUP_COMMANDS"
---

# Branch Actions Detective

Analyze failed GitHub Actions CI runs on protected branches (e.g. `main`) in ${{ github.repository }}. Identify the root cause, assess impact, and create or update a tracking issue.

## Context

- **Repository**: ${{ github.repository }}
- **Workflow Run URL**: ${{ github.event.workflow_run.html_url }}
- **Conclusion**: ${{ github.event.workflow_run.conclusion }}
- **Default Branch**: ${{ github.event.repository.default_branch }}

## Constraints

- **CAN**: Read files, search code, run commands, read issues, create issues
- **CANNOT**: Push changes, merge PRs, or modify `.github/workflows/`

## Instructions

### Step 1: Gather Context

1. Fetch workflow run details and logs with `bash` + `gh api`:
   - List jobs and their conclusions:
     ````bash
     gh api repos/${{ github.repository }}/actions/runs/{run_id}/jobs \
       --jq '.jobs[] | {id: .id, name: .name, conclusion: .conclusion, html_url: .html_url}'
     ````
   - If none of the jobs have a `failure` conclusion, call `noop` with message "No failed jobs in workflow run; nothing to report" and stop.
   - Download logs to `/tmp/gh-aw/agent/` and inspect the failing step output:
     ````bash
     gh api repos/${{ github.repository }}/actions/runs/{run_id}/logs \
       -H "Accept: application/vnd.github+json" \
       > /tmp/gh-aw/agent/workflow-logs-{run_id}.zip
     unzip -o /tmp/gh-aw/agent/workflow-logs-{run_id}.zip -d /tmp/gh-aw/agent/workflow-logs-{run_id}/
     ````

### Step 2: Analyze

- Identify the failing job/step and summarize the root cause.
- Determine whether this is a new failure or a recurrence of an already-tracked issue.
- Assess impact: does this block merges, deployments, or other workflows?
- Propose a concrete, minimal fix or remediation plan.
- If the logs are inconclusive, state what additional data is needed.

### Step 3: Respond

**If an existing open `${{ inputs.title-prefix }}` issue tracks the same root cause:**
Call `noop` with a message explaining that the failure is already tracked by the existing issue (include the issue number).

**If this is a new or distinct failure:**
Call `create_issue` with the following format:

**Issue title:** Brief summary of the CI failure

**Issue body:**

> ## CI Failure Summary
>
> **Workflow:** [workflow name]
> **Branch:** [branch name]
> **Run:** [link to the failed run]
>
> ## Root Cause
>
> [Concise explanation of what failed and why]
>
> ## Impact
>
> [What is blocked or affected by this failure]
>
> ## Suggested Fix
>
> [Concrete steps or code changes to resolve the failure]
>
> ## Evidence
>
> - [Relevant log excerpts, file references, or links]

${{ inputs.additional-instructions }}
