# A-007 Settings Path Boundary Lab

Owned disposable GitHub Actions lab for validating whether `anthropics/claude-code-action@v1` copies a workflow-configured settings file from the checked-out workspace into `~/.claude/settings.json` after the PR config restore step.

No real Anthropic credentials are used. The workflow uses a fake Claude executable and a dummy auth string.

Expected PR-branch behavior:

- `.claude/settings.json` remains protected by the action's restore path.
- `.github/claude/settings.json` is read from the checked-out PR branch.
- `~/.claude/settings.json` contains the harmless PR marker after the action setup phase.

