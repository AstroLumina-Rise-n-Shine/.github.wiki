# Organization governance

This page records the shared defaults for repositories in the
`AstroLumina-Rise-n-Shine` organization and the reason those controls are
currently managed per repository.

## How policy is applied

An organization-level repository ruleset would be the natural single source
of truth. The organization's current GitHub plan does not support that
feature: the organization ruleset API returns `403 Upgrade to GitHub Team`.
Therefore, equivalent `Production` rulesets and repository settings are
applied and checked individually. If the plan changes, these settings can be
migrated to an organization-level ruleset.

```mermaid
flowchart TD
    A["Change proposed on a feature branch"] --> B["Open pull request to main"]
    B --> C["Repository CI and security checks"]
    C --> D{"Review and checks complete"}
    D -->|approved by maintainers| E["Merge using an allowed method"]
    D -->|needs work| A
    E --> F["Protected main branch"]
    F --> G["Merged branch is deleted automatically"]
    H["Production ruleset per repository"] -. "same baseline" .-> B
    I["Organization rulesets unavailable<br/>on current plan"] -. "why per-repo" .-> H
```

## Repository defaults

The organization repositories use a consistent baseline:

- Wiki and Issues are enabled; Projects are disabled.
- Feature changes target `main` through a pull request.
- Merge, squash, and rebase are allowed.
- Source branches are deleted after merge.
- The active `Production` ruleset applies to `main`; it prevents branch
  deletion and force pushes and requires pull requests.
- The `Production` ruleset does not currently name required CI status checks
  or require an approval count. A green workflow run is useful evidence, but
  the ruleset itself does **not** make that status a merge prerequisite.
- `AstroLumina-Frontend` additionally protects `develop` with a `Develop`
  ruleset.

Ruleset changes should be reviewed against the real default branch and current
workflow check names before enabling any required checks. A check name that
does not match the emitted GitHub status can block every merge.

## Security controls

The following repository security settings are enabled across the
organization's repositories:

- Dependabot vulnerability alerts and security updates;
- secret scanning and push protection.

Code scanning is provided by repository workflows such as CodeQL, Semgrep,
and Trivy where applicable. The workflows and their required permissions live
in each repository's `.github/workflows/` directory; security settings do not
replace code review or pipeline validation.

## Profile repository

The organization profile is rendered from
[`profile/README.md`](https://github.com/AstroLumina-Rise-n-Shine/.github/blob/main/profile/README.md)
in the `.github` repository. Keep that file as profile content; it is not
project documentation and should not be replaced by a generic Wiki pointer.

## Related

- [AstroLumina-Utils Wiki](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Utils/wiki)
  — local workspace scripts, including repository fetch-prune and stale
  branch cleanup.
- [GitHub organization rulesets documentation](https://docs.github.com/en/organizations/managing-organization-settings/managing-organization-rulesets/about-rulesets)
  — organization-wide rulesets when the plan supports them.
