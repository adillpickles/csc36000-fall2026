# Experiment Summary

The repository contains completed experiment reports for two use cases:

- [Use Case 2: AI Writing Assistant](use_case_2.md)
- [Use Case 6: AI Study-Session Planner](use_case_6.md)

The Use Case 6 report contains the more complete and latest fault-matrix study.

## Use Case 6: AI Study-Session Planner

### Experiment objective

The application needed to:

- Produce confirmed plans containing both a room and tutor reservation.
- Complete all 60 normal requests within eight seconds.
- Complete at least 50% of requests in every required fault schedule within eight seconds.
- Return explicit failure or reduced guidance for every unfinished or unsatisfied request.
- Create exactly one notification for every completed plan.
- Avoid one-sided, partial booking transactions.

### Storage and coordination findings

- `HASH_MOD` partitioning and `SLOTS` partitioning both completed 60/60 healthy requests with P95 latency of 0.434 seconds.
- `ACK_QUORUM` and `ACK_ALL` also produced identical healthy results in the tested run.
- The healthy comparison did not establish that these settings differed in availability.
- `TWO_PC` was selected over `SAGA` for the room-and-tutor transaction.
- Under a network split:
  - `SAGA`: 34 fresh completions, 26 reduced responses, and nine partial effects.
  - `TWO_PC`: 34 fresh completions, 26 reduced responses, and no partial effects.
- Therefore, `SAGA` did not meet the complete-or-undone requirement.

### Messaging findings

- Direct requests and direct notifications completed 60/60 healthy requests with P95 0.434 seconds.
- A matched STREAM comparison also completed 60/60 with P95 0.414 seconds.
- The stream retained 60 events and had no reader lag.
- The small latency difference was insufficient to justify a broker where replay and independent readers were not required.
- Direct delivery is therefore the recommended transport.
- A retained stream would be justified if independent consumers or replay became requirements.

### Surge behavior

In matched surge experiments serving 150 offered requests:

- **DIRECT:** 120 fresh plans, 30 overload failures, P95 0.433 seconds.
- **QUEUE:** 123 caller completions, but 27 timed out at eight seconds and P95 reached eight seconds.
- The queue also allowed one booking to complete after its caller had already timed out.
- A queue improved the completed-caller count slightly but did not keep all callers within the deadline.
- Direct delivery was therefore safer for timely, honest confirmations.

### Capacity results

The maximum allowed budget used:

- 4 AI workers
- 2 concurrent computations per worker
- 8 application workers
- Queue limit 60
- 6 partitions
- 6 consumers

The protected direct surge run completed 120/150 requests, or 80%.

The default budget completed 75/150, or 50%, and rejected 75 requests. It met the minimum threshold but provided no safety margin.

### Fault-matrix findings

The protected and unprotected matrices each contained 16 schedules:

- One baseline
- Three singles
- Six ordered pairs
- Six ordered triples

Both matrices met the 50% fresh-plan threshold in every required schedule.

Key protected-matrix results:

- Baseline: 60/60 fresh.
- Slow document preparation: 52/60 fresh.
- Unavailable AI worker: 60/60 fresh.
- Surge: 120/150 fresh.
- Single slow-document schedule: 52 fresh, 8 overload failures.
- Single unavailable-worker schedule: 60 fresh.
- The best and worst combined schedules remained above their individual 50% thresholds.
- Every schedule terminated at or before the eight-second bound.
- No schedule left pending requests.
- The protected matrix recorded 60 notifications for 60 completed plans in its baseline.
- Every matrix schedule reported no partial booking effects.

The unprotected matrix generally produced more failures, including dependency errors and overload refusals. The protection chain did not eliminate overload, but it converted several failures into explicit overload or reduced outcomes.

### Most important single-fault observations

- Slow document work held AI capacity longer and converted 8 requests into overload failures.
- A worker outage caused 12 dependency errors in the unprotected run.
- The protected configuration rotated work and allowed all 60 requests to complete.
- The surge rejected or overloaded excess submissions instead of leaving them pending.

### Lost-reply and retry findings

A separate lost-reply probe completed:

