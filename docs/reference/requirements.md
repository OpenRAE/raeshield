# High-level requirements

These proposed requirements define the intended behavior of RAEShield.
No implementation exists yet. Each ID refers to one requirement.
Each check illustrates how to assess one claim.

A **run** is a period of activity under a specified policy. It can cover a
world, an experiment or a standalone application. The **operator** authorizes
the policy. A **reviewer** decides whether the evidence supports a result.

## Independence and authority

| ID | Requirement | Example check |
| --- | --- | --- |
| RS-01 | RAEShield must support applications without OpenRAE, its scenario language (SDL) or a sandbox. | Protect a backup service and review its evidence on a host without those dependencies. |
| RS-02 | An OpenRAE integration must let an operator compare scenario requirements with the controls in force. | A reviewer sees that the scenario required a ledger recorder and that it was unavailable. |
| RS-03 | The operator must control which roles and resources a policy covers. | A signed application cannot claim another product's files without approval. |
| RS-04 | Protection must start before the protected application runs and persist across stops and restarts. | Stop the runtime. Check that its policy and prior evidence remain protected. |
| RS-05 | The runtime must have no unilateral authority to weaken its own protection. | A runtime request to remove a required control leaves the approved policy in force. |
| RS-06 | Each participant must have a distinct identity and only the rights its role needs. | The subject can submit a result. Only the evaluator can issue a score. |
| RS-07 | The operator must be able to limit and revoke delegated rights. | After revocation, a delegated worker can no longer use that grant to perform a privileged action. |

## Application and environment integrity

| ID | Requirement | Example check |
| --- | --- | --- |
| RS-08 | Only approved code and dependencies may assume a protected role. | An approved service with an unapproved plugin cannot take that role. |
| RS-09 | RAEShield must enforce the declared limits on process control, code, configuration and persistent data. | A client can request a backup but cannot stop the service or change retention policy. |
| RS-10 | Policy must distinguish resources inside a world from those that govern or record the run. | A banker can alter the simulated ledger but cannot alter the researcher's record. |
| RS-11 | The operator must be able to halt a run independently of the runtime. | The runtime ignores a stop request. The operator can still stop the participants. |
| RS-12 | Maintenance must require approval specific to the application and operation. | An approved update or rollback leaves a second application's controls in force. |
| RS-13 | RAEShield must identify missing controls before a run and report loss of coverage during it. | A missing required control blocks activation of a new policy. The last working policy stays active. |
| RS-14 | Developers must be able to declare roles, dependencies and resources in a signed manifest and query coverage through a software development kit (SDK). | The SDK reports which controls the host applied for each declared role. |
| RS-15 | RAEShield must protect its own policy, services and records under separate administrative authority. | Approval to remove an application grants no right to stop the host agent. |

## Observation and evaluation

| ID | Requirement | Example check |
| --- | --- | --- |
| RS-16 | Evidence must identify its source and distinguish participant reports from independent observations. | A copy of a runtime report retains the runtime as its source. |
| RS-17 | RAEShield must protect retained evidence from changes by the subject, runtime and evaluator. | A revised score leaves the original score and its source available for review. |
| RS-18 | A reviewer must be able to verify the origin and integrity of evidence without a running application or runtime. | After shutdown, a reviewer can distinguish an altered copy of the record from the original. |
| RS-19 | The record must identify known gaps and preserve conflicting accounts. | A recorder outage marks a gap. The record retains both accounts of a disputed write. |
| RS-20 | A reviewer must be able to trace a judgment to its inputs, evaluator and shared dependencies. | The record shows that two evaluators used the same report to reach their scores. |
| RS-21 | Evidence must link each result to its run, policy, participants, software and model versions, and effective controls. | A reviewer can distinguish two runs of the same scenario under different policies. |
| RS-22 | A reviewer must be able to apply acceptance criteria independently of the evaluator. | A passing score and missing required evidence can yield an inconclusive result. |

## Limits of a claim

| ID | Requirement | Example check |
| --- | --- | --- |
| RS-23 | Each claim must name the actor, operation, resource, OS build, host settings and trusted components. | Separate the results for a peer, a process under the same account, a managed administrator and compromised application code. |
| RS-24 | Reports must distinguish prevention, detection, recovery and unsupported controls. | A restart counts as recovery. The report records the observed state after the stop. |

Linux is the first target. Windows and macOS are also targets.
Each platform needs its own evidence. Local enforcement assumes a trusted
kernel and boot chain. The checks establish neither the correctness of an
evaluator's judgment nor the absence of collusion.

See the [product vision](../explanation/product-vision.md) for the reasons
behind these requirements.
