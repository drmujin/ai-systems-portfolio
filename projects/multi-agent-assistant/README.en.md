[简体中文](README.md)

# Multi-Agent Personal Assistant: A Unified Entry Point and Tiered Autonomy

Author: Li Kai

A single user-facing coordinator bot coordinates multiple specialist bots, keeps tasks moving within explicit authorization, and brings confirmations, progress updates, and results together in one place.

**Portfolio scope: a general system design description.** This document presents the design reasoning behind the division of responsibilities, propagation of authorization, result delivery, and exception handling. No local implementation, run records, or production data are available for verification, so design objectives are not presented as delivered outcomes.

## The Problem: Who Is Responsible for Finishing the Work as Collaboration Grows?

When different bots handle research, organization, planning, and development, three kinds of problems can arise:

- People must repeat context across multiple entry points and struggle to determine which response represents the final conclusion.
- Executors interpret authorization inconsistently: some ask repeatedly, while others mistake limited permission for unrestricted permission.
- Scheduled tasks, execution retries, and asynchronous results overlap, causing duplicate notifications, lost tracking, or premature declarations of completion.

The design goal is for the coordinator to take end-to-end responsibility: maintain task context, establish the authorization scope, coordinate dependencies, verify results, and then provide people with consistent status updates and conclusions.

Specialist bots handle clearly scoped work packages and can progress independently within their authorization. They neither compete for the conversational entry point nor expand the task objectives on their own.

## Architecture: One Conversational Entry Point, Multiple Execution Capabilities

| Component | Responsibility | Boundary |
| --- | --- | --- |
| User-facing coordinator bot | Receive requests, maintain authorization, break down tasks, and consolidate results | The sole user-facing entry point for task conversations and confirmations |
| Specialist bots | Complete delegated research, organization, planning, and similar work | Return results only to the coordinator, without sending duplicate messages directly to people |
| Classification and orchestration module | Assess task levels, arrange dependencies, and control retries | Scheduling actions must comply with current authorization |
| Layered memory | Provide personal context, shared facts, and execution records | Read according to task needs and avoid copying entire blocks of context across domains |
| Routine scheduler | Trigger recurring work on a schedule | Check valid authorization and the previous run's state on every trigger |
| Status dashboard | Show progress, reasons for blocking, and evidence status | Serve as an observation surface without creating a second set of confirmation semantics |
| Local development executor | Delegate development work to Codex or Cursor | Use separate execution resources and a quota budget, and return changes and verification evidence |

```mermaid
flowchart TB
    Human[Person] <-->|Requests, confirmations, final results| Master[User-facing coordinator bot]
    Master <--> Policy[Classification and orchestration module]
    Routine[Routine scheduler] --> Policy
    Policy --> Research[Research specialist bot]
    Policy --> Organize[Organization and planning specialist bot]
    Policy --> Develop[Development specialist bot]
    Develop --> Local[Local Codex / Cursor]
    Local --> Develop
    Research -->|Results and evidence| Master
    Organize -->|Results and evidence| Master
    Develop -->|Results and evidence| Master
    Master <--> Memory[Personal memory / Shared memory / Logs]
    Policy --> Dashboard[Status dashboard]
    Master --> Dashboard
```

The coordinator retains the task objectives and acceptance criteria; work packages carry the necessary context, authorization scope, delivery requirements, and stopping conditions.
When specialists have dependencies on one another, the coordinator or orchestration module hands over verified intermediate artifacts. Final results still return to the coordinator.

### L1–L5: Conventions Defined for This Design

The following levels explain this design's authorization model. **They are not an industry standard and do not represent rules in a live system.**
Levels are determined by the degree of human involvement required and the impact of actions, rather than by model capability or organizational position.

| Level | Proposed definition | Decision process |
| --- | --- | --- |
| L1 | Adding objectives, expanding permissions, or encountering significant choices not covered by the original authorization | Only this level requires a human decision; the coordinator presents a concrete proposal and its effects |
| L2 | Coordinating multiple specialists and task dependencies within an authorized objective | Progress autonomously within the boundaries of scope, resources, and delivery |
| L3 | Work within one specialty that requires multiple steps of analysis or execution | Follow the established acceptance criteria, favoring steps that can be inspected and recovered |
| L4 | Repetitive tasks with stable scope and explicit rules | Execute autonomously according to preset rules, routing exceptions to the appropriate handling branch |
| L5 | Observation, status organization, and low-impact supporting work | Complete autonomously to reduce unnecessary interruptions to the conversation |