- 60/60 requests
- 60 notification records
- No partial transactions
- 45 requests required a second worker attempt
- P95 of 1.047 seconds

Retry plus idempotency prevented duplicate booking side effects.

### Mitigation order

The primary chain was:

```text
deadline -> bulkhead -> graceful degradation -> idempotency
-> retry -> circuit breaker -> attempt timeout -> worker
```

This reduced overload availability problems but still had to respect the total eight-second deadline.

An alternate chain moved bulkhead inside retry:

```text
deadline -> graceful degradation -> idempotency -> retry
-> bulkhead -> circuit breaker -> attempt timeout -> worker
```

Across three tested schedules, the alternate chain:

- Increased fresh completions.
- Changed explicit overload failures into reduced guidance.
- Slightly increased P95 in two samples.
- Did not establish a universally superior configuration.

### Recovery and streaming findings

- A STREAM notification setup retained events until readers processed them.
- With inbox deduplication, 60 completed plans produced 60 notification records.
- Without inbox deduplication, 105 records were produced for 60 plans: 45 repeated effects.
- The inbox solved reader-level duplicate effects, while the outbox only protected publication intent.
- Replay and 120-second retention retained 60 events but did not prove real broker durability.

### Final Use Case 6 recommendation

The report recommends:

- 4 AI workers x 2 concurrent computations
- 8 application workers
- 60 waiting-request capacity
- 6 partitions and 6 consumers
- `TWO_PC`
- Direct request delivery
- Direct notification activity
- Eight-second deadline
- Bulkhead
- Graceful degradation
- Idempotency
- Retry, maximum three attempts
- Circuit breaker
- Four-second attempt timeout

This configuration met:

- The healthy 60/60 requirement
- Every 16-schedule protected and unprotected matrix threshold
- Notification-cardinality checks
- No-partial-effect checks
- The separate `TWO_PC` network-split probe

The configuration did not prove real production durability or real reservation behavior. The lab does not provide real network partitions, a durable broker, a real calendar system, real autoscaling, or real AI inference.

## Use Case 2: AI Writing Assistant

### Healthy behavior

- All 60 healthy requests completed.
- P50 latency was approximately 0.291 seconds.
- P95 latency was approximately 0.351 seconds.
- No requests remained pending.

### Storage findings

- `ACK_QUORUM` observed fewer write failures and run failures than `ACK_ALL` during storage loss.
- `ACK_QUORUM`: 6 write failures and 6 run failures.
- `ACK_ALL`: 15 write failures and 15 run failures.
- Both configurations retained six view mismatches.
- Thus, ACK settings improved availability differently but did not guarantee correctness.
- `LOG` replication and `MONOTONIC_READS` both completed 60/60 in healthy tests, but their failure tolerance was not established.

### Messaging findings

- `DIRECT`: P50 approximately 0.291 seconds, P95 0.351 seconds.
- `STREAM`: P50 approximately 0.397 seconds, P95 0.498 seconds.
- STREAM supported independent memory and archive readers and retained events.
- Direct delivery was faster in the healthy comparison.
- STREAM was preferred for temporal decoupling and replayable history.

### Fault-matrix findings

The unprotected matrix showed:

- Lost replies were the most damaging fault.
- Lost-reply alone completed only 15/60 requests.
- Slow consumers alone completed 60/60.
- Storage loss alone completed 60/60 but caused write and view correctness failures.
- Fault order substantially changed the outcome.
- Stored completion counts were insufficient when write acknowledgments or immediate reads failed.

The protected matrix completed all 60 requests in all 16 schedules and left no pending work. However:

- Storage-loss schedules still observed write failures.
- Protected runs still recorded view mismatches.
- The protections improved request completion but did not guarantee distributed-storage correctness.

### Retry and idempotency findings

In the essential lost-reply test:

- 60 requests entered retry.
- 45 replies were lost.
- 90 retries occurred.
- 90 duplicate requests were suppressed.
- Only 15 requests completed.
- 45 requests ended in dependency errors.

Idempotency prevented duplicate usage charges, but bounded retries did not restore availability under the continuing fault.

### Streaming recovery findings

