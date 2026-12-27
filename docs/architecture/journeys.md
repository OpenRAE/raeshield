# User journeys and use cases

These use cases describe what each [user](personas.md) needs.
Each case lists the IDs of the [requirements](requirements.md) it supports.

## Define protection

### Ship a protected application (J01)

A developer lists the parts of a backup product and the work each part does.
The interface requests a backup. The service owns the catalogue.
The updater replaces the service during an approved upgrade.

The developer checks that closing the interface leaves the backup running.
Neither the interface nor another process under the same account can
change the catalogue, suspend the service or alter its memory.

AP-01, AP-10, AP-11

### Protect software without changing it (J02)

A policy author needs to protect a third-party editor. The author chooses
an existing profile or writes one for the installed version.
The author checks normal edits, a plugin update and a change to startup settings.

Users can still edit documents. Only approved plugins run. The author can
tell when a rule needs information the editor does not supply.

AP-02, AP-04, AP-08, AP-10, AP-12, AP-33

### Use facts known to the application (J03)

A developer needs to preserve the last working backup. The latest
backup still needs an old file. A cleanup request includes that file.

The service removes unneeded files and retains the required file.
Another process cannot delete the file directly.
If the service cannot read the catalogue, it leaves the file in place.

AP-03, AP-04, AP-13

### Detect misuse across several actions (J04)

A policy author tests a new alert against a scheduled cleanup and a surge
in deletions after a policy change. Only the second case triggers the alert.
Both jobs finish.

The author shares the rule across hosts, adjusts it after a false alarm
and retires it when the job ends. The backup software stays at the same
version. The analyst can still trace an old alert to the rule in use then.

AP-05, AP-09, AP-19, AP-28, AP-34

### Supply rules with a release (J05)

A developer changes the files a service needs. A release engineer ships the
revised rules with the new version. The host administrator checks the
additional access before approving the update.

An older installation keeps its current rules. If the administrator rejects
the change, the new release gains no access.

AP-06, AP-08, AP-33

## Adopt and configure

### Decide whether to deploy (J06)

A release engineer sets limits for startup time, request delay, CPU use
and memory use. The engineer runs the same workload with and without
protection on each target system. Existing security tools stay active.

The engineer checks that normal work succeeds, denied actions fail and
each tool still performs its checks. A host that misses a limit or lacks
a required control fails the release check.

AP-08, AP-27, AP-35, AP-36

### Approve protection on a host (J07)

The host owner decides who may install protection and approve policies.
The administrator checks the source of the protection software before
installation and reviews the rights each application requests.

The administrator accepts or declines the request before the first start.
A second application asks to manage the first application's files.
The administrator can refuse that claim without disturbing the first application.

AP-06, AP-07, AP-16, AP-31

### Change a rule safely (J08)

A vendor update permits a support tool to stop a service.
The organization reserves that right for operators. A local administrator
asks for an exception.

The administrator needs to see which rules conflict and who can resolve
the conflict. The current rules stay in force until an authorized change
passes review. The operator checks the result and any pending restart.

AP-08, AP-09, AP-14, AP-19, AP-28

### Apply a change across hosts (J09)

A release engineer uses the team's deployment process to apply an approved
change to a group of hosts. One host is offline. Another lacks a required
control.

The engineer can distinguish success, failure and hosts with no result.
The engineer retries only the affected hosts and verifies the active version.

AP-28

## Use protected software

### Complete a task that needs approval (J10)

A user requests a shorter retention period. The designated approver checks
the affected backups and grants or denies the change. The user learns the
outcome and can continue unrelated work.

Approval for one set of backups leaves every other set unchanged.
A denied request gives the user enough information to seek help.

AP-14, AP-18

### Delegate work to an agent (J11)

An operator with authority to delegate lets an AI agent restart one service
during a maintenance window.
The agent can complete the task but cannot grant itself more time,
disable the guardrail or change the audit record.

