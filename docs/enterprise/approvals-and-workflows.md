# Approvals and Workflows

!!! enterprise "Enterprise Feature"
    Approvals and Workflows are available exclusively in OpenGRC Enterprise. [Learn more about Enterprise](https://opengrc.com).

OpenGRC Enterprise ties sign-off and automation together across the platform through two separate systems: **Approval Workflows**, which require one or more people to approve a change before it takes effect, and **Workflows**, an if-this-then-that automation engine triggered by record events or schedules. Policies can also require approval before an approved policy is edited.

![The list of approval workflows](../img/enterprise/approvals-and-workflows.png)

## Overview

Approvals and Workflows help organizations:

- Require sign-off before changes to Controls, Implementations, Risks, Assets, Policies, Policy Exceptions, or Meeting Minutes take effect
- Build multi-stage approval chains, where each stage is satisfied by anyone holding a given role, a specific pinned approver, or a person tied to the record itself (like its owner)
- Automatically route externally-submitted changes through an approval chain before they're written to the record
- Require approval to edit an already-Approved policy, and lock terminal-status policies from casual edits
- Build independent automation -- notifications, reminders, record updates, webhooks -- triggered by record events or on a schedule, with no approval involved

## How It Works

**Approval Workflows** hold a proposed change until the right people sign off. A request passes through one or more stages, and each stage is decided by someone in a given role, a named approver, or a person tied to the record, such as its owner. The change is applied only after the last stage approves it.

**Workflows** run without anyone's approval. Each one has a trigger, optional conditions, and the actions to take. For example, when a vendor's risk rating rises to Critical, a workflow can alert the vendor's owner.

![A workflow that alerts a vendor's owner when the vendor's risk rating becomes Critical](../img/enterprise/approvals-and-workflows-workflow.png)

| | Approval Workflows | Workflows |
|---|---|---|
| **Purpose** | Require human sign-off before a change takes effect | Automate notifications, updates, and follow-up tasks |
| **Started by** | A change submitted for approval | A record event or a schedule |
