[简体中文](README.md)

# Workflow Proposal for Short Dramas and Motion Comics

Author: Li Kai

> Status: General workflow design. This document has no corresponding evidence of implementation, deployment, or testing, and does not represent a completed production system.

This proposal divides short-drama and motion-comic production into “script → storyboard → character design → generation → quality review,” so that creative intent, asset versions, human decisions, and cost status can be traced along the same production chain.
The focus is on defining stage deliverables and the boundaries for handling exceptions, reducing wasted generation caused by upstream changes, and requiring explicit human approval for every action that may incur a charge.

## Overview in English

This is a workflow proposal for short dramas and motion comics, covering scripts, storyboards, character design, generation, and quality review.
It defines review gates, asset lineage, character consistency rules, and recovery paths for failed or uncertain generation attempts.
Every paid generation requires human approval tied to an immutable scope, version, and batch; retries cannot reuse that approval to create additional charges.
No implementation, deployment, performance result, or commercial outcome is claimed.

## Reading Guide for Recruiters

| Area of interest | Design capability presented here | Evidence boundary |
| --- | --- | --- |
| Business decomposition | Dividing the creative process into stages that can be handed over and reviewed | Workflow and deliverable definitions |
| System design | Connecting asset versions, dependencies, and task states | Architecture and state constraints |
| Exception handling | Distinguishing quality failures, submission failures, and unknown outcomes | Rework and recovery rules |
| Human–machine collaboration | Using human review to constrain creative direction and paid actions | Design of approval boundaries |
| Cost awareness | Tracking cost status and preventing duplicate submissions while the status is unclear | No amounts or savings conclusions are provided |

## Stage Deliverables and Review Points

| Stage | Inputs | Stage deliverables | Human review points | Handling when review fails |
| --- | --- | --- | --- | --- |
| Script | Subject matter, target audience, and narrative constraints | Story outline, scene scripts, dialogue, and character list | Character motivations, plot coherence, and production feasibility | Revise the script and create a new version |
| Storyboard | Approved script version | Shot list, composition notes, and mappings of actions and dialogue | Narrative pacing, transitions between shots, and whether the content can be conveyed visually | Return to the relevant shot or script passage |
| Character design | Character list and shot requirements | Character design sheets, reference views, and clothing and expression specifications | Consistency of body shape, facial features, clothing, and style | Revise the design and check affected shots |
| Generation | Approved storyboard and character versions | Shot assets, generation configuration snapshots, and execution records | Before submission, check that all assets are present, the scope is clear, and paid-action approval is valid | Return incomplete inputs; do not submit paid tasks without approval |
| Quality review | Shot assets and their input versions | Review results, issue annotations, rework lists, and candidate delivery packages | Character consistency, continuity of action, correspondence with dialogue, and visual defects | Identify the responsible stage and rework the affected scope |

Each stage retains a status of “awaiting review,” “approved,” or “revision required,” along with review comments. Only explicitly approved deliverables can become valid inputs for downstream stages.
Passing a stage's creative review does not authorize paid generation; passing delivery review also does not automatically mean the work has been published.

## Logical Architecture

```mermaid
flowchart LR
    Plan[Script and storyboard workspace] --> Assets[Versioned asset catalog]
    Character[Character design specifications] --> Assets
    Assets --> Prepare[Generation batch preparation]
    Prepare --> Review[Human review and paid-action approval]
    Review --> Dispatch[Controlled submission entry point]
    Dispatch --> Provider[External generation service]
    Provider --> Results[Result receipt and status reconciliation]
    Results --> Quality[Asset quality review]
    Quality --> Delivery[Candidate delivery package]
    Quality --> Rework[Issue diagnosis and rework]
    Rework --> Plan
    Rework --> Character
    Rework --> Prepare
    Assets -.Dependency snapshot.-> Ledger[Execution records and cost status]
    Review -.Approval evidence.-> Ledger
    Dispatch -.Submission record.-> Ledger
    Results -.Execution and cost evidence.-> Ledger
```

The workspace handles content planning and organization, the asset catalog handles version relationships, the controlled submission entry point enforces boundaries for paid actions, and quality review determines whether outputs meet the creative requirements.
External services are responsible only for actual generation; a timeout, a success response, or downloadable assets alone cannot prove that charges have been settled or that quality review has passed.

## Character Consistency and Version Tracking

| Tracked item | Associated information to retain | Design purpose |
| --- | --- | --- |
| Character design | Appearance features, clothing rules, reference views, style constraints, and the reviewed version | Provide a shared baseline across shots |
| Storyboard | Source script version, corresponding character versions, and composition and action requirements | Trace creative intent and input dependencies |
| Generation batch | Shot scope, asset versions, configuration snapshot, and generation service | Specify what this execution covers |
| Generation result | Corresponding batch, execution attempt, input snapshot, and quality-review conclusion | Prevent mixing similar assets from different sources |
| Candidate delivery package | The shot versions actually used and the final review record | Support subsequent review and replacement |

Approved versions remain unchanged; changes are expressed as new versions, and downstream stages do not automatically switch to the “latest version.”
When a character design changes, first follow the dependencies to list affected shots, then have a reviewer decide whether to retain, review again, or regenerate them.
Reusing approved assets takes priority over generating them again, but their versions, intended use, and usage rights must still be checked for compatibility before reuse.
Reference images and standardized descriptions can serve only as consistency constraints; they must not be presented as already guaranteeing stable character appearance. Actual results still require inspection shot by shot.

