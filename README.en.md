[简体中文](README.md)

# AI Systems and Automation Engineering Portfolio

Author: Li Kai

This portfolio is intended for recruiters interested in AI applications, agent orchestration, and engineering delivery. It shows how to break down complex tasks, define authorization boundaries, and make long-running workflows observable, pausable, and recoverable.

The four projects cover coordination systems, recording processing, real-time phone interaction, and content production. Each document is organized around the problem, architecture, workflow, and design tradeoffs, retains a brief English overview, and has a complete English edition. The portfolio presents sanitized engineering approaches; it does not include original project implementations or private business data.

## Project Index

| Project | Problem Addressed | Core Capabilities | Evidence Boundaries on This Page |
| --- | --- | --- | --- |
| [Multi-Agent Coordination System](projects/multi-agent-assistant/README.en.md) | How specialist assistants can collaborate under shared authorization and avoid duplicate reporting | Message routing, risk classification, layered memory, task delegation | General architecture design; no production operation results claimed |
| [Overnight Recording Pipeline](projects/plaud-nightly-pipeline/README.en.md) | How to reliably turn batches of recordings into searchable knowledge | Job orchestration, idempotent processing, mutual exclusion for resources, rollback, observability | Public design organized around workflow requirements; no operational data disclosed |
| [Domain-Focused Phone Agent](projects/toha-phone-agent/README.en.md) | How to connect phone audio, dialogue decisions, and a cloned voice into a controlled interaction | Streaming pipelines, latency budgets, interruption, safety gates, staged acceptance | Reference design and offline delivery notes; no claim that cloud or telephone acceptance checks have passed |
| [Short Drama and Motion Comic Production Workflow](projects/short-drama-pipeline/README.en.md) | How to coordinate multiple creative stages while controlling paid generation and rework | Artifact contracts, version tracking, human review, quality feedback loops | General workflow design; no claim of completed films or an existing production system |

Start with the multi-agent project to understand the authorization and coordination principles, then choose the overnight pipeline, phone agent, or content production workflow according to the role you are reviewing.

## Shared Engineering Principles

```mermaid
flowchart LR
    A[Define goals and boundaries] --> B[Break down stages and artifacts]
    B --> C[Check authorization and resources]
    C --> D[Execute and report status]
    D --> E[Check quality and acceptance]
    E --> F[Deliver and review]
    D --> G[Pause and recover from exceptions]
    G --> C
```

- **Bind authorization to actions**: Clearly state which decisions require human input. Existing authorization can propagate through the task; reassess it when the scope changes.
- **Separate status from results**: Progress, failure, and waiting states can be reported continuously. Consolidate final results at a defined entry point to avoid duplicate notifications.
- **Make recovery part of the workflow**: Reduce repeated work through stage checkpoints, shadow runs, version references, and idempotent processing.
- **Separate targets from evidence**: Latency budgets are design targets. Offline tests, cloud experiments, and acceptance in real business use each have independent gates.

## Reading and Review

The Markdown files can be read directly, and diagrams use Mermaid. Public technology names are used only to explain component boundaries; they do not imply that this repository has verified every capability of a vendor.

Automated scanning cannot identify every private implication in context. Before publication, read all documents manually and separately review commit history and author metadata.

## Overview in English

This portfolio presents four sanitized engineering case studies: multi-agent coordination, an overnight recording workflow, a domain-focused phone agent, and a short-form drama production workflow. The focus is on architecture, approval boundaries, observability, recovery, and explicit validation criteria. Design targets are separated from measured results; no production performance claims or private project data are included.
