# Product vision

Everyone should be able to ship hardened applications and infrastructure
without becoming a systems security engineer or depending on a security vendor.

RAEShield is in design. Its purpose is to help people use what they know
about their systems to keep them secure.

## You know your system best

A developer knows which files a backup service needs to restore your data.
A researcher knows which tools may write to the lab's records.
An administrator knows when a critical service can safely stop.

Each knows something that a general security tool may have no way to learn.
That knowledge gives them a way to protect the system without having to
predict every way a person or an AI agent might cause harm.

Game developers use this principle in anti-cheat rules. A game knows which
moves are possible even when each input looks valid.

A backup service faces a similar problem. A file from last year looks
like a candidate for deletion when disk space runs low. The service knows
that the latest backup still depends on it.

The rule is to preserve the last working backup. It applies whether a
person, a cleanup script or an AI agent asks to delete the file.

## Context is your advantage

The service can check each deletion request against its backup records.
The host can block other processes from deleting those files directly.
The operator can get an alert if a policy change puts many backups at risk.

RAEShield brings these protections together in one open-source platform.
The design lets teams build protection into new software and add it to
systems they already run.

- Developers use a shared software development kit (SDK) to check
  sensitive actions and detect misuse with data from the application.
- Administrators can apply protection profiles to existing software
  without changing its code.
- A host agent uses kernel controls and drivers to protect processes,
  files and settings. It enforces policy locally, even offline.

RAEShield works without OpenRAE or a sandbox. Its rules complement
endpoint detection and response (EDR) and AI detection and response (AIDR).

Teams can integrate RAEShield with their existing DevOps, observability,
and security tools. They keep control of their policies and can enforce
them locally without relying on those integrations.

[Documentation](../index.md) · [Requirements](../architecture/requirements.md)