- Slow history consumers did not prevent user-facing completion.
- Late events were replayed, and 11 stale memory updates were rejected.
- Duplicate event delivery created 105 archive updates for 60 revisions.
- Idempotency prevented duplicate usage charges, but it did not ensure exactly-once archive storage.

### Final Use Case 2 conclusion

Use Case 2 concluded that:

- STREAM is appropriate for independent memory and archive readers.
- Retry and idempotency improve safety.
- Deadlines and attempt timeouts improve request handling.
- Session ordering should prevent stale revisions from overwriting newer revisions.
- Archive delivery needs explicit deduplication.
- A completed caller response is not sufficient; the system must verify write acknowledgment and immediate-read correctness.
- The healthy and protected tests improved availability, but no tested configuration demonstrated every storage-correctness and exactly-once requirement.

## Evidence locations

- [Use Case 6 evidence](submission_evidence/use_case_6/)
- [Use Case 2 evidence](submission_evidence/use_case_2/)

## Scope and writing-plan confirmation

The evidence supports a full essay organized around **Use Case 6 as the primary case** and **Use Case 2 as a shorter comparison**. This arrangement allows the Study-Session Planner to receive the greatest attention because it provides both complete fault matrices and a more extensive test of atomic transactions. Use Case 2 can show that a writing assistant has different but related requirements: freshness, acknowledged storage, stale-read prevention, and one-time history updates.

The final prose should use eleventh-grade vocabulary, flowing paragraphs, compact tables, and a formal class-paper structure. A ten-page target of approximately 2,500 to 3,000 words, with double spacing, is reasonable if the full evidence is discussed in a standard academic format. The exact class header cannot yet be completed from the evidence. The available information is Amanda Farghli's name, but the course number and professor name are not recorded in the report. A header placeholder should read:

```text
Amanda Farghli
[Course Number and Section]
[Professor's Name]
December 18, 2026
```

## Complete Use Case 6 fault-matrix results

For this case, A is slow document preparation, B is an unavailable AI worker, and C is a demand surge. The offered count includes every base and surge submission. Fresh completion means a completed response with the complete two-record transaction. In the tables, P50 and P95 are measured in simulated seconds.

### Unprotected Use Case 6 matrix

The unprotected matrix used the default storage settings except for `TWO_PC`, four AI workers, two computations per worker, eight application workers, and the 60-request queue limit.

| Schedule | Offered | Fresh | Dependency errors | Overload | Reduced | P50 | P95 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Baseline | 60 | 60 | 0 | 0 | 0 | 0.359 | 0.434 |
| A: slow documents | 60 | 56 | 0 | 4 | 0 | 0.397 | 3.408 |
| B: worker unavailable | 60 | 48 | 12 | 0 | 0 | 0.341 | 0.433 |
| C: surge | 150 | 150 | 0 | 0 | 0 | 0.364 | 0.434 |
| A -> B | 60 | 49 | 8 | 3 | 0 | 0.380 | 3.406 |
| A -> C | 120 | 66 | 0 | 54 | 0 | 0.309 | 3.414 |
| B -> A | 60 | 45 | 12 | 3 | 0 | 0.351 | 3.382 |
| B -> C | 120 | 93 | 27 | 0 | 0 | 0.332 | 0.434 |
| C -> A | 150 | 98 | 0 | 52 | 0 | 0.355 | 3.351 |
| C -> B | 150 | 128 | 22 | 0 | 0 | 0.355 | 0.433 |
| A -> B -> C | 90 | 58 | 15 | 17 | 0 | 0.332 | 3.394 |
| A -> C -> B | 120 | 61 | 12 | 47 | 0 | 0.303 | 3.414 |
| B -> A -> C | 90 | 51 | 19 | 20 | 0 | 0.313 | 3.382 |
| B -> C -> A | 120 | 74 | 27 | 19 | 0 | 0.317 | 3.312 |
| C -> A -> B | 150 | 93 | 11 | 46 | 0 | 0.343 | 3.351 |
| C -> B -> A | 150 | 110 | 22 | 18 | 0 | 0.348 | 0.437 |

