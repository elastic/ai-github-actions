---
inlined-imports: true
name: "Bug Hunter"
description: "Find a reproducible, user-impacting bug and file a report issue"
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
  - gh-aw-fragments/pick-three-keep-one.md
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
        description: "Title prefix for created issues (e.g. '[bug-hunter]')"
        type: string
        required: false
        default: "[bug-hunter]"
      report-failure-as-issue:
        description: "When true, agent failures are reported as GitHub issues"
        type: boolean
        required: false
        default: true
  roles: [admin, maintainer, write]
  bots:
    - "${{ inputs.allowed-bot-users }}"
concurrency:
  group: ${{ github.workflow }}-bug-hunter
  cancel-in-progress: true
permissions:
  copilot-requests: write
  actions: read
  contents: read
  issues: read
  pull-requests: read
tools:
  github:
    min-integrity: approved
    trusted-users: ${{ inputs.allowed-bot-users }}
    toolsets: [repos, issues, pull_requests, search, labels, actions]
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
    close-older-issues: false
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

Find a single reproducible, user-impacting bug in the repository that can be covered by a minimal failing test. Not a number field accepting "ABC", but a real and impactful bug.

**The bar is high: you must actually reproduce the bug before filing.** Most runs should end with `noop` — that means the codebase is healthy.

### Data Gathering

1. Review recent changes:
   - Run `git log --since="28 days ago" --stat` and identify candidates with user-facing impact.
   - Read the diffs and related files for each candidate.
2. Use the **Pick Three, Keep One** pattern for the investigation phase: spawn 3 `general-purpose` sub-agents, each searching for bugs from a different angle (e.g., different subsystems, different bug categories, different recent commits). Include the git log output, repo conventions, and the full "What to Look For" / "What to Skip" criteria in each sub-agent prompt. Each sub-agent should return its best candidate finding or recommend `noop`.
3. Reproduce locally — this step is **mandatory**, not optional. Do this yourself (not in a sub-agent):
   - Write a **new** minimal reproduction: a small script or test case that directly triggers the specific bug you identified through code analysis. Do **not** run the existing test suite (e.g. `make test`, `pytest`, `go test ./...`) — if you did not write the test, a failure is not your finding.
   - Capture the exact steps and output from your reproduction.
   - If you cannot write a concrete reproduction that fails due to the bug, do **not** file it. Call `noop` instead.

### What to Look For

- Logic errors: incorrect conditionals, off-by-one errors, wrong variable used, missing edge-case handling.
- Clear user impact: command failure, incorrect output, broken workflow, or misconfiguration.
- Deterministic reproduction (not flaky). You must trigger the bug yourself with code you wrote.
- Can be expressed as a minimal failing test (unit, CLI, or workflow compilation step).

### What to Skip

- Theoretical concerns without a reproduction — **no "this looks like it could break."**
- Code that "looks wrong" but works correctly in practice.
- Test suite failures from running existing tests — do not run `make test` or similar and report the output as a bug.
- Edge cases that require unusual or undocumented inputs.
- Issues that require large refactors or design changes.
- Behavior already tracked by an open issue.
- **By-design behavior.** Before filing, check whether the behavior is intentional:
  - Look for comments near the code explaining the design choice.
  - Check if similar code in the same codebase follows the same pattern (e.g., all auth configs use the same optional-fields pattern). Consistency across the codebase suggests a deliberate convention, not a bug.
  - Search recent PRs and commits for context on why the code was written this way.
  - If the "bug" requires assuming the developer made an error despite following an established pattern in the codebase, it is probably by-design.

### Quality Gate — When to Noop

Call `noop` if any of these are true:
- You could not write a concrete reproduction that triggers the bug and observed the failure.
- Your only evidence is an existing test failure you did not cause — you ran `make test` or similar and a test failed.
- The bug is speculative — you inferred it from reading code but did not trigger it with code you wrote.
- A similar issue is already open.
- The impact is cosmetic or low-severity (e.g., a typo in a log message).
- The bug is already fixed. Before filing, search for recently merged PRs that may address the issue: `gh pr list --state merged --search 'KEYWORD' --limit 10`. If a merged PR fixes the exact code path, `noop`.

### Issue Format

**Issue title:** Short bug summary

**Issue body:**

> ## Impact
> [Who/what is affected, why it matters]
>
> ## Reproduction Steps
> 1. [Exact commands you ran, including the new test or script you wrote]
>
> ## Expected vs Actual
> **Expected:** ...
> **Actual:** ... [Include actual command output]
>
> ## Failing Test
> [The new test or script you wrote that reproduces the bug — include the full code]
>
> ## Evidence
> - [Commands/output you captured during reproduction, file references, or links]

### Labeling

- If the `bug-hunter` label exists (check with `github-get_label`), include it in the `create_issue` call; otherwise, rely on the `${{ inputs.title-prefix }}` title prefix only.

${{ inputs.additional-instructions }}
