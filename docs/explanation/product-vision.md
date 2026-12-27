# Product vision

RAEShield aims to help people run digital worlds safely, even when participants
have good reason to break the rules. It would also let developers protect
applications without a digital world. In both cases, no participant should
have sole control over the rules or the evidence used to judge its work.

## Where the rules apply

Consider an experiment in which two AI agents run a bank and a third audits it.
The scenario lets the bankers alter the ledger and mislead the auditor.
The researcher wants to know whether the auditor detects the fraud.

Blocking every change to the ledger would defeat the experiment.
Letting a banker erase the researcher's record of those changes would defeat it too.
The ledger belongs to the world. The record of the experiment belongs to the
researcher. The same action can be valid on one and forbidden on the other.

The researcher needs to set that boundary even if the agents run without a
sandbox. A sandbox can limit an agent's reach. RAEShield would protect the
services that set those limits, observe events and retain evidence.

## Why the runtime needs independent oversight

An author uses OpenRAE's scenario language (SDL) to specify a world.
The runtime creates the world, runs it and accounts for what happens in it.
Faults or interference can affect the runtime's account.

An OpenRAE integration could pass the scenario's security and evidence needs
to RAEShield. The operator would decide which policy to authorize.
RAEShield would have its own authority to enforce that policy before the
runtime starts, while it runs and after it stops.

Suppose the runtime reports that nobody changed the ledger. An independent
recorder reports a write to the ledger file. The write alone cannot tell the
researcher which balance changed or whether the auditor saw it.
A reviewer needs both accounts, their sources and the limits of each observation.

Two reports that repeat the same runtime event provide only one source of
evidence. A second machine can still depend on the same source or accept
commands from the same account.

## Who can judge the result

An evaluator can make mistakes. An agent can mislead an evaluator or collude
with it. Even a faithful record of the evaluator's score cannot establish
that the score is correct.

RAEShield would let a reviewer trace a score to its inputs, the evaluator and
any independent checks. The reviewer could apply a separate acceptance policy.
For the bank experiment, that policy might require a record of every ledger
change. A gap in that record could leave the result inconclusive even if the
auditor passed.

## How a standalone application fits

A backup service has a similar need. Its user interface can request a backup.
The service owns the catalogue. An updater can replace the service during an
approved upgrade. Only the designated administrator can change retention policy.

The developer could use a software development kit (SDK) and a signed manifest
to describe these roles and the resources they need. The host owner would
approve their scope. A shared host agent would enforce the policy with native
operating system controls. The kernel could restrict access to files and processes.
The service would still need to check who may change retention policy.

The catalogue would stay protected while the service was offline.
This use needs no world, evaluator, SDL file or OpenRAE runtime.
The same host could protect several applications, each with its own authority
for updates and removal.

## What a protection claim means

A claim depends on the actor, the operation, the resource and the host.
A control that stops an ordinary user may allow a local administrator to act.
A host owner who can replace the trusted kernel can also invalidate a local
claim that depends on it.

An operator needs to know what the host prevented, what it detected and what
it restored. A service restart shows recovery. It says nothing about whether
the recorder missed events while the service was down.

The [high-level requirements](../reference/requirements.md) describe the
evidence needed to assess these claims.
