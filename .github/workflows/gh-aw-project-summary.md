---
inlined-imports: true
name: "Project Summary"
description: "Create periodic project summary issues covering recent activity and priorities"
imports:
  - gh-aw-fragments/elastic-tools.md
  - gh-aw-fragments/runtime-setup.md
  - gh-aw-fragments/ensure-full-history.md
  - gh-aw-fragments/formatting.md
  - gh-aw-fragments/rigor.md
  - gh-aw-fragments/mcp-pagination.md
  - gh-aw-fragments/messages-footer.md
  - gh-aw-fragments/safe-output-create-issue.md
  - gh-aw-fragments/previous-findings.md
  - gh-aw-fragments/scheduled-audit.md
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
        description: "Title prefix for created issues (e.g. '[project-summary]')"
        type: string
        required: false
        default: "[project-summary]"
      report-failure-as-issue:
        description: "When true, agent failures are reported as GitHub issues"
        type: boolean
        required: false
        default: true
  roles: [admin, maintainer, write]
  bots:
    - "${{ inputs.allowed-bot-users }}"
concurrency:
  group: ${{ github.workflow }}-project-summary
  cancel-in-progress: true
permissions:
  copilot-requests: write
  contents: read
  issues: read
  pull-requests: read
tools:
  github:
    min-integrity: approved
    trusted-users: ${{ inputs.allowed-bot-users }}
    toolsets: [repos, issues, pull_requests, search]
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
timeout-minutes: 90
steps:
  - name: Repo-specific setup
    if: ${{ inputs.setup-commands != '' }}
    env:
      SETUP_COMMANDS: ${{ inputs.setup-commands }}
      GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
    run: eval "$SETUP_COMMANDS"
---

Create a periodic project summary with actionable highlights from recent activity.

### Data Gathering

1. **Find the last report**
   - Use `github-search_issues` with `repo:{owner}/{repo} is:issue in:title "${{ inputs.title-prefix }}"` sorted by `created` descending.
   - If a previous report exists, use its `createdAt` as the start date. Otherwise, use **14 days ago**.

2. **Collect activity since the start date**
   - Build one shared bot identity set once and reuse it consistently: `${{ inputs.allowed-bot-users }}` plus common bot accounts (for example `dependabot[bot]` and `renovate[bot]`).
   - `git log --since="<start-date>" --oneline --stat` for commit count and notable changes.
   - Use non-bot commit count for activity thresholding. Exclude commits authored or committed by identities in the bot set (including merge commits that only represent bot-authored PR activity).
   - `github-search_issues` for issues created or updated since the start date (exclude project-summary issues).
   - `github-search_pull_requests` for PRs created since the start date.
   - `github-search_pull_requests` for PRs merged since the start date.
   - `github-search_pull_requests` for open PRs updated in the last 14 days.

3. **Identify candidate items**
   - PRs ready to merge or awaiting review.
   - Urgent or blocking issues (labels like `urgent`, `blocking`, `priority`, `P0`, `P1`).
   - Decisions needed (labels like `needs decision`, `discussion`, `question`).
   - Stale items: open issues or PRs with no updates in 30+ days, excluding items authored by identities in the shared bot set unless there is clear significant impact requiring human attention.

### Activity Threshold (Noop)

Call `noop` with message **"Project summary skipped — no meaningful activity since last report"** when:
- Total activity (non-bot commits + non-bot new issues + non-bot new PRs + non-bot merged PRs) since the last report is fewer than **3**, and
- There are **no** urgent, decision-needed, or stale items.

### Issue Format

**Issue title:** `Project Summary - YYYY-MM-DD`

**Issue body:**

> ## Project Summary
> **Period:** [start date] to [today]
>
> ### 🎯 Easy Pickings
> - [PRs ready to merge, issues to close, quick wins]
>
> ### 🚨 Urgent Items
> - [Blocking items needing immediate attention]
>
> ### 📋 Decisions Needed
> - [Items requiring maintainer input]
>
> ### 🔄 Stale Items
> - [Issues/PRs with no updates in 30+ days]
>
> ### ✅ Recent Progress
> - [Merged PRs, closed issues, notable commits]
>
> ### 💡 Next Steps
> - [Prioritized recommendations]

**Guidelines:**
- Include direct links to issues/PRs and a short rationale for each item.
- If a section is empty, **omit it entirely** rather than writing `None`. Only include sections that have meaningful content. A summary with 2 substantive sections is more useful than one with 6 sections marked `None`.
- Do not repeat items already covered in the previous report unless status materially changed.
- Exclude bot-authored PRs and issues (e.g., from agentic workflows, dependabot, renovate) from activity counts, stale-item selection, and the Recent Progress section unless they represent significant changes. Bot activity should not inflate the summary or trigger a report on otherwise quiet days.

${{ inputs.additional-instructions }}
