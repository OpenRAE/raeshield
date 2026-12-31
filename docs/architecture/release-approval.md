---
published: false
---

# Approval of software and rules for one release

In this proposed design, the host owner can refuse extra access and keep
the current release and its rules. Approval applies to one installation.
A second product from the same publisher inherits no rights.

## How the host checks the release

The owner specifies which public keys identify each publisher for each
product. The host agent keeps this information in the protected policy.
The agent can check a release offline. A package cannot supply its own authority.
Permission to approve rights gives no authority to change trusted keys.

For rules that ship with software, the publisher signs a release record.
The record identifies the publisher, product and version.
It includes a hash of the software package and a
hash of the proposed rules. A hash identifies the exact contents of a file.
The rules identify the product, version and package hash they require.

The agent checks the signature against the key for that publisher and
product. It calculates both hashes and compares them with the signed values.
It checks the product against the selected installation.
It also checks that the rules specify this exact release.

For a change to publisher rules alone, the publisher signs a new record.
The agent compares its publisher, product, version and package hash
with the verified record for the installed software.
Only the rules can change.

A local policy author can propose a profile for an existing installation.
The agent links it to the verified software without a change to the application.
The owner sees the local source of the rules separately from the software publisher.

If evidence is missing or the checks fail, the agent rejects the proposal.
For example, a change to the package fails the hash check.
Rules for another build fail even if the version number is the same.
A valid signature cannot show that the software is safe.
Verification grants no rights.

## What the owner sees

Before the first start or a change, the agent shows the selected installation,
verified publisher, product, version and both hashes.
It shows the current and proposed rights for each component side by side.
Each row gives the action, resource and conditions for access.
The owner can see new, unchanged, changed and removed rights.
For a new installation, all requested rights are new.

The agent applies the [checks for component rights](component-rights.md).
It rejects the entire proposal if a required rule conflicts with policy,
lacks support or claims another application's resources.
Only the owner or a delegate with authority for the full change can approve it.
The decision covers the installation, exact proposal and policy version under review.
A publisher cannot approve a proposal by signing it.

## Data flow on the host

The vertical line marks the boundary of the host agent and its protected data.
The agent treats all proposals as untrusted data.

```text
Outside the agent                      | Host agent and protected data
Publisher -- signed record, package,   |
             rules ------------------> | Release check
                                       | Policy -- keys, profile --> Release check
                                       | Release check -- verified proposal --> Review
                                       | Policy -- grants, version --> Review
Owner or delegate <-- rights, release -| Review
Owner or delegate -- decision -------> | Approval check
                                       | Review -- exact proposal --> Approval check
                                       | Policy -- authority, current state --> Approval check
                                       | Approval check -- approved change --> Policy
                                       | Policy -- active profile and grants --> Access check
Host control <-- allow or deny --------| Access check
Owner or delegate <-- active state ----| Policy
```

## Which release and rules apply

At activation, the agent checks the release, rules, authority and policy
version again. It rejects a proposal that no longer passes verification.
If the proposal or policy changes, the owner must review the change again.
The agent records the approver with the approved release and rules.
It reports the decision and the result of activation separately.

The host makes the release and rules active together before it permits access.
The agent uses the component profile to check the code against the active release.
If launch evidence is missing or the code differs, the agent denies access.

For example, Backup 1 uses rules A. Its service can write to the catalogue.
Backup 2 comes with rules B. The service also requests permission to read
the archive. Each row starts with Backup 1 and rules A.

| Result | Active release | Active rules | Service access |
| --- | --- | --- | --- |
| Owner accepts and activation completes | Backup 2 | B | Write to catalogue and read archive |
| Owner refuses extra access | Backup 1 | A | Write to catalogue only |
| Verification fails or approval stops before activation | Backup 1 | A | Write to catalogue only |

If activation fails or stops, the host checks the last complete activation.
It uses that pair only if approval still applies. Otherwise it denies access.
A repeated decision cannot replace a later change or restore withdrawn rights.
An older installation keeps its own rules.
If the owner refuses the first proposal, that installation gets no rights.

The owner can withdraw approval for one release.
If that release is active, the agent denies further requests under its grants.
The operator identifies and stops the affected services.
The operator can then restore a release and rules that still have approval.

The agent checks for withdrawal at approval and activation.
The agent identifies the release by its verified contents, even if its name changes.
Other approved releases keep their rights.
The design assumes a trusted operating system and boot process.

## Design basis

- [Publisher and rights checks (AP-06)](requirements.md#define-and-approve-rules)
- [Rules for one release (AP-33)](requirements.md#deploy-and-maintain)
- [Existing software (J02)](journeys.md#protect-software-without-changing-it-j02)
- [Rules with a release (J05)](journeys.md#supply-rules-with-a-release-j05)
- [Host approval (J07)](journeys.md#approve-protection-on-a-host-j07)
- [Updates and recovery (J19)](journeys.md#update-or-roll-back-one-application-j19)
- [Withdrawal of approval (J22)](journeys.md#withdraw-trust-in-a-release-j22)
- [Limits of host protection](scope.md#limits)
- [The Update Framework specification, section 4.5](https://theupdateframework.github.io/specification/latest/) illustrates signed file hashes.