The unprotected worker-outage schedules produced dependency errors rather than fresh plans. The surge schedules frequently caused overload refusals. Slow-document faults caused P95 to rise to approximately 3.3 to 3.4 seconds, while schedules in which slow documents were not active usually remained near 0.43 seconds.

### Protected Use Case 6 matrix

The protected matrix added an eight-second overall deadline, bulkhead, graceful degradation, idempotency, transient retry, circuit breaker, and four-second attempt timeout. It used a maximum of three attempts and exponential backoff.

| Schedule | Offered | Fresh | Dependency errors | Overload | Reduced | P50 | P95 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Baseline | 60 | 60 | 0 | 0 | 0 | 0.359 | 0.434 |
| A: slow documents | 60 | 52 | 0 | 8 | 0 | 0.380 | 3.414 |
| B: worker unavailable | 60 | 60 | 0 | 0 | 0 | 0.377 | 0.609 |
| C: surge | 150 | 120 | 0 | 30 | 0 | 0.348 | 0.433 |
| A -> B | 60 | 52 | 0 | 8 | 0 | 0.397 | 3.521 |
| A -> C | 120 | 73 | 0 | 47 | 0 | 0.321 | 3.406 |
| B -> A | 60 | 53 | 0 | 5 | 2 | 0.397 | 3.521 |
| B -> C | 120 | 104 | 0 | 16 | 0 | 0.359 | 0.609 |
| C -> A | 150 | 95 | 0 | 55 | 0 | 0.329 | 3.321 |
| C -> B | 150 | 120 | 0 | 30 | 0 | 0.363 | 0.612 |
| A -> B -> C | 90 | 64 | 0 | 26 | 0 | 0.374 | 3.433 |
| A -> C -> B | 120 | 71 | 0 | 49 | 0 | 0.334 | 3.433 |
| B -> A -> C | 90 | 62 | 0 | 25 | 3 | 0.366 | 3.382 |
| B -> C -> A | 120 | 88 | 0 | 30 | 2 | 0.355 | 0.974 |
| C -> A -> B | 150 | 91 | 0 | 57 | 2 | 0.341 | 3.321 |
| C -> B -> A | 150 | 102 | 0 | 46 | 2 | 0.355 | 0.921 |

The protected matrix removed the dependency-error outcomes and in several schedules replaced the unprotected worker failures with retries or overload. It did not remove slow-document P95 effects. In the slow-document schedules, P95 remained approximately 3.3 to 3.5 seconds, although each schedule still ended before the eight-second bound. Reductions were rare and appeared only after overload or retries could not produce a fresh booking.

## Alternate Use Case 6 mitigation order

The primary protected chain placed the bulkhead outside retry:

```text
deadline -> bulkhead -> graceful degradation -> idempotency
-> retry -> circuit breaker -> attempt timeout -> worker
```

The alternate chain placed the bulkhead inside retry:

```text
deadline -> graceful degradation -> idempotency -> retry
-> bulkhead -> circuit breaker -> attempt timeout -> worker
```

This alternative allowed admission capacity to be released during retry backoff. It also converted capacity failures into reduced guidance in the tested schedules rather than leaving them as overload refusals.

| Schedule | Chain | Fresh | Overload | Reduced | P50 | P95 |
|---|---|---:|---:|---:|---:|---:|
| A -> C | Primary | 73/120 | 47 | 0 | 0.321 | 3.406 |
| A -> C | Alternate | 83/120 | 0 | 37 | 0.558 | 3.551 |
| A -> B -> C | Primary | 64/90 | 26 | 0 | 0.374 | 3.433 |
| A -> B -> C | Alternate | 68/90 | 0 | 22 | 0.600 | 3.608 |
| C -> B -> A | Primary | 102/150 | 46 | 2 | 0.355 | 0.921 |
| C -> B -> A | Alternate | 129/150 | 0 | 21 | 0.505 | 1.015 |

