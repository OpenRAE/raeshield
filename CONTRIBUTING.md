# Contributing

## Before you open a pull request

- Open an issue first. Give it acceptance criteria.
- Base the pull request on `dev`. `main` holds the released code.
- Use a [Conventional Commit](https://www.conventionalcommits.org/) title, for example `fix: reject an empty path`.
- Write `Closes #<issue>` in the description. A workflow closes the issue after the merge into `dev`.

## Set up

Install Git and [pre-commit](https://pre-commit.com/). Then run these commands:

```shell
git clone https://github.com/OpenRAE/raeshield.git
cd raeshield
git switch dev
pre-commit install
```

The hooks block secrets, binary files, and unsafe workflow files.

## Write and check documentation

Follow the [documentation style guide](docs/reference/documentation-style-guide.md).
Start with the [personas](docs/architecture/personas.md) and
[user journeys](docs/architecture/journeys.md) when you change the design.
Keep existing IDs. Give each [requirement](docs/architecture/requirements.md)
a user need and a check.

Install [Vale](https://vale.sh/). CI uses version 3.9.1.
The `.vale.ini` file selects the [OpenRAE/doc-tools](https://github.com/OpenRAE/doc-tools/tree/v0.1.1) style.
Run the checks from the repository root. Include each Markdown file you changed.

```shell
vale sync
vale README.md CONTRIBUTING.md docs/architecture/*.md
```

For the Simplified Technical English check, use the
[doc-tools installation guide](https://github.com/OpenRAE/doc-tools/blob/v0.1.1/docs/how-to-install.md).
Run `tools/ste-lint.sh` from that package with the same file paths.

## Publish documentation

Keep the [documentation index](docs/index.md) current. Use relative links
to Markdown files inside `docs/`. CI builds the site on pull requests.
A push to `main` publishes the checked site to
[GitHub Pages](https://openrae.github.io/raeshield/).
Keep personas and user journeys in the repository. The site excludes
those files in [the Pages configuration](docs/_config.yml).

## Build and test

RAEShield has no source code yet, so there is nothing to build or test.
The `.gitignore` file prepares the repository for Rust.

CI runs the checks on each pull request to `dev` or `main`, and again after each merge.
The `tests`, `fuzz`, and `mutation` checks pass only while the repository has no code.

A change needs tests when it adds or changes the behavior of code.
A bug fix needs a test that fails without the fix.
A change to documentation or comments does not need tests.

### Add the first code

The change that adds the first code must also do these tasks:

- Replace the `code` job in `.github/workflows/ci.yml` with real tests, fuzzing, and mutation testing. Keep the check names.
- Add the language to `.github/workflows/codeql.yml` and to the required checks in the branch rulesets.
- Add the source directories to `sonar-project.properties`.
- Change `release-type` in `release-please-config.json` to the type for the language.
- Add the build and test commands to this file, and set `test_command` in `.ground-control.yaml`.

## Sign off your commits

Each commit in a pull request must have a `Signed-off-by` line.
The line is your statement, under the [Developer Certificate of Origin](https://developercertificate.org/),
that you have the right to submit the work. Read the certificate before you sign off.

Use the `-s` option to add the line with your configured Git name and email:

```shell
git commit -s
```

The line has this form:

```text
Signed-off-by: Your Name <you@example.com>
```

GitHub adds the line to commits that you make in its web interface.
The `sign-off` check does not examine commits that are already on `dev` or `main`.
It examines merge commits. To merge `dev` into your branch, use `git merge --signoff origin/dev`.
To add the line to the commits of your branch, rebase the branch and push it again:

```shell
git rebase --signoff origin/dev
git push --force-with-lease
```

## Required checks

| Check | `dev` | `main` |
| --- | --- | --- |
| `pre-commit` | Required | Required |
| `title-guard` | Required | Required |
| `docs` | Required | Required |
| `tests` | Required | Required |
| `Analyze (actions)` and `CodeQL` | Required | Required |
| `dependency-review` | Required | Required |
| `sign-off` | Required | Required |
| `maintainer-gate` | Required | Required |
| `sonar` | Reported | Required |
| `fuzz` | Reported | Required |
| `mutation` | Reported | Required |
| `secret-scanning-alerts` | Not run | Required |
| `code-scanning-alerts` | Not run | Required |

The `maintainer-gate` check passes when `Brad-Edwards` is the author or approves the pull request.

These findings block a merge:

| Finding | `dev` | `main` |
| --- | --- | --- |
| Dependency with a known vulnerability | Low severity or higher | Low severity or higher |
| CodeQL security alert | High severity or higher in the change | Any open alert |
| Other CodeQL alert | Error in the change | Any open alert |
| Secret scanning alert | Not checked | Any open alert |

## Merges and releases

A pull request into `dev` uses a squash merge or a merge commit.
If a commit has no verified signature, use a squash merge, because `main` requires signed commits.
A pull request from `dev` into `main` uses a merge commit.

[release-please](https://github.com/googleapis/release-please) reads the commits on `main` and keeps a release pull request open.
The merge of that pull request creates the version tag and the release.
Versions are below `1.0.0`. A breaking change or a `feat` change increases the minor version, and a `fix` change increases the patch version.
