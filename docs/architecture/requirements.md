# Application protection requirements

These are proposed requirements. RAEShield has no implementation yet.

## Scope

The host owner or an authorized delegate decides which rights to grant.
A policy defines who can act on a resource and under which conditions.
A profile applies these rules to a specific application.

Local protection assumes a trusted operating system and boot process.
Check each claim on the stated host configuration. Test other users,
processes under the same account, administrators subject to policy and
compromised clients separately. Check the final state after each allowed
or denied action.

Linux is the first target. Windows and macOS need separate results.

## Define and approve rules

| ID | Required outcome | Acceptance check |
| --- | --- | --- |
| AP-01 | Developers can assign distinct rights to parts of one application. | The interface can request a backup. Only the service can change the catalogue. |
| AP-02 | Administrators can protect existing software without changing its code. | Apply a profile to an unmodified editor. A user can save a document but cannot change protected settings. |
| AP-03 | A rule can depend on current application data. | Cleanup removes an unused file. It keeps a required file, even when both have the same age. |
| AP-04 | Missing data cannot satisfy a condition for access. | With the catalogue unavailable, cleanup leaves the last backup intact. |
| AP-05 | Authors can set an alert for a sequence of allowed actions. | Set a threshold of ten deletions in a minute after a policy change. The tenth triggers an alert. All ten complete. |
| AP-06 | Owners can check the source, version and scope of an application or policy before approval. | An altered copy fails verification. Declining the original grants no rights. |
| AP-07 | Grants apply only to approved resources and actions. | One application cannot claim another's files or change its rules. |
| AP-08 | Reject a change if a required rule is invalid, conflicts with another rule or lacks host support. | The administrator sees the affected rule and reason. The prior policy remains active. |
| AP-09 | Authors can check a proposed change against normal work before it takes effect. | A test identifies a newly blocked job. The active policy still permits it. |

## Enforce protection

| ID | Required outcome | Acceptance check |
| --- | --- | --- |
| AP-10 | Only approved releases and dependencies can act in a protected role. | The approved service starts. An unapproved plugin, script or replacement executable cannot gain its rights. |
| AP-11 | Process controls distinguish callers even under the same account. | An unauthorized peer cannot stop, suspend or debug the service or write to its memory. An operator can restart it. |
| AP-12 | Rules protect code, settings and data across stops and restarts. | While the service is down, an unauthorized change or replacement of a startup file fails. |
| AP-13 | Rules cover direct access and actions through other processes. | A denied deletion also fails through a helper or direct file access. The file remains usable. |
| AP-14 | Approval applies to the requester, action, target and terms the approver reviewed. | Changing the retention period or the backup set requires new approval. A requester cannot approve their own exception. |
| AP-15 | A delegate cannot extend a grant. Withdrawal or expiry ends its use. | After expiry or early withdrawal, both the agent and its helper lose the right to restart the service. |
| AP-16 | Rules apply before protected code runs and remain in force offline. | After an offline reboot, the first launch uses the approved rules without a remote decision. |
| AP-17 | Applications cannot weaken their own protection or the protection of the host agent. | An updater cannot stop the host agent, change its policy or remove another application's protection. |

## Operate and investigate

| ID | Required outcome | Acceptance check |
| --- | --- | --- |
| AP-18 | Users can tell whether a request succeeded, failed or awaits approval. | The user can refer a denial to support. A pending request takes no effect until approval. |
| AP-19 | Records link decisions and changes to the actor, action, target, time and policy version. | An analyst traces an alert to its events and a later rule change to its approver. |
| AP-20 | Records distinguish a decision from an observed change or recovery. | A denied stop and a stop followed by a restart have distinct records. No outcome is inferred from a request alone. |
| AP-21 | Protected tools and their records stay under separate control from the client. | An agent without a sandbox can submit work but cannot stop the recorder, change the evaluator or erase the record. |
| AP-22 | Authorized reviewers can inspect records after shutdown and identify known interruptions. | After a recorder restart, the reviewer finds the last confirmed event and the time recording resumed. |
| AP-23 | Operators can select the events, health data and fields sent to existing tools. | An alert omits private file contents. The monitoring tool receives only health data. |
| AP-24 | Loss of an external tool leaves local enforcement intact. | With delivery offline, the rule still blocks the action. The operator sees delivery failure and later recovery. |
| AP-25 | Operators can stop affected work and restore it without disabling other protections. | An authorized stop and restart affect one service. Another service stays protected throughout. |
| AP-26 | Owners can set how to handle loss of a required control for each application. | The same fault stops one service and allows another to continue, as each policy directs. Both record the fault. |

## Deploy and maintain

| ID | Required outcome | Acceptance check |
| --- | --- | --- |
| AP-27 | Teams can check compatibility and measure the cost of protection. | With existing security tools active, compare task results, startup time and resource use before and after protection starts. |
| AP-28 | Deployment tools can apply approved changes and check the active version per host. | A retry leaves updated hosts unchanged. An offline host has no confirmed result. A pending restart remains visible. |
| AP-29 | Application maintenance requires approval for the product, release, operation and time window. | Approval to update one product does not allow removal, a different release or use after expiry. |
| AP-30 | Operators can restore a working application and policy after a failed change. | After rollback the old service starts, reads existing data and enforces the prior rules. |
| AP-31 | Only the host owner or a delegate can update, restore or remove host protection. | After a failed update, the host administrator restores protection offline. The owner can remove it offline. |
| AP-32 | Authorized removal releases only the selected rights and resources. | Remove a product offline. Retained records and other protections stay intact. Reusing a path grants no rights. |
| AP-33 | Developers can supply rules for a specific release. Owners decide whether to accept changes in scope. | New rules reach the intended release only. Rejecting extra access leaves the old release and rules in place. |

[Documentation](../index.md)