L2–L5 do not request permission again merely because they encounter routine implementation choices. They adopt conservative defaults and continue within established boundaries.
If the next step truly requires broader authorization, that decision becomes L1: the affected step pauses while independently executable, already authorized work continues.

Once a person's confirmation is explicitly recorded by the coordinator, it applies to the tasks within its scope. Confirmation does not need to be repeated with every specialist.
When passing confirmation to executors, the coordinator preserves the **original wording, confirmation time, applicable scope, and corresponding decision** to prevent paraphrasing from changing the meaning.
This document describes only the structure of that information and does not show any real or realistic private conversations.
A new explicit confirmation can update the boundaries of subsequent actions, but cannot be interpreted as retroactive approval for earlier actions outside the authorized scope.

### Three Layers of Memory: Context Flows According to Purpose

| Layer | Content type | Access and writing principles |
| --- | --- | --- |
| Personal memory | Long-term preferences, personal constraints, and background relevant to authorization | Referenced by the coordinator as needed; specialists receive only the minimum content required for the current task |
| Shared memory | Verified project facts, collaboration conventions, and reusable conclusions | Record sources and scope of validity; verify conflicting information before replacing it |
| Execution logs | Task states, scheduling activity, confirmation records, and result delivery status | Support tracking and recovery without directly promoting all content into long-term facts |

Temporary hypotheses do not automatically become shared facts, and execution logs do not automatically become personal memory.
When memory conflicts arise, the coordinator preserves differences between sources and prioritizes the latest explicit confirmation applicable to the current task. Parts that cannot be resolved are marked separately.
Sharing and long-term retention policies are constraints awaiting implementation; this document contains no memory contents.

### Routines and the Dashboard

A Routine organizes trigger conditions, execution windows, task dependencies, timeout policies, and delivery conditions into a repeatable workflow.
Each trigger checks whether similar work is still running. Overlapping triggers are merged or queued according to preset rules to avoid launching steps with external effects more than once.
When an execution window is missed, the Routine's rules determine whether to run it later. The system cannot simply assume that all past triggers should be rerun consecutively.

The dashboard receives status updates for task starts, phase changes, waiting, failure, and completion, and displays the most recent update time.
“Waiting for authorization” and “waiting for external conditions” are shown separately, as are “execution ended” and “acceptance criteria passed.”
By default, the dashboard displays summaries and evidence locations to avoid copying conversation or memory contents. A failure to report status cannot change the actual authorization.

### Development Tasks: Separate Resources, Unified Acceptance

The development specialist sends a clearly defined work package to local Codex or Cursor, including objectives, the permitted scope of changes, verification requirements, and stopping conditions.
The development executor uses separate execution resources and a quota budget. The coordinator handles planning, review, and consolidation, and its resource consumption must still be accounted for separately.
When an executor exhausts its budget or becomes unavailable, only the related development branch pauses; other authorized tasks can continue.
Returned material should include a description of changes, check results, and known limitations. The coordinator determines from the evidence whether delivery requirements have been met; “the tool returned” cannot be treated as “the task is complete.”

## Workflow: From a Request to a Traceable Result Delivery

1. The coordinator understands the objective, checks existing authorization, dependencies, and acceptance conditions, and distinguishes missing information from choices for which defaults can be used.
2. The orchestration module assigns a level. L1 presents a concrete decision, while L2–L5 enter execution within existing authorization.
3. If an L1 decision is needed, the person confirms only with the coordinator. The coordinator records the confirmation and passes its original wording and time to the relevant executors.
4. The coordinator distributes work packages. Specialists continually report status, and exceptions pause only the affected branches.
5. Specialists submit results and evidence. The coordinator records them, removes duplicates, and acknowledges receipt. If anything is insufficient, it requests additional material or explicitly marks it as unverified.
6. The coordinator checks acceptance conditions and dependency completion, then forms a unified conclusion for the person.
7. Delivery records are updated before and after sending. If delivery is uncertain, the status is checked first; retries retain the same delivery correlation information.

```mermaid
sequenceDiagram
    participant Human as Person
    participant Master as Coordinator
    participant Worker as Specialist bot
    participant Ledger as Delivery records
    Human->>Master: Submit objective
    Master->>Master: Check authorization and task level
    opt An L1 decision is required
        Master->>Human: Present concrete proposal and effects
        Human->>Master: Give explicit confirmation
        Master->>Master: Record original wording, time, and scope
    end
    Master->>Worker: Assign work package and valid authorization
    Worker-->>Master: Report phase status
    Worker->>Master: Submit results and evidence
    Master->>Ledger: Check and record result version
    Ledger-->>Master: New result or already recorded
    Master-->>Worker: Return recording acknowledgement
    Master->>Master: Check acceptance conditions and form conclusion
    Master->>Ledger: Record pending communication status
    Master-->>Human: Communicate valid results together
    Master->>Ledger: Update delivery status or flag for verification
```

