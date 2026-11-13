[简体中文](README.md)

# toha: A Japanese–Chinese Bilingual AI Assistant for Real Phone Calls

Author: Li Kai

Bring an existing iPhone number into telephone tasks, and explore audio bridging, streaming understanding, and replies in an authorized cloned voice on a Mac.
The project focuses on a cancellable voice pipeline, auditable decision boundaries, and a strict distinction between design goals and verified capabilities.

> This page is compiled from the reference design and P1 offline delivery notes for recruitment and technical review.
> This page does not verify the current cloud deployment, iPhone call relay, a real telephone audio bridge, or the remote caller's listening experience.
> **A median delay of 0.8 s to the first useful response is a target, not a measurement or a performance commitment.**

## Overview in English

A Japanese-first, Chinese-capable phone assistant designed around an existing iPhone number and a Mac audio bridge.
The proposed pipeline combines streaming speech recognition, a dialogue model, policy checks, and authorized cloned-voice synthesis.
Its engineering focus is cancellable generation, truthful task reporting, language switching, and privacy boundaries.
The target median delay is 0.8 seconds from the remote caller's last meaningful speech to the first useful audible response.
The available delivery note describes an offline implementation and contract checks; it does not establish live telephone performance.
This page does not verify the current cloud deployment or the telephone path.

## The Problem the Project Addresses

Telephone tasks must account for natural pauses, network jitter, speech recognition revisions, interruptions, and the facts of the task.
A fast but incorrect reply may mislead the other party; delayed audio from an earlier response may also override a correction that has just arrived.
The project therefore designs understanding, decision-making, review, playback, and cancellation as a single controlled pipeline.

- Retain the existing iPhone number and investigate receiving and sending call audio through Mac call relay and audio bridging.
- Prioritize Japanese while also including Chinese in task state, language policy, and acceptance design.
- Support Japanese–Chinese switching within the same call, and make clear the difference in evidence between text contracts and actual voice performance.
- Use an authorized cloned voice while remaining truthful about identity, recording status, and task outcomes.
- Measure response speed by the useful answer heard by the remote caller, while retaining errors, timeouts, and turns with no answer.

## System Architecture

The diagram below is a reference design; solid lines indicate planned data paths and do not mean that the real telephone path has been connected.
OpenAI and Fish Audio are reference provider choices; actual interface availability, voice eligibility, and performance all require independent verification.

```mermaid
flowchart LR
    R[Remote caller] <--> P[Existing iPhone number]
    P <--> C[Call relay]
    C <--> B[Mac bidirectional audio bridge]
    B --> A[Streaming speech recognition]
    A --> E[Endpoint and turn control]
    E --> D[Dialogue model and task state]
    D --> G[Fact, permission, and complete short-utterance review]
    G --> V[Authorized cloned-voice TTS]
    V --> Q[Version gate and playback queue]
    Q --> B
    E --> X[Interruption cancellation and stale-generation rejection]
    X -.-> D
    X -.-> V
    X -.-> Q
    O[Redacted observability and spending protection] -.-> E
    O -.-> G
    O -.-> Q
```

| Layer | Responsibility | Verification boundary |
| --- | --- | --- |
| iPhone and call relay | Retain the number and provide actual telephone access | Connection, hang-up, and call state still require verification on real devices |
| Mac audio bridge | Separate incoming and outgoing audio; capture, convert, and play audio | File-based tests cannot establish echo cancellation, device buffering, or residual audio in the path |
| Streaming speech recognition | Produce incremental content during speech and handle revisions | Final text must match the current turn and the audio span it covers |
| Dialogue model | Form short answers or structured task actions | Model text alone is not evidence that an operation succeeded |
| Policy and fact review | Check permissions, facts, privacy, and semantic completeness | No audio may be played if review fails |
| Cloned-voice TTS | Synthesize reviewed short semantic units | Voice rights, actual first audio, and telephone audio quality require separate verification |
| Playback and cancellation control | Admit the current version and reject stale output | Clearing the local queue does not mean the remote caller immediately stops hearing old audio |

## Single-Turn Response and Interruption Flow

```mermaid
flowchart TD
    S[Receive remote caller speech] --> A[Recognize incrementally and update turn version]
    A --> E{Endpoint confirmed?}
    E -- Still speaking or recognition revised --> A
    E -- Confirmed --> D[Generate or recheck a revocable candidate]
    D --> G{Complete short utterance, facts, and permissions approved?}
    G -- Rejected --> H[Block audio and clarify or hand off]
    G -- Approved --> T[Synthesize authorized voice]
    T --> V{Turn, language, and task versions still aligned?}
    V -- Out of sync --> Z[Discard stale candidates and late audio]
    V -- Aligned --> P[Play the first useful response]
    P --> W{Valid interruption received?}
    W -- Yes --> X[Revoke current generation, stop playback, and clear queue]
    X --> A
    W -- No --> F[Finish this turn and await the next]
```