The operator can withdraw permission early. After withdrawal or expiry,
the agent and its helpers can no longer use that permission.

AP-13, AP-15, AP-17, AP-21

### Protect research tools (J12)

A researcher lets an agent submit work while a separate tool records it.
The researcher needs the recorder, evaluator and their records to remain
under separate control, even without a sandbox.

The researcher can close the application under study and still review
the records. If the recorder stops, the researcher needs the last confirmed
record and the time recording resumed.

AP-21, AP-22

### Run a critical service offline (J13)

A service operator loses network access. The service continues local work
under its approved rules. The host restarts while still offline.

The operator verifies that the rules apply before the service resumes.
Files and startup settings stay protected while the service is stopped.

AP-12, AP-16, AP-24

## Investigate and recover

### Connect existing tools (J14)

An operator sends service health data to an observability tool.
A security analyst sends selected events to an incident queue.
They check what leaves the host and exclude private application data.

If either destination fails, local protection continues. The operator
can tell which deliveries failed and check that delivery resumes.

AP-23, AP-24, AP-37

### Investigate a report (J15)

An analyst receives an alert about a stopped service. The analyst checks
who requested the stop, which rule applied and whether the stop took effect.
The analyst distinguishes a denied request from a stop followed by a restart.

If a client is at fault, the administrator can revoke its access.
Other clients keep working. The analyst can review the original record
after the change.

AP-15, AP-19, AP-20, AP-22

### Resolve a blocked task (J16)

A user reports a blocked job. The operator finds the rule that denied it.
An approver grants an exception for that job until the end of the shift.
The user retries the job. Other jobs stay subject to the rule.

The analyst checks who requested and approved the exception, when it
took effect and when it ended. The policy author tests a correction.

AP-09, AP-14, AP-15, AP-18, AP-19

### Recover from a fault (J17)

A required control fails during operation. The operator identifies
the affected service and follows the owner's standing decision to halt
or continue the work.

The operator restores the last working settings or software and checks
the service before resuming normal use. The record retains the failure.

AP-20, AP-26, AP-30

### Respond to an unsafe service (J18)

An analyst confirms that a service is corrupting records.
The operator stops writes to the affected data and preserves the records.
An unrelated service keeps running.

After repair, the operator checks the approved release and restores write
access. The analyst verifies who intervened and what changed.

AP-19, AP-20, AP-25

### Limit access to records (J23)

An analyst needs to investigate a denial involving a private document.
The owner permits collection of the decision and rule, excludes the
document contents and limits review to the incident team.

The analyst can investigate without reading the document. An unrelated
user cannot read the case. The host discards the record when its approved
retention period ends.

AP-19, AP-37

## Maintain and remove

### Update or roll back one application (J19)

A release engineer gets approval to replace one application.
The operator checks its startup and access to existing data.
If the new release fails, the operator restores the approved prior release.

The other applications keep running under their own rules.
The engineer can identify the active version and policy and who approved the change.

AP-19, AP-29, AP-30, AP-33

### Maintain host protection (J20)

An application updater asks to stop host protection and clear its history.
The administrator needs both requests denied, even during an approved
application update.

The administrator can update host protection separately, check the result
for each application and restore protection offline if the update fails.

AP-17, AP-19, AP-26, AP-31

### Retire an application or host (J21)

A host administrator checks which records the retention rules protect
and removes one application while offline. A replacement product gains
none of the old product's rights.

On retirement of the host, the owner can remove the protection software
offline after accounting for the remaining applications and records.

AP-29, AP-31, AP-32, AP-37

### Withdraw trust in a release (J22)

A developer learns that a plugin release is unsafe. The host owner
withdraws approval for that release. The operator identifies affected
services, stops them and restores an approved version.

A copy under a different name has no right to run in the protected role.
Other approved plugins from the same publisher keep working.

AP-06, AP-10, AP-25, AP-28, AP-30

[Scope](scope.md) · [Documentation](../index.md)
