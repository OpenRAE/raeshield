# RAEShield

**Anti-cheat for a world of AI agents.**

You know your application better than any EDR or AIDR solution can.
We are building RAEShield, an open-source platform for adding tamper
protection and custom detections to any application.

**Project Status: Design**

## Use cases

- **AI safety** — Prevent agents from disabling guardrails or altering audit logs.
- **Infrastructure protection** — Restrict who can stop critical services or change their configuration.
- **Backups** — Flag a surge in deletions after a change to retention policy.
- **Desktop applications** — Block unauthorized changes to plugins and update settings.

## Why anti-cheat

Game studios build anti-cheat systems because they know which moves are
impossible in their games. You know which actions put your application at risk.

An AI agent asked to free up disk space deletes old backups. It has valid
credentials and uses the approved tool. Your backup service knows the next
deletion will erase the last usable copy.

That is where RAEShield fits. Require separate approval for that deletion.
Protect the service that enforces the rule. Alert on attempts to disable it.

## What we are building

- **Kernel controls and drivers** protect processes, files and configuration.
- **A tamper-resistant host agent** enforces policy locally, even offline.
- **Protection profiles** let administrators secure existing applications without code changes.
- **A cross-platform SDK** lets developers define policies and detections using application data.
- **Security integrations** send alerts to the tools your team already uses.

RAEShield complements endpoint detection and response (EDR) and AI detection
and response (AIDR). Neither is a dependency.

## RAEShield and OpenRAE

[OpenRAE](https://github.com/OpenRAE) provides tools to describe and run
digital worlds. Our goal in OpenRAE is to protect the runtime, evaluators
and evidence recorders from tampering. RAEShield runs independently of
the runtime and has no OpenRAE dependencies.

## Documentation

[Product vision](docs/explanation/product-vision.md) ·
[User journeys](docs/architecture/journeys.md) ·
[Requirements](docs/architecture/requirements.md) ·
[All docs](docs/index.md)

## Get involved

[Share a use case](https://github.com/OpenRAE/raeshield/issues/new/choose)
or read the [contributing guide](CONTRIBUTING.md).

[Support](SUPPORT.md) · [Report a vulnerability](SECURITY.md) ·
[Code of conduct](CODE_OF_CONDUCT.md) · [Maintainers](MAINTAINERS.md) ·
[MIT license](LICENSE)

[<img src="https://autarchy.ai/icon.svg" width="18" height="18" alt=""> Autarchy](https://autarchy.ai/) sponsors the development of RAEShield.
