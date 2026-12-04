# SUR / Claude Code handoff

## Working rules
- Use Japanese for user-facing explanations. Preserve existing Japanese UI and responsive layouts.
- Begin with read-only inspection of the repository. Treat existing code and tests as the source of truth; confirm historical requirements against implementation.
- This is a development branch, not a production release. Never merge to main, deploy, change live database/auth/storage, or send notifications without explicit approval.
- Do not expose personal information, tokens, service-role keys, environment values or real medical records. Use synthetic test data only. Never commit secrets.
- Keep changes small and scoped; preserve unrelated behavior and existing records. Document changes, tests, and known limitations.
- Inspect deployment workflows before pushing further branches. Do not assume a branch is isolated from automated deployment.

## Initial orientation
- Inspect index.html, repository assets, migrations and any build/deployment configuration actually present.
- Establish a baseline, identify dependencies, map authentication and data flows without touching live records.
- Review existing roles, access restrictions and server-side enforcement. UI hiding alone is not authorization.
- Verify current workflow and UI behavior before changing implementation.
- Propose a local/staging test method (mocked or isolated backend) before editing.
- Record the base revision and changed files. Review diffs and test results before requesting approval for release.

## First task
Perform a read-only project inventory and report: architecture, entry points, dependencies, current behavior, test approach, deployment risks, and required configuration names (not values). Do not edit production code or access live data.