The alternate chain improved fresh completions in all three samples, but it produced more reduced guidance and higher P50 and P95 latency. The largest improvement was in C -> B -> A, where fresh plans increased from 102 to 129 while overload dropped from 46 to zero. Reduced guidance rose from 2 to 21. This evidence demonstrates a tradeoff: the alternate chain made better use of admission capacity but made more requests explicitly finish as guidance instead of confirmed bookings.

## Complete Use Case 2 matrix results

For Use Case 2, A is a lost AI-worker reply, B is a slow history consumer, and C is storage-node loss.

### Unprotected Use Case 2 matrix

| Schedule | Offered | Completed | P50 | P95 |
|---|---:|---:|---:|---:|
| Baseline | 60 | 60 | 0.271 | 0.331 |
| A: lost reply | 60 | 15 | 0.271 | 0.331 |
| B: slow consumer | 60 | 60 | 0.271 | 0.331 |
| C: storage loss | 60 | 60 | 0.271 | 0.331 |
| A -> B | 60 | 15 | 0.271 | 0.331 |
| A -> C | 60 | 15 | 0.271 | 0.331 |
| B -> A | 60 | 30 | 0.271 | 0.331 |
| B -> C | 60 | 60 | 0.271 | 0.331 |
| C -> A | 60 | 30 | 0.271 | 0.331 |
| C -> B | 60 | 60 | 0.271 | 0.331 |
| A -> B -> C | 60 | 15 | 0.271 | 0.331 |
| A -> C -> B | 60 | 15 | 0.271 | 0.331 |
| B -> A -> C | 60 | 30 | 0.271 | 0.331 |
| B -> C -> A | 60 | 45 | 0.271 | 0.331 |
| C -> A -> B | 60 | 30 | 0.271 | 0.331 |
| C -> B -> A | 60 | 45 | 0.271 | 0.331 |

These completion counts do not all represent correct work. Storage-loss schedules completed their callers but can still contain failed writes or mismatched reads.

### Protected Use Case 2 matrix

The protected chain was:

```text
deadline -> queue -> retry -> circuit breaker
-> attempt timeout -> worker
```

The deadline was five seconds, the attempt timeout was 500 milliseconds, the queue limit was 12, the maximum attempt count was 3, and exponential backoff with jitter was enabled.

| Schedule | Offered | Completed | P50 | P95 |
|---|---:|---:|---:|---:|
| Baseline | 60 | 60 | 0.271 | 0.331 |
| A: lost reply | 60 | 60 | 0.639 | 0.769 |
| B: slow consumer | 60 | 60 | 0.271 | 0.331 |
| C: storage loss | 60 | 60 | 0.271 | 0.331 |
| A -> B | 60 | 60 | 0.639 | 0.769 |
| A -> C | 60 | 60 | 0.639 | 0.769 |
| B -> A | 60 | 60 | 0.334 | 0.750 |
| B -> C | 60 | 60 | 0.271 | 0.331 |
| C -> A | 60 | 60 | 0.334 | 0.750 |
| C -> B | 60 | 60 | 0.271 | 0.331 |
| A -> B -> C | 60 | 60 | 0.639 | 0.769 |
| A -> C -> B | 60 | 60 | 0.639 | 0.769 |
| B -> A -> C | 60 | 60 | 0.334 | 0.750 |
| B -> C -> A | 60 | 60 | 0.297 | 0.699 |
| C -> A -> B | 60 | 60 | 0.334 | 0.750 |
| C -> B -> A | 60 | 60 | 0.297 | 0.699 |

The protection chain restored caller completion during lost replies but increased P95 in affected schedules from 0.331 seconds to 0.769 seconds. It did not remove distributed-storage correctness failures.

## Circuit breaker, retry, and bulkhead settings

Use Case 6 used a circuit breaker threshold of two failures with a two-second cooldown. It allowed a maximum of three attempts, used exponential backoff, used transient retry policy, and gave each attempt a four-second timeout. The overall deadline was eight seconds. The bulkhead was divided into quick and document-task capacity, with the service setup using eight application workers and a queue limit of 60. It did not create additional AI-worker capacity.

Use Case 2 used a circuit breaker threshold of two failures with a two-second cooldown as well. The protected matrix used a five-second overall deadline, 500-millisecond attempt timeout, maximum of three attempts, exponential backoff, and jitter. The queue limit was 12. This configuration used four application workers and two AI workers. The queue was not a separate set of AI workers.

