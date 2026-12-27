# Scope of application protection

The RAEShield design addresses two risks on a host. A caller can misuse
an allowed operation. Another process can tamper with the application
that checks it.

## Who controls what

The host owner decides which applications, resources and actions the rules
cover. An application publisher can propose rules. Only the owner or a
delegate can approve them.

The application supplies facts about its work. For example, a backup
service knows which files a restore needs. A host rule can restrict who
writes those files. It cannot tell whether the backup will restore.

RAEShield enforces the approved rules, detects specified events and
protects its own controls and records. The owner decides which data
leaves the host. The receiving system controls its copies.

## Limits

- Local enforcement relies on the host's kernel and boot process.
  It cannot protect against someone who replaces either one.
- A compromised component can still use its granted rights. The host
  cannot verify facts that only that component supplies.
- Rules apply to people, scripts and agents alike. RAEShield does not
  decide their intent or judge the quality of their work.
- Local protection requires no sandbox, OpenRAE runtime or external
  security service. It does not provide general workload isolation.

[User journeys](journeys.md) · [Requirements](requirements.md)
