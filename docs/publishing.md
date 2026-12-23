# Publishing

A version tag such as `v0.1.0` publishes the package `Sightlines` to nuget.org, through [publish.yml](../.github/workflows/publish.yml). The version comes from the tag.

[Trusted Publishing](https://learn.microsoft.com/nuget/nuget-org/trusted-publishing) is used, so no API key is stored. The publish job gets a short-lived GitHub OIDC token and exchanges it for a nuget.org key that is valid for one hour. It runs no code of the repository: earlier jobs build and test the package and hand it over. Before the login, the job compares the ID and the version in the package with the tag.

## One-time setup

Do all of this before the first tag: a run that finds no environment `nuget` makes one without any protection.

1. On nuget.org, in the user menu under **Trusted Publishing**, add a policy:

   | Field | Value |
   |---|---|
   | Policy name | `sightlines` (any text) |
   | Package owner | your own nuget.org account |
   | Repository Owner | `shazmodan` |
   | Repository | `sightlines` |
   | Workflow File | `publish.yml` (the file name only) |
   | Environment | `nuget` |
   | Scope | new packages and new versions |
   | Package or glob pattern | `Sightlines` (exactly, without `*`) |

2. On GitHub, under **Settings → Environments**, create the environment `nuget`: allow only **tags** that match `v*`, add `shazmodan` as the required reviewer, leave **Prevent self-review** off (or the owner cannot approve a release), do not let administrators bypass the rules, and add a secret `NUGET_USER` with the nuget.org profile name (not the email address).
3. Under **Settings → Rules → Rulesets**, add an active tag ruleset for `v*` with **Restrict creations**, **Restrict updates** and **Restrict deletions**. Put only the repository admin role on its bypass list, and give nobody else that role: with an empty list the owner cannot push a tag either.

The approval matters because nuget.org trusts whatever `publish.yml` the tagged commit has. Whoever can push a tag could tag a commit whose workflow skips the checks.

## Release

1. Choose a commit on `main` whose CI is green, and tag it:

   ```
   git tag -a v0.1.0 -m "sightlines 0.1.0" <commit>
   git push origin v0.1.0
   ```

2. The tests run again, on Windows and Linux.
3. Look at the commit that the page of the run shows, not only at the tag, which can be moved after the run started. Then approve the run, within 30 days.

After the package is pushed, the workflow makes a GitHub release with it. A version on nuget.org can be unlisted but never replaced, so every release needs a new version.