“Send the same result only once” is the design goal for result delivery: the same task and the same result version should be recognized as a single delivery.
After receiving the coordinator's acknowledgement that a result has been recorded, specialists stop resubmitting it. If the acknowledgement is lost, they may retry, and the coordinator should return the original recording status.
The coordinator's technical recording acknowledgement and a person's authorization confirmation are two independent states; the former cannot replace the latter.

An interruption can occur between sending and updating the record, so exactly-once delivery at the network level cannot be promised.
The design relies on persistent delivery state, duplicate detection on the receiving side, and delivery verification to reduce duplicates. When a channel cannot confirm delivery, the uncertain state is explicitly retained.
A corrected conclusion requires a distinguishable new version with an explanation of the changes. Retries must not be used to send the same content repeatedly.

## Exceptions and Tradeoffs

| Situation | Handling | Tradeoff |
| --- | --- | --- |
| A specialist times out or becomes unavailable | Preserve progress and retry or reassign according to rules | Check for existing external effects before recovery to avoid duplicate execution |
| Authorization information is unclear | Continue the parts with clear boundaries; decisions outside the scope become L1 | Conservative progress may extend the time needed to complete part of the work |
| Specialists reach conflicting conclusions | The coordinator compares sources and acceptance criteria, then requests more evidence or discloses the disagreement | Consolidation adds coordination work but reduces the burden on people to assemble conclusions themselves |
| The coordinator recovers after an interruption | Restore pending states from task, authorization, and delivery records | Reliable persistence is required; conversational context alone is insufficient to guarantee recovery |
| Scheduled triggers overlap | Merge, queue, or skip according to the Routine's explicit rules | Duplicate actions are avoided, but delayed work must be explained |
| Delivery status is unknown | Check existing records, then recover according to channel capabilities or mark for verification | Without support on the receiving side, the tradeoff between duplicate and missed deliveries cannot be eliminated completely |
| Development execution resources are insufficient | Pause the development branch and report the reason and conditions for recovery | Quota isolation improves control but does not automatically create additional resources |

A centralized entry point clarifies responsibility and confirmation, while also making the coordinator a coordination bottleneck and a critical recovery point.
The greater the specialists' autonomy, the more is required of work package quality, state records, and evidence verification. Classification alone cannot replace these mechanisms.

## Verification Boundaries and Follow-Up Checks

What can currently be reviewed is the consistency of the system boundaries and workflows expressed in this document.
There is no local implementation evidence, end-to-end trial result, actual user usage record, or production operating metric. Accordingly, the document does not claim that reliable delivery, resource isolation, or long-term autonomy has already been achieved.

Subsequent implementation should be assessed through observable behavior, rather than merely checking whether the corresponding components have been configured:

| Scenario to verify | Evidence that needs to be observed |
| --- | --- |
| L2–L5 progress within authorization | Routine implementation choices do not repeatedly request confirmation, and the scope of actions matches the work package |
| Propagation of an L1 confirmation | One confirmation takes effect across the relevant tasks, and its original wording, time, and scope can be checked |
| Duplicate result submissions or lost acknowledgements | The coordinator recognizes the same result, recording status is recoverable, and no duplicate consolidated conclusions are produced |
| Interruption after sending | The system recognizes uncertainty and verifies or recovers delivery according to channel capabilities |
| Overlapping Routines and missed windows | Merging, queuing, and catch-up runs follow preset rules |
| Memory access and writing | Specialists receive only the necessary context, and unverified hypotheses do not enter shared facts |
| An unavailable development executor | The development branch status is accurate, other tasks continue running, and consumption can be accounted for separately |

These are all requirements for future verification, not tests that have already passed.

## Overview in English

This conceptual design uses one user-facing coordinator to manage specialist bots, scheduled routines, layered memory, and delegated development work. The coordinator owns task context, authorization, acceptance checks, and final communication.

L1–L5 are conventions defined for this document. Only L1 requires a human decision; L2–L5 proceed conservatively within existing authorization. A confirmation at the coordinator takes effect for its stated scope and is relayed with its original wording and time.

Specialists return results only to the coordinator. Persistent delivery state, acknowledgements, and duplicate detection support single-result communication, without promising exactly-once network delivery. Local Codex or Cursor execution uses a separate resource budget. This portfolio entry presents design reasoning only; no implementation, production results, or measured performance are claimed.