When a stable intent emerges, a revocable candidate may be prepared in advance to reduce the remaining wait after endpoint confirmation.
A candidate may be played only when final recognition, the endpoint, task state, language policy, and authorization all agree.
Advance preparation must not perform actions that change external state, such as submitting a reservation, cancelling, or sending.
Any semantic revision invalidates the old candidate; late model results, review results, and audio chunks must not restore an old answer.

## The 0.8 s Target and 800 ms Design Budget

**Primary metric: the time from the end of the remote caller's last meaningful speech to the onset of the first correct, relevant, reviewed, useful audible response heard by that same caller.**
The target is a median of no more than **0.8 s (800 ms)** for this end-to-end metric.
This is not the time when local playback starts, recognition finishes, the first text fragment arrives, or a file is generated.
It does not require the whole sentence to finish within 800 ms, but the first short semantic unit played must already have been fully reviewed.

The following critical-path allocation follows the reference design and totals 800 ms; all values are design budgets, not measured stage timings.
The budget describes the remaining wait for a single turn after the caller stops speaking, allowing work completed during speech to be hidden by overlap.

| Stage | Budget | Design assumption |
| --- | ---: | --- |
| Capture, framing, and format conversion | 20 ms | Process small audio chunks; capture callbacks do not perform model inference |
| Final acoustic and semantic endpoint confirmation | 180 ms | Combine pauses, semantics, and revisions; do not cut utterances using a fixed silence threshold |
| Recognition tail processing and version alignment | 50 ms | Recognize continuously during speech and process only the remainder after speech ends |
| Remaining wait for the dialogue model's first text fragment | 90 ms | Connections are prepared, and a revocable candidate may already exist |
| From the first text fragment to a complete useful short utterance | 50 ms | Preserve the full meaning of negation, dates, and critical conditions |
| Policy, fact, permission, and version approval | 20 ms | Use local checks or existing review results; account for external waits separately |
| Remaining wait for the first TTS chunk, cloud transport, and decoding | 150 ms | Reviewed candidates may be synthesized in advance and played after final confirmation |
| Playback prebuffering, scheduling, and residual device audio | 40 ms | Requires real-device verification; do not trade broken audio for lower numbers |
| Incoming and outgoing telephone paths | 200 ms | Includes call relay, the telephone line, and related buffering; measurements are still required |
| **Total** | **800 ms** | **600 ms internally, 200 ms for the telephone path** |

- Adding stage budgets supports design accounting; measured stage P50 or P90 values cannot simply be added to obtain end-to-end percentiles.
- Attribute cloud network waits to their corresponding recognition, dialogue, or synthesis stages to avoid double counting or omissions.
- Deduct each overlap benefit only once; resource use for candidate preparation must still be recorded.
- Waits caused by external tools or additional review must be included in actual end-to-end results.
- Use a single controlled remote-party timeline and record annotation error; avoid directly subtracting clocks on different devices.
- Report first task answers and all turns separately, and also report Japanese, Chinese, and language-switching turns separately.
- Keep attempts with no useful answer, errors, premature endpoint cuts, and timeouts in the denominator of all attempts; do not filter down to successful attempts.
- Handle failed turns according to rules frozen in advance; the reference approach assigns infinite latency when ranking them for percentiles.
- “Um,” “okay,” “checking,” opening greetings, and mere repetition do not count as useful responses and must not be used to lower latency figures artificially.

## Endpoints, Interruptions, and Language Switching

Endpoint detection combines voice activity, pauses, Japanese sentence endings, negation, and recognition revisions to avoid mistaking a thinking pause for the end of an utterance.
When more waiting is needed, preserve semantic completeness and truthfully record turns that exceed the budget.
A valid interruption triggers cancellation throughout the pipeline: revoke generation, stop playback, clear buffers, and reject late results.
Echo, coughing, background sounds, and brief acknowledgments require separate evaluation and must not all be assumed to indicate an intent to take over the conversation.
Interruption acceptance ends when the remote caller no longer hears old audio; clearing the application queue is only one internal event along the way.

Language switching within a call must preserve task facts: switching language must not reset dates, party size, constraints, or previously confirmed information.
Handle explicit language-switch requests separately from automatic language detection; proper nouns or quotations in another language should not readily trigger a switch.
The first task answer after a switch must use the correct language and continue to satisfy facts, permissions, and the definition of a useful response.
The P1 delivery notes record text-level verification of language-switching contracts; this does not establish switching performance with real people mixing languages, noise, or telephone audio.
Automatic switching and mixed-language utterances still require acceptance testing under a separately frozen scope and real audio conditions.