## Production and Rework Workflow

```mermaid
flowchart TD
    Script[Script review passed] --> Board[Storyboard review passed]
    Board --> Character[Character design review passed]
    Character --> Freeze[Freeze inputs and batch scope]
    Freeze --> Paid{Does this action incur a charge}
    Paid -->|Yes| Approval[Show scope and charging terms and request human approval]
    Approval --> Valid{Does approval match the current batch}
    Valid -->|No| Freeze
    Valid -->|Yes| Submit[Acquire exclusive execution rights and record submission]
    Paid -->|No| Submit
    Submit --> Outcome{Is the execution status known}
    Outcome -->|Unknown outcome| Hold[Pause resubmission and reconcile the original execution]
    Hold --> Outcome
    Outcome -->|Confirmed failure| Diagnose[Identify the cause and create a rework plan]
    Outcome -->|Usable assets| Quality{Has quality review passed}
    Quality -->|No| Diagnose
    Quality -->|Yes| Package[Assemble a candidate delivery package for human acceptance]
    Diagnose --> Revise[Revise affected inputs and create a new execution attempt]
    Revise --> Freeze
```

Rework may return to the script, storyboard, or character-design stage; these routes are represented collectively as “revise inputs” in the diagram. The relevant revised stages must still undergo review again.
An unknown outcome is a state awaiting reconciliation, not a failure state that permits automatic resubmission.

## Paid-Action Approval and Protection Against Duplicate Charges

Human approval should be bound to an immutable snapshot: the generation service, charging terms, explicit shot scope, input versions, output requirements, batch, and current execution attempt.
The approval interface should explain what this action will do, what is included in its scope, and whether the service provider's charge information has been verified. This document defines approval requirements only and does not provide specific costs.
If the scope, versions, service, charging terms, or execution attempt changes, the original approval becomes invalid; show the differences and obtain approval again.
Approval can be withdrawn before submission. Whether cancellation takes effect after submission, and whether charges apply, must be reconciled against the provider's feedback; an automatic refund cannot be promised.

| Situation | Permitted next step | Constraint to prevent duplicate charges |
| --- | --- | --- |
| Approved but not yet submitted | Verify the snapshot, then submit the corresponding attempt | Approval is valid only for its bound scope and attempt |
| Repeated clicks or concurrent triggers | Return the same execution record | Allow exclusive acquisition at the submission entry point only once; check for an existing record before submission |
| Transport timeout or lost response | Check whether the original execution was accepted | Keep the outcome unknown and prohibit immediately generating again |
| Service explicitly rejected the request and did not accept execution | Correct the cause and prepare a new attempt | A new paid attempt still requires fresh approval |
| A charge was incurred, but execution failed or quality was unacceptable | Record the issue and reconcile the provider's handling outcome | Do not equate failure with a free retry or a refund |
| Batch partially succeeded | Retain acceptable outputs and define the remaining rework scope | Exclude successful portions from the new batch and obtain approval again |
| Shots, character versions, or generation configuration are adjusted | Create a new snapshot and show the changes | Do not expand the scope authorized by existing approval |

If an external service supports deduplication of repeated requests, use that capability together with internal execution records; do not assume that all services provide it.
If the service cannot confirm the status of the original submission, retain the blocked state and refer it for human reconciliation. Renewed authorization alone cannot remove the uncertainty that the original execution may still incur a charge.
If status queries, downloads, or exports incur separate charges, they must also be included in human approval; calling them “recovery operations” does not exempt them from these boundaries.

## Cost Status and Failure Attribution

Maintain cost records separately from execution records: successful execution does not mean charges have been reconciled, and failed execution does not mean no charge was incurred.
Possible cost states include “awaiting approval,” “approved, awaiting submission,” “submitted, awaiting reconciliation,” “charge confirmed,” “no charge confirmed,” “refund in progress,” “refund confirmed,” and “status unknown.”
Attach the corresponding attempt, provider feedback, or basis for human reconciliation to each state change. Update a state only when supported by evidence; do not fill gaps with assumptions.
Attribute quality failures to plot, storyboard, character design, generation, or post-production issues, and record the affected assets and recommended revision scope.

## Workflow Boundaries and Tradeoffs

- Stage reviews provide input stability at the cost of more human handoffs; this is suitable for production workflows where rework and paid generation need to be controlled.
- Immutable versions provide traceability at the cost of maintaining more asset relationships; this avoids losing the source of an issue after overwriting earlier outputs.
- Pausing submissions when outcomes are unknown prioritizes avoiding duplicate charges; the tradeoff is that recovery speed depends on the provider's status-query capabilities.
- Quality review includes both checkable specifications and human aesthetic judgment; automated scores are not equivalent to creative acceptance.
- Publication, commercial-use authorization, integration with specific generation services, and actual settlement are outside the scope of this proposal's implementation evidence.

## Items to Verify Before Implementation

For the actual production setting, confirm review responsibilities at each stage, usage rights for character reference materials, the generation service's submission and query capabilities, charging and refund rules, and delivery acceptance criteria.
If this proposal is implemented later, controlled validation should demonstrate protection against duplicate submissions, recovery from partial failures, approval invalidation after version changes, and cost-status reconciliation. Do not claim these capabilities are available before validation is complete.
