[简体中文](README.md)

# Overnight Recording Pipeline

Author: Li Kai

Connect recording retrieval, speech transcription, text correction, and knowledge storage into a recoverable overnight batch workflow, with explicit boundaries for scheduling heavy workloads, quality checks, and run cleanup.

> This page organizes project workflow requirements into a public architecture description. No recordings, transcripts, ledgers, or private configuration were read, and the workflow design is not presented as completed production acceptance. PLAUD appears only as a device brand name.

## Problem and Design Objectives

A single transcription run can convert speech to text, but continued operation also needs to handle duplicate retrieval, resource contention, correction errors, duplicate storage, and mid-run failures. The design goal is to turn these problems into explicit state transitions and preserve enough recovery evidence at every stage.

The input is a batch of recordings authorized for processing. The output is Obsidian notes that have passed quality checks and include source associations and speaker numbers. The public description covers only fields and workflows; it does not show any original content or ledger figures.

## Architecture

```mermaid
flowchart TD
    A[Overnight scheduler] --> B{Busy lock and budget gate}
    B -->|Ready to execute| C[Recording retrieval and duplicate detection]
    B -->|Resources occupied or insufficient budget| P[Defer or pause]
    C --> D[OpenAI speech transcription]
    D --> E[Speaker numbering and segment alignment]
    E --> F[LLM correction and structured organization]
    F --> G[Quality checks]
    G --> H{Run mode}
    H -->|Shadow trial| I[Isolated output and difference review]
    H -->|Live run| J[Staged Obsidian storage]
    I --> K[Monitoring and wrap-up report]
    J --> K
    C -.-> L[Stage state and checkpoints]
    D -.-> M[Call records and spending ledger]
    F -.-> M
    L --> K
    M --> K
    K --> N[Clean up this run's resources and release the lock]
```

The busy lock coordinates resource use with other heavy workloads, the ledger constrains external calls, and checkpoints record processing progress. They address resources, costs, and recovery respectively, and cannot replace one another.

## Stage Outputs and Quality Gates

| Stage | Output type | Core checks |
| --- | --- | --- |
| Retrieval and duplicate detection | Batch manifest, content fingerprints, and processing state | Previously processed content is not consumed again, and incomplete tasks can resume |
| Speech transcription | Text segments with time positions | Empty results, abnormal lengths, and missing coverage are sent for review |
| Speaker organization | Stable numbers within a batch and segment mappings | Numbers distinguish speakers without inferring real identities; retain an unknown value when uncertain |
| LLM correction | Corrected versions, difference records, and items awaiting verification | Limit changes to traceable text corrections; do not fabricate facts or overwrite the original version |
| Structured storage | Obsidian notes, source associations, and topic and action-item fields | Fields are complete, references are traceable, and repeated writes do not create duplicate notes |
| Wrap-up | Batch summary, failure categories, and a list awaiting review | Every task has a final state, and resources and temporary artifacts are handled |

Speaker numbering is a post-processing boundary; the design does not assume that every transcription service directly provides reliable speaker diarization. When numbering cannot be determined, uncertainty is retained to avoid recording incorrect attribution as fact.

Correction prioritizes improvements to sentence segmentation and verifiable recognition errors; segments with unclear meaning are sent for review. Structured action items must also be traceable to the input, without turning speculation into confirmed matters.

## How an Overnight Run Progresses

```mermaid
flowchart TD
    A[Scheduled trigger] --> B{Acquire busy lock}
    B -->|No| C[Record reason for deferral and exit]
    B -->|Yes| D[Restore checkpoint and check budget]
    D --> E[Process authorized batches item by item]
    E --> F{Quality gate passed}
    F -->|Yes| G[Write to isolated area or commit note version]
    F -->|No| H[Retain failed stage pending review]
    G --> I[Consolidate batch status]
    H --> I
    D -->|Conditions not met| I
    I --> J[Check call records and unresolved tasks]
    J --> K[Produce wrap-up report]
    K --> L[Release the lock held by this run]
```

