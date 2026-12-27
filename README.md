# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) presets for joshka's repositories.

A repository uses them from its own `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>joshka/renovate-config"]
}
```

A change here reaches every repository that extends the preset on Renovate's next run.

## Presets

[`default.json`](default.json) starts from Renovate's `config:best-practices`, then:

- waits until a release is 7 days old. Security updates don't wait.
- puts compatible updates for each ecosystem in one PR.
- merges compatible Cargo, npm and mise updates once every check passes. A person merges Docker
  updates.
- does the same for compatible GitHub Actions updates, once a month.
- gives each breaking Rust update (0.x to 0.y) its own PR, for a person to merge.
- holds major updates on the dependency dashboard until someone approves them.
- leaves toolchains pinned in workflows alone, because they usually match `rust-version`.

[`hands-off.json`](hands-off.json) merges everything once checks pass, breaking updates included. It
runs once a month, except for security updates. Use it in repositories that get little attention,
after the default:

```json
"extends": ["github>joshka/renovate-config", "github>joshka/renovate-config:hands-off"]
```

[`no-checks.json`](no-checks.json) commits updates straight to the default branch, without a pull
request, checks or a dashboard. An update can break the build unnoticed, so it's only for experiments
without CI. Use it after both of the others:

```json
"extends": [
  "github>joshka/renovate-config",
  "github>joshka/renovate-config:hands-off",
  "github>joshka/renovate-config:no-checks"
]
```

[`no-automerge.json`](no-automerge.json) makes a person merge everything. Use it in repositories
without reliable checks, after the default:

```json
"extends": ["github>joshka/renovate-config", "github>joshka/renovate-config:no-automerge"]
```

## Repositories with `actions.lock`

The default preset doesn't pin Actions to commits, because `.github/workflows/actions.lock` does
that. Set `constraints.ghActionsLock` in the repository's own config to the `gh-actions-lock`
version that its `lockfile` job installs, so that Renovate writes the same format:

```json
"constraints": { "ghActionsLock": "v0.5.1" }
```
