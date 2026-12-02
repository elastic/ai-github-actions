# Releasing

## Version Tags

This repository uses semver tags with floating major version tags:

- **Semver tags** (`v0.1.0`, `v0.2.0`, `v1.0.0`) — Immutable, point to specific commits
- **Major version tags** (`v0`, `v1`) — Floating; intended to track the latest semver in that major, but may lag when the tag ruleset blocks the release bot (see below)

Users can reference actions using:
- `@v0.1.0` — Exact semver (recommended while floating majors need a manual move)
- `@<commit-sha>` — Full commit SHA (maximum security)
- `@v0` — Floating major; may still point at an older release until an org admin updates it

See [SECURITY.md](SECURITY.md#action-pinning) for security considerations around tag vs SHA pinning.

## Creating a Release

1. Ensure all changes are merged to `main`
2. Run:

```bash
make release VERSION=0.2.0
```

This will:
1. Validate the version format (semver)
2. Check that the tag doesn't already exist
3. Create and push the tag `v0.2.0`
4. Trigger the [release workflow](.github/workflows/release.yml), which:
   - Creates a GitHub release with auto-generated notes
   - Attempts to update the floating major tag (`v0`) to point to this release

### Floating major tags and the tag ruleset

A repository tag ruleset protects floating majors matching `refs/tags/v[0-9]` (create, update, delete). Bypass is **organization admins only**. The release job runs as `github-actions[bot]` with `GITHUB_TOKEN`, so the automatic major-tag force-push is **expected to fail** until releases use a dedicated GitHub App (or an org admin moves the major tag by hand).

Semver tags such as `v0.2.0` are not covered by that pattern and can still be pushed.

You can also create a release manually:

```bash
git tag v0.2.0
git push origin v0.2.0
```

Then, if needed, an organization admin updates the floating major:

```bash
git tag -fa v0 v0.2.0 -m "Release v0.2.0"
git push origin v0 --force
```

## Version Bump Guidelines

- **Major** (`v0` → `v1`): Breaking changes to action inputs/outputs or behavior
- **Minor** (`v0.1` → `v0.2`): New features, new actions, non-breaking changes
- **Patch** (`v0.1.0` → `v0.1.1`): Bug fixes, documentation updates, prompt improvements
