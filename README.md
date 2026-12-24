# renovate-config

The dependency update rules my repositories share, as a [Renovate](https://docs.renovatebot.com)
preset. A project points at this repository and adds only its own exceptions, so a rule changes once
for every project.

## Use it in a project

1. Add `renovate.json` at the root of the project:

   ```json
   {
     "$schema": "https://docs.renovatebot.com/renovate-schema.json",
     "extends": ["github>jeffzi/renovate-config"]
   }
   ```

2. Add the repository to the [Renovate app](https://github.com/apps/renovate).

3. Turn on Dependabot alerts and security updates. This preset turns Renovate's own security fixes
   off, because Renovate cannot fix a package that `package.json` does not name:

   ```bash
   gh api -X PUT repos/{owner}/{repo}/vulnerability-alerts
   gh api -X PUT repos/{owner}/{repo}/automated-security-fixes
   ```

The pull request notes tell you to run `task update-mise-lock`, a task that a project with a
`mise.toml` needs to define.

## What it does

Every Monday morning (UTC), Renovate opens one pull request for the minor and patch updates of npm
packages and mise tools, and one for GitHub Actions. Majors come in separate pull requests, except
that Renovate groups the related packages its recommended presets name, such as `@commitlint/*`. A
release waits 3 days before Renovate proposes it.

| Dependency              | Update inside the range          | New major                                                                                   |
| ----------------------- | -------------------------------- | ------------------------------------------------------------------------------------------- |
| Development and runtime | Changes `package-lock.json` only | Replaces the range                                                                          |
| Peer                    | Changes `package-lock.json` only | Replaces the range and drops the previous major: labeled `breaking`, release it as breaking |
| npm `overrides`         | Raises the range                 | Replaces the range                                                                          |

Three things in `mise.toml` follow their own rules:

- **Majors of `aqua:` tools, and of `pypi:owner/repo` tools built from a GitHub tag**, appear on the
  Dependency Dashboard only. Tick the box to open the pull request, then run `task update-mise-lock`
  on its branch before merging.
- **`min_version`**, the mise release itself, is updated at most once a month, on the first.
- **`node`** never gets a new major. The pull request for a new `@types/node` major says to raise it
  by hand.

## Add an exception

Write the rule in the project's `renovate.json`, next to `extends`. Project rules apply after the
shared ones, so they win:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>jeffzi/renovate-config"],
  "packageRules": [
    {
      "description": "Say why the exception exists.",
      "matchPackageNames": ["some-package"],
      "matchUpdateTypes": ["major"],
      "enabled": false
    }
  ]
}
```

### A `file:` dependency outside the repository

A dependency such as `"my-lib": "file:../my-lib"` makes every npm security run of Dependabot fail,
because Dependabot cannot fetch the folder. Add a `.github/dependabot.yml` that ignores it.
`open-pull-requests-limit: 0` leaves version updates to Renovate and does not limit security
updates:

```yaml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 0
    commit-message:
      prefix: "build(deps)"
    ignore:
      - dependency-name: "my-lib"
```

## Change a rule

Edit `default.json`. Every project uses the new version on Renovate's next run. Check it first:

```bash
npx --yes --package renovate@45 -- renovate-config-validator --strict --no-global default.json
```