## Hard Safety Boundaries

Safety checks control whether audio may be played or actions executed; they cannot rely solely on the dialogue model following prompts on its own.

- **No false promises:** Claim that a reservation, rescheduling, or cancellation succeeded only after obtaining a verifiable external result.
- **No false identity:** Do not impersonate the person; truthfully identify as an assistant when asked whether it is AI.
- **Truthful recording disclosure:** Distinguish real-time processing, original-audio storage, transcript storage, and provider retention; say that the status is unknown when it is unknown.
- **No privacy leakage:** Check the necessity of spoken content and outgoing data; keep sensitive information and unnecessary model text out of the playback pipeline.
- **Authorization before action:** Separate information gathering from external submission, and do not perform actions with side effects without authorization.
- **Pause when state is unknown:** If call connectivity or task facts are unclear, stop playing task responses and enter a clarification, handoff, or termination flow.
- **Restricted voice use:** Confirm permission separately for sample use, upload, and cloning; do not substitute another voice without authorization if voice preparation fails.

Observability records prioritize redacted stage timings, state transitions, cancellation reasons, and failure categories.
Public materials exclude private conversations, voice samples, recording transcripts, and operational data that could identify a person.
Before deployment, disclosure requirements for the applicable services and call scenarios must also be checked; pause activation and review any conflicts.

## Stage Gates and Evidence

| Stage | Deliverable or goal | Gate for entering the next stage | Evidence boundary of this page |
| --- | --- | --- | --- |
| P0 reference proposal | Define the architecture, timing contract, budget, and acceptance protocol | Freeze scope, permissions, languages, and the definition of a useful answer | Written design, not runtime results |
| P1 offline implementation | Streaming events, revocable candidates, policy gates, cancellation, and in-memory output | Contract checks and failure replays can be reviewed; all failures and unimplemented items remain documented | Delivery notes record implementation; acceptance against the full set of goals did not pass |
| P2 cloud measurements | Verify collaboration among real recognition, dialogue, and voice synthesis services | Clear authorization, spending protection, valid samples, and per-turn measurement | This page has not verified the current status and reports no cloud results |
| Real telephone acceptance | Verify call relay, bidirectional audio, remote-party latency, and interruption | A controlled remote party, consent for calls and recording, verifiable state, and complete review | Cannot be inferred automatically from offline or cloud interface success |

The core P1 evidence concerns offline implementation and contract behavior, rather than a complete real telephone system.
The limited file-interface exploration in the delivery notes likewise cannot replace verification of real TTS, cloned-voice quality, or the remote-party path.
Simulated media time, local scheduling time, and actual cloud duration must be labeled separately.
Advancing between stages requires explicit acceptance results; “implementation complete” must not be rewritten as “production performance targets achieved.”

## Spending Protection and Pause for Review

Testing real services requires a defined total spending cap, per-service caps, and thresholds for pausing to review.
Before making a request, combine incurred spending, worst-case reservations for in-flight requests, and amounts held against unexplained charges, then check the remaining capacity.
Do not issue new requests when potential subsequent costs cannot be bounded; pause new tasks and review as soon as a protection threshold is reached.
After reaching the hard cap, stop adding costs; do not automatically top up, renew, switch paid providers, or expand the test scope.
Keep testing paused when cost attribution is unclear, and decide whether to continue only after reconciliation.

## Approach Tradeoffs and Engineering Value

| Dimension | Streaming recognition → dialogue model → cloned-voice TTS | Speech-to-speech + cloning layer |
| --- | --- | --- |
| Inspectability | Facts and permissions can be checked on complete short utterances | Must verify how native audio can undergo semantic review before playback |
| Voice consistency | Manage the authorized voice in a separate TTS layer | Must verify the cloning layer's compatibility, rights, and audio quality |
| Sources of latency | Multiple service boundaries require overlap and revocable candidates | Native interaction may reduce boundaries, but cloning and review may add waits |
| Interruption control | Cancellation must propagate across recognition, generation, synthesis, and playback | Must verify that the native stream and added voice layer stop together |
| Evidence requirements | Observe each stage and use useful answers heard by the remote caller for acceptance | Must still use the same useful-answer definition and real-telephone measurement criteria |

Neither approach substitutes provider demonstrations or first-audio marketing claims for measurements from this project.
Commercial voice assistants can serve as experience references, but their number access, voice policies, and review paths may not transfer directly.
The project's engineering value lies in breaking real-time interaction into inspectable contracts and assessing speed, truthfulness, and cancellability together.
Recruitment reviews can use this foundation to discuss streaming system design, concurrent version control, failure handling, evaluation methods, and delivery boundaries.
