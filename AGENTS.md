# AGENTS.md

**overpressure/.github** holds the GitHub organization `overpressure`'s profile and its default community files.
GitHub shows `profile/README.md` on the organization's page, and these files in every repository of the
organization that has none of its own: `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`, `.github/FUNDING.yml`.
`GOVERNANCE.md` (teams, reviews, who tags releases, how a headset joins) and `THIRD-PARTY-CONTENT.md` (what the
project publishes and what it never helps with) are the organization's rules, linked from the other repositories.
This `AGENTS.md` is only for working on these files: GitHub passes no `AGENTS.md` on to other repositories.

The project's rules for issues, documents, code and changes:
[conventions](https://github.com/overpressure/overpressure/blob/main/docs/develop/conventions.md).

## Setup and commands

Plain Markdown, nothing to build. From the repository root, with a checkout of overpressure as `OVERPRESSURE`:

```sh
python OVERPRESSURE/scripts/check-docs.py --repo .              # relative links, AGENTS.md and CLAUDE.md
python OVERPRESSURE/scripts/check-private.py --repo . --history # nothing private in any commit
```

CI also checks every link, external ones too, with lychee.

## Layout

- `profile/README.md`: the organization's page: one row per repository, the supported headsets, where issues
  and chat go. A new repository or headset gets its row here.
- `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`, `.github/FUNDING.yml`: the defaults every repository without its
  own shows, so they speak for the whole organization and link repositories by GitHub URL.
- `GOVERNANCE.md`: teams, reviews, releases, the organization's settings, a new headset joining.
  `THIRD-PARTY-CONTENT.md`: licenses, DRM, stores and other people's files.
- `.github/workflows/ci.yml`: links and private data.

## Hard rules

- **These files speak for every repository.** Keep them true for all of them, short and in the organization's
  voice; what only one repository needs goes into that repository.
- **Governance follows the organization's real settings** (teams, rulesets, CODEOWNERS): a change to
  `GOVERNANCE.md` describes a change an owner makes in the settings, never the other way round.
- **Nothing that gets around a license, DRM or a store**, and no one else's files or links to them
  ([THIRD-PARTY-CONTENT.md](THIRD-PARTY-CONTENT.md)). Security reports stay private ([SECURITY.md](SECURITY.md)).

## Changes

A branch and a pull request against `main`, titled as a conventional commit; merged by rebase or squash once `ci`
(links, private data) passes and `core` approved ([GOVERNANCE.md](GOVERNANCE.md#reviews),
[conventions](https://github.com/overpressure/overpressure/blob/main/docs/develop/conventions.md#changes)).