No exact circuit-breaker timeout threshold beyond the two-failure opening threshold is recorded in the configuration. The evidence should not invent a failure percentage or a production-style breaker window.

## Architecture and simulator setup

The lab is a Python application, with `distributed_ai_lab.py` serving as the student-facing entry point. It imports the local lab CLI and Week 6 engine and uses in-process links rather than separate services or processes. Its fixed AI responses, storage nodes, and message readers run on one machine. The saved evidence includes JSON summaries, JSONL request and event records, telemetry SQLite databases, and application SQLite state.

The supplied environment used Python 3.12 or later and a local virtual environment. The evidence was run on Windows, as shown by saved executable paths under `C:\Users\...\.venv-ai-lab\Scripts\python.exe`. The exact CPU, memory, and disk specifications were not recorded, so hardware details cannot be reported from the evidence. The simulator's response times are simulated seconds, not production benchmarks.

Use Case 6 follows this workflow. The request handler receives a plan request and can call an AI worker directly or through a selected transport. The worker returns a fixed example plan after simulated work time. The service then coordinates room and tutor records in a two-record transaction. The storage nodes place the two keys according to the partitioning, routing, replication, write-completion, and election settings. If the transaction succeeds, the notification activity records a confirmation. If it fails, the caller may receive reduced guidance or an explicit failure, but neither should be presented as a confirmed booking.

Use Case 2 follows a separate pipeline. A request reaches an AI worker, which generates a fixed revision. The service stores the revision and updates the conversation's latest-revision memory and revision-history archive. The two history activities can process completion events independently through the retained stream. The writer must check both storage acknowledgment and immediate-read correctness rather than relying only on the local request result.

The lab is deterministic for a selected seed. Use Case 6 offered 60 base requests at three arrivals per simulated second, with the selected surge adding 90 submissions for 150 total. Use Case 2 offered 60 base requests under the same base arrival rate and used the same fault timing for matched matrix schedules.

## Fault injection and failure setup

The selected faults began at five, ten, and fifteen simulated seconds and recovered at 25 seconds. The observation periods were 60 seconds for Use Cases 2 and 6. This makes the same base workload and resource budget comparable across different fault orders.

Slow document preparation in Use Case 6 holds document work longer in the simulated preparation step and occupies worker or application capacity. The unavailable-AI-worker fault makes a selected worker refuse new attempts until recovery. The surge adds two submissions per selected scheduled arrival in Use Case 6, producing 150 offered requests. The network-split probe separates storage participants and tests whether a booking leaves only one reservation side present.

Use Case 2 lost replies by preventing the caller's worker reply from reaching the waiting service. The consumer-slow fault slows the history reader. Storage loss temporarily makes a storage node unreachable without deleting its stored data. Late events delay the publication of older revisions, while duplicate delivery repeats an event to test consumer and archive behavior.

These faults are injected as simulated conditions inside the Python engine. They are not real process crashes, real broker failures, real storage-node outages, or independent operating-system containers.

## Explaining Use Case 2 view mismatches and stale updates

The storage-loss evidence for `ACK_QUORUM` reported six write failures, six run failures, and six view mismatches. `ACK_ALL` reported 15 write failures, 15 run failures, and six view mismatches. The mismatch count means the lab observed a read or view that did not match the revision or value expected by the caller. It does not provide a single one-line technical cause, but it is consistent with the simulated storage failure preventing the required write acknowledgement or matching read from succeeding.

The protected storage-loss matrix reported 18 write failures, 18 run failures, and 18 view mismatches. This can occur even when all 60 callers complete because caller completion was recorded separately from the correctness checks performed against distributed storage and its view.

The late-event run produced 15 delayed publications and 11 stale-memory-update counts. This means 15 event publications were delayed, but the memory reader rejected 11 older updates rather than allowing them to replace a newer sequence. The archive still recorded 60 unique revisions, and reader lag was zero. The result demonstrates stale-update protection, not a guarantee of real distributed consensus.
