# Agent instructions

- Use `OpenRAE/raeshield` for all GitHub, issue, and pull request operations.
- Base work on `dev`. Do not merge into `dev` or `main`.
- Follow [CONTRIBUTING.md](CONTRIBUTING.md). Sign off each commit, and use a Conventional Commit pull request title.
- Do not edit `CHANGELOG.md` or the version. release-please owns them.
- Pin each GitHub Action to a full commit SHA. Give each job only the permissions that it needs.
- When you add the first code, follow "Add the first code" in [CONTRIBUTING.md](CONTRIBUTING.md#add-the-first-code).
- Never commit a credential. See [MAINTAINERS.md](MAINTAINERS.md#manage-the-repository-credentials).
- Ground Control reads `.ground-control.yaml` and `.gc/plan-rules.md`.