1. The scheduler creates only the current batch context and acquires the busy lock before executing heavy workloads. If the lock is occupied, it records the deferral without preempting other jobs.
2. Content fingerprints and stage state distinguish new tasks, completed tasks, and tasks needing recovery; recovery starts from the most recent successful checkpoint.
3. Budget status is checked before every external call. After the call, its purpose, service, usage, and settlement status are recorded. Failures and retries are also entered in the ledger.
4. Quality checks run after transcription, speaker organization, and correction are complete. Problematic segments retain their original versions and failure reasons, without being silently discarded.
5. Outputs that pass the checks first enter a staging area, then switch to the live version after the write is complete. Sources and processing versions prevent duplicate storage.
6. Whether a run succeeds, partly succeeds, or pauses, it consolidates status, items awaiting review, and resource cleanup results. Only locks held by the current task are released.

## Busy Locks, Shadow Trials, and Rollback

**Busy lock.** Acquisition and release should be atomic operations. Ownership and liveness are recorded to prevent an old task from deleting a new task's lock. After an abnormal exit, the original task's liveness is checked before a stale lock is cleaned up. The lock covers the agreed resources for heavy workloads; “a lock exists” cannot replace an actual health check.

**Shadow trial.** New rules use isolated output and compare fields, quality issues, and the distribution of stage durations with existing artifacts, without directly rewriting live notes. Shadow mode may still incur external call costs and must pass the same budget gate. Authorized intermediate artifacts are reused where possible to avoid paying twice.

**Rollback.** Storage versions and a manifest of the current batch's writes are retained. When a problem is found, subsequent writes stop, affected versions are restored, and processing is rerun from a checkpoint. Unaffected notes are not deleted. Rollback can undo output changes, but cannot retract external calls or costs that have already occurred.

**Retries.** Recoverable failures use a limited number of attempts and a backoff strategy. Persistent failures are sent for review to prevent unlimited retries from increasing costs. Calls with unknown results have their status checked before deciding whether to resend them.

## Monitoring and Wrap-Up Reports

Monitoring covers queue backlog, lock occupancy, stalled stages, failure categories, storage status, and budget status. Run diagnostics use summaries and statuses by default to avoid bringing recording contents, transcript segments, or private information into notification channels.

The wrap-up report answers which batches finished, which paused, at what stage failures occurred, whether human review is needed, whether locks were released, and whether staged artifacts were handled properly. The spending ledger is stored separately in a controlled environment. The portfolio describes only its purpose, associations, and verification mechanisms, without publishing figures.

## Design Tradeoffs and Verification Boundaries

| Choice | Benefit | Cost and boundary |
| --- | --- | --- |
| Overnight batch processing | Enables centralized scheduling and reduces resource contention during interactive use | Cannot promise real-time availability; deferrals must be visible |
| Separate layers for original and corrected text | Supports traceability and error correction | Requires version management and retention policies |
| Switching after shadow output | Reduces the risk of new rules directly affecting the knowledge base | Adds review work; external call costs cannot be ignored |
| Staged commits and recovery | Reduces the scope of reruns and the risk of duplicate storage | Checkpoints and note versions require consistency constraints |

Acceptance should separately cover duplicate inputs, lock conflicts, mid-run failures, calls with unknown results, isolation of shadow output, rollback, and wrap-up after partial success. These are acceptance design requirements. This portfolio has not run the original pipeline and does not disclose processing volume, recognition accuracy, duration, or actual spending figures.

## Overview in English

This design organizes authorized recordings into a recoverable overnight workflow: ingestion, OpenAI speech transcription, speaker numbering, LLM-assisted correction, and structured Obsidian storage. Resource locks, checkpoints, isolated trial runs, version rollback, and spending records make failures and recovery explicit. This case study describes architecture and acceptance criteria; it does not publish private recordings or claim production performance results.
