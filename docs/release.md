# Release process

This repository uses semver tags with floating major tags. For the full release guide, see https://github.com/elastic/ai-github-actions/blob/main/RELEASE.md.

## Summary

- Prefer `@v0.1.0` (or a commit SHA). `@v0` may lag until an org admin moves the floating major under the tag ruleset.
- Run `make release VERSION=x.y.z` from `main` to create a new tag and trigger the release workflow.
- Floating majors `v[0-9]` are ruleset-protected; the release job’s automatic major-tag move may fail until an org admin (or a dedicated release App) updates the major. See [RELEASE.md](https://github.com/elastic/ai-github-actions/blob/main/RELEASE.md).
