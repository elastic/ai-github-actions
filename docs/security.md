# Security considerations

This page summarizes key guidance. For the full policy and examples, see https://github.com/elastic/ai-github-actions/blob/main/SECURITY.md.

## Key practices

- Restrict triggers with `author_association` checks for issue and comment events.
- Use minimum `permissions:` and prefer `contents: read` to prevent unintended pushes.
- Treat user-controlled text as untrusted and avoid interpolating it into shell commands.
- Review action pinning guidance and consider SHA pinning for production use.

## Claude dogfood containment

Legacy `@claude` dogfood workflows are disabled in Actions settings and hard-blocked with always-false job gates (non-constant repository sentinels; `if: false` fails actionlint `if-cond`). Floating major tags `v[0-9]` are protected by a repository tag ruleset without an Actions-bot bypass. See [SECURITY.md](https://github.com/elastic/ai-github-actions/blob/main/SECURITY.md#claude-dogfood-containment-2026-12) for the GH-AW `mention-in-pr` assessment.
