---
published: false
---

# Rights for applications and their components

In this proposed design, the backup interface can request a backup.
Only the backup service can change the catalogue.
The two components can use the same account.

## Who grants rights

The developer lists the components and the rights each component needs.
The host owner or an authorized delegate accepts or refuses the proposal
before the first start. The owner sets the limits of each delegate's
authority. Installation alone gives no rights.

A grant is an approved rule for one component of one application on the host.
It specifies the action, the target resource and any conditions for access.
A grant to change a file gives no right to change the rule for that file.

For example, the owner approves these two grants for the backup application.

| Application | Component | Action | Resource |
| --- | --- | --- | --- |
| Backup | Interface | Request a backup | Backup service |
| Backup | Service | Write | Backup catalogue |

## How the host checks a request

The host assigns each application a separate identity at approval.
Its profile links each component to approved code and a way to start it.
For example, the host can start each service through a separate,
protected service entry. Two entries can start the same executable.

At launch, the host agent checks which entry started the process and
which code it runs. The operating system supplies this evidence.
The agent links the process to the application and component in the
matching profile. It checks the link again if the process changes code.
The account, publisher and names in the request cannot establish this link.
If the evidence fits more than one component or none, the agent denies access.

The agent checks the actual target of the action.
Two paths to the same file refer to one resource.
If the agent cannot identify the caller or target with certainty, it denies access.
The agent checks the application, component, action and target against
the same grant in the active policy.
If no grant matches or a required condition is unknown or false,
the agent denies the action.

## Data flow on the host

The host agent treats proposals and requests as untrusted data.
It checks the authority of the approver before it changes the active policy.

```text
Outside the agent                  | Host agent and protected policy
Developer --- proposed profile --> | Proposal check
Owner or delegate --- decision --> | Proposal check
                                   | Active policy -- profiles --> Proposal check
                                   | Proposal check -- approved change --> Active policy
                                   |
Application -- requested action -> | Access check
Operating system -- process and    |
                    target data -> | Access check
                                   | Active policy -- grants --> Access check
Host control <--- allow or deny -- | Access check
```

The active policy stores the profiles and grants.
The host control applies the decision to the requested action.
The design assumes a trusted operating system and boot process.
A compromised service can still use its own grants.

## Example decisions

In this example, the editor and the backup application run on the same host.
All the processes use the same account. Each application has a component
called Service. Only the two grants above apply to these requests.

| Application | Component | Action | Resource | Decision |
| --- | --- | --- | --- | --- |
| Backup | Interface | Request a backup | Backup service | Allow |
| Backup | Interface | Write | Backup catalogue | Deny |
| Backup | Service | Write | Backup catalogue | Allow |
| Editor | Service | Request a backup | Backup service | Deny |
| Editor | Service | Write | Backup catalogue | Deny |

The agent checks the backup request and the catalogue write separately.
The service chooses the catalogue entry for the backup.
It rejects requests that specify a direct edit to the catalogue.

To check the result, close the interface after the service accepts the job.
Verify that the service completes the backup and adds the correct entry.
After each denied write, verify that the catalogue has not changed.

## When a proposal claims another application's resources

The agent checks proposed changes against the resources and rules in
the active profiles. A claim asks for control of a resource or its rules.
Permission to use a file gives no authority to take control of it.

Suppose the editor requests access to its own settings and also claims
the backup catalogue under another path. The agent rejects the entire
proposal. It does the same if the editor tries to replace a backup rule.
The editor gets no new rights, even for its own settings.

Both applications keep their current grants and rules.
The backup service can still update the catalogue.
The editor can still use the files its existing grants cover.
If the owner declines a proposal or approval stops before activation,
the current policy also stays in effect.

## Design basis

- [Requirements AP-01 and AP-07](requirements.md#define-and-approve-rules)
- [Component roles (J01)](journeys.md#ship-a-protected-application-j01)
- [Host approval (J07)](journeys.md#approve-protection-on-a-host-j07)
- [Limits of host protection](scope.md#limits)
- [NIST SP 800-162, access decisions](https://csrc.nist.gov/pubs/sp/800/162/upd2/final)
- [Linux credentials, subjects and objects](https://docs.kernel.org/security/credentials.html)
