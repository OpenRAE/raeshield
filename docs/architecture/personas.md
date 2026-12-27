# User personas

One person can fill several roles. Each role has a different decision to make.

| Persona | Responsibility | Decision |
| --- | --- | --- |
| Application developer | Define safe use of the application. | Which actions depend on facts only the application knows? |
| Policy author | Define rules for software in use. | Which actions should we block, flag for review or allow with approval? |
| Host owner | Set the limits of local authority. | Who can change the rules, grant exceptions or read the records? |
| Host administrator | Apply and maintain protection on a device. | Which rules can take effect here without disrupting other applications? |
| Release engineer | Ship and maintain software across hosts. | Can this change go live, and how can I undo it? |
| Application user | Complete an authorized task. | What can I do when a request needs approval or fails? |
| Approver | Assess a request outside normal access. | Does this person need this action on this resource, and for how long? |
| Service operator | Keep a service running. | Can I restore service without exposing its data or disrupting other services? |
| Researcher | Keep tools and records independent of the agents that use them. | Which records can I rely on if an agent interferes? |
| Security analyst | Investigate an event and limit its impact. | What changed, who acted and which response is justified? |

On a personal computer, the owner may also be the user and administrator.
On a managed host, a service operator may restart one service but have no
right to weaken its protection.

[Documentation](../index.md) · [User journeys](journeys.md)
