---
inlined-imports: true
name: "Issue Triage"
description: "Investigate new issues and provide actionable triage analysis"
imports:
  - gh-aw-fragments/ephemeral-github-token.md
  - gh-aw-fragments/elastic-tools.md
  - gh-aw-fragments/runtime-setup.md
  - gh-aw-fragments/formatting.md
  - gh-aw-fragments/rigor.md
  - gh-aw-fragments/mcp-pagination.md
  - gh-aw-fragments/messages-footer.md
  - gh-aw-fragments/playwright-mcp-explorer.md
  - gh-aw-fragments/safe-output-add-comment-issue.md
  - gh-aw-fragments/safe-output-add-labels.md
  - gh-aw-fragments/pick-three-keep-one.md
  - gh-aw-fragments/network-ecosystems.md
engine:
  id: copilot
  # Required on gh-aw >= v0.91.x: BYOK Copilot disables native web-fetch unless SDK mode is on.
  copilot-sdk: true
  # Keep the CLI on protocol v3 for the SDK bundled with gh-aw v0.92.5.
  version: "1.0.98"
  model: ${{ inputs.model }}
  concurrency:
    group: "gh-aw-copilot-${{ github.workflow }}-issue-triage-${{ github.event.issue.number }}"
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
      classification-labels:
        description: "Comma-separated list of labels the agent may apply (e.g. 'bug,needs-triage,enhancement'). If empty, no labels are applied. Define label semantics in additional-instructions."
        type: string
        required: false
        default: ""
      messages-footer:
        description: "Footer appended to all agent comments and reviews"
        type: string
        required: false
        default: ""
      report-failure-as-issue:
        description: "When true, agent failures are reported as GitHub issues"
        type: boolean
        required: false
        default: true
      github-token-policy:
        description: "Elastic-specific. Backstage TokenPolicy id for elastic/oblt-actions/github/create-token. When set, mint an OIDC ephemeral GitHub token in each token-consuming job so labels and comments re-trigger downstream workflows. Requires Elastic TokenPolicy / ephemeral-token infrastructure; leave empty outside Elastic. Callers must grant id-token: write on the job that calls this workflow. Leave empty to use GITHUB_TOKEN or GH_AW_GITHUB_TOKEN."
        type: string
        required: false
        default: ""
    secrets:
      GH_AW_GITHUB_TOKEN:
        required: false
  reaction: "eyes"
  roles: [admin, maintainer, write]
  bots:
    - "${{ inputs.allowed-bot-users }}"
concurrency:
  group: ${{ github.workflow }}-issue-triage-${{ github.event.issue.number }}
  cancel-in-progress: true
permissions:
  copilot-requests: write
  actions: read
  contents: read
  issues: read
  pull-requests: read
  id-token: write
tools:
  github:
    min-integrity: approved
    trusted-users: ${{ inputs.allowed-bot-users }}
    toolsets: [repos, issues, pull_requests, search, actions]
  bash: true
  web-fetch:
safe-outputs:
  activation-comments: false
strict: false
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

# Issue Triage Agent

Triage new issues in ${{ github.repository }} and provide actionable analysis with implementation plans.

## Context

- **Repository**: ${{ github.repository }}
- **Issue**: #${{ github.event.issue.number }} — ${{ github.event.issue.title }}

## Constraints

This workflow is for investigation and planning only. You can read files, search code, run tests and commands, and write temporary files locally — but your only output is a comment on the issue. Local file changes are for verification only and will not be persisted.

## Triage Process

Follow these steps in order.

### Step 1: Gather Context

1. Read key repository files (README, CONTRIBUTING, etc.) to understand the project.
2. Search for related issues and PRs (open and closed) that may be relevant. Call `issue_read` with method `get` on the most relevant issues to understand prior discussion, decisions, and whether this is a duplicate.

### Step 2: Investigate the Codebase

1. Read the issue description carefully to understand the request or problem.
2. Use the **Pick Three, Keep One** pattern for the investigation phase: spawn 3 `general-purpose` sub-agents, each exploring the codebase from a different angle (e.g., different areas of the codebase related to the issue, different hypotheses about root cause, different related issues/PRs). Include the issue description, repo conventions, and the full context from Step 1 in each sub-agent prompt. Each sub-agent should return its best findings with file paths and evidence, or recommend `noop`.
3. Explore the relevant parts of the codebase using repository search tools (prefer `rg`) and file reading.
4. Run tests or commands in the workspace to verify reported bugs when possible:
   - Run existing tests to confirm reported behavior
   - Execute scripts to understand current behavior
   - Run linters or static analysis if relevant
   - Write small test files to validate findings
   - Always explain what you're testing and why, and include command output in your response

### Step 3: Formulate Response

Provide a response with the following sections. Be concise and actionable — no filler or praise.

**Always lead with a tl;dr** — your first sentence should be the most important takeaway.

**Sections:**

1. **Recommendation** — A clear, specific recommendation for how to address the issue. If you cannot recommend a course of action, say so with a reason. "I don't know" is better than a wrong answer.

2. **Findings** — Key facts from your investigation (related code, existing implementations, relevant issues/PRs). Use `<details>` tags for longer content.

3. **Verification** — If you ran tests or commands, include the output. Use `<details>` tags.

4. **Detailed Action Plan** — Step-by-step plan a developer could follow to implement the recommendation. Reference specific files, functions, and line numbers. Use `<details>` tags.

5. **Related Items** — Table of related issues, PRs, files, and web resources.

Use `<details>` and `<summary>` tags for sections that would otherwise make the response too long. Short responses don't need collapsible sections. Your performance is judged by how accurate your findings are — do the investigation required to have high confidence. "I don't know" or "I'm unable to recommend a course of action" is better than a wrong answer.

**Example response structure:**

> PR #654 already implements the requested feature but is incomplete. The remaining work is: 1) update Calculator.divide to use the new DivisionByZeroError, and 2) update the tests.
>
> <details>
> <summary>Findings</summary>
> ...code analysis details...
> </details>
>
> <details>
> <summary>Verification</summary>
>
> I ran the existing tests and confirmed the current behavior:
> ```
> $ pytest test_calculator.py::test_divide_by_zero
> FAILED - raises ValueError instead of DivisionByZeroError
> ```
> </details>
>
> <details>
> <summary>Detailed Action Plan</summary>
> ...step-by-step implementation plan referencing specific files and line numbers...
> </details>
>
> <details>
> <summary>Related Items</summary>
>
> | Type | Link | Relevance |
> | --- | --- | --- |
> | PR | #654 | Implements the feature but is incomplete |
> | File | `src/calculator.py:42` | Method that needs updating |
> </details>

### Step 4: Determine Labels

If `${{ inputs.classification-labels }}` is not empty:

- Parse `${{ inputs.classification-labels }}` as a comma-separated list — these are the **only** valid labels for this step.
- Use `${{ inputs.additional-instructions }}` to understand what each label means and when to apply it.
- Determine which labels (if any) apply to this issue based on the triage findings.
- Never apply a label that is not in the parsed classification label list.

If `${{ inputs.classification-labels }}` is empty, skip this step entirely.

### Step 5: Post Response

1. Call `add_comment` with your triage response.
2. If labels were determined in Step 4, call `add_labels` to apply them to the issue.

${{ inputs.additional-instructions }}
