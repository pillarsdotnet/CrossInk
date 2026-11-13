# Forgejo setup for CrossInk

Development happens on
[Forgejo](https://forgejo.bobbalisa.org/pillarsdotnet/CrossInk); GitHub is a
read-only mirror. This directory holds the two workflows that make that work,
and GitHub never reads it.

| Workflow | Trigger | What it does |
| --- | --- | --- |
| `mirror.yml` | push to `main` | Rebuilds the `github` branch with `.forgejo` pruned from every commit, pushes it here and to `main` on GitHub. |
| `firmware.yml` | push to `main`, `v*` tags, manual | Builds all four hardware targets; attaches the `.bin` files to a Forgejo release on a tag. |

## Why `.github/` is kept in the mirror

CrossInk is a fork of an active upstream, unlike the packaging repositories
next door. `.github/workflows/` belongs to upstream and has to survive
`git merge upstream/main` without conflicting, so the mirror prunes `.forgejo`
only. The consequence is that upstream's GitHub Actions still run on the
mirror. If that ever becomes noisy, disable Actions on the GitHub repository
rather than deleting the files here.

## One-time migration

`github.com/pillarsdotnet/CrossInk` already carries history that was not
produced by `git filter-repo`, so the rewritten `github` branch will not
fast-forward onto it. The first push has to be forced, by hand, once:

```sh
git clone --branch main ssh://forgejo@forgejo.bobbalisa.org:65432/pillarsdotnet/CrossInk.git mirror-bootstrap
cd mirror-bootstrap
git filter-repo --invert-paths --path .forgejo
git push --force git@github.com:pillarsdotnet/CrossInk.git HEAD:refs/heads/main
```

Every later run of `mirror.yml` appends normally. Do not merge a commit made
directly on GitHub; cherry-pick it onto `main` here instead, or the next mirror
push fails.

## Secrets and variables

`MIRROR_TOKEN` is a **user-level** Actions secret shared by every repository
here, so this one inherits it as created — there is nothing to add per-repo.
The same two names are used by `epub-shrink`, `python-mashumaro` and
`kubuntu_bootstrap_ansible`, the other repositories that mirror without
publishing to the Debian registry.

| Name | Scope | Used by |
| --- | --- | --- |
| `MIRROR_TOKEN` | GitHub token, `repo` + `workflow`; user-level | `mirror.yml` |
| `GITHUB_TOKEN` | provided by the runner | both |

`REGISTRY_TOKEN` is deliberately absent: that is for the repositories that
upload Debian packages, and CrossInk publishes firmware to its own Forgejo
releases instead.

`firmware.yml` needs no token of its own: the release upload uses the job's own
`GITHUB_TOKEN` against this instance's API.

Optionally mirror the two variables upstream CI uses, if the built firmware
should point at your own asset hosts rather than the defaults:
`CROSSINK_ASSET_BASE_URL`, `CROSSINK_FONT_BASE_URL`.

## Remotes

Sibling repositories use `origin` for Forgejo. CrossInk keeps more, because it
tracks an upstream:

```sh
git remote add forgejo ssh://forgejo@forgejo.bobbalisa.org:65432/pillarsdotnet/CrossInk.git
```

| Remote | Points at | Purpose |
| --- | --- | --- |
| `forgejo` | `forgejo.bobbalisa.org/pillarsdotnet/CrossInk` | where development happens |
| `pillarsdotnet` | `github.com:pillarsdotnet/CrossInk` | the read-only mirror |
| `origin` | `github.com:uxjulia/CrossInk` | the fork this one follows |
| `upstream` | `github.com:crosspoint-reader/crosspoint-reader` | the project proper |

Rename `forgejo` to `origin` if you would rather match the other repositories
here; nothing in the workflows depends on the local remote names.

## The version pairing that bit us

`platform-espressif32` and PlatformIO Core each declare their own `tool-scons`,
into the *same* `packages/tool-scons` directory. If the two versions disagree
they overwrite each other on every build until the directory is unusable, and
the link step fails with `No module named 'SCons.Tool.FortranCommon'`.

| PlatformIO Core | `tool-scons` | Platform | `tool-scons` |
| --- | --- | --- | --- |
| 6.1.19 | `scons-local-4.8.1` (4.40801.0) | `55.03.37` | 4.40801.0 |
| 6.2.0 | `scons-local-4.11.1` (4.41101.0) | `55.03.312-1` | 4.41101.0 |

So the `platform =` pin in `platformio.ini` `[base]` and the core version in
every workflow must move together. Upstream tracked this as
`pioarduino/platform-espressif32` issues #529 and #526, both fixed in
`55.03.312`.
