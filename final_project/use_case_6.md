# Individual report: use case 6 — AI study-session planner

**Due:** December 16, 2026, 6:30 p.m.

- Student name: Amanda Farghli
- Group: Group 2
- Repository checkout commit used for the experiments: `c5cfb88b2ab7f932ae81135d77e2ca06e8febebf`
- Final exam choice: Individual presentation (up to six minutes).

## 1. My use case and its required outcomes

A student asks the campus assistant to arrange a room and tutor. The request handler admits the request, an AI worker prepares a plan, storage records both reservation sides, and a notification activity records the confirmation. The lab uses fixed example responses and simulated storage/notification records; it does not call an AI model, reserve a real room or tutor, or send an actual notification.

The fixed requirements in [the case description](use_cases/use_case_6.md) are:

- **Normal service:** all 60 submissions receive fresh plans within eight simulated seconds. Every completed plan has both transaction records and no observed partial effect.
- **Assigned failures:** in each required schedule, at least half of all offered submissions receive fresh, fully coordinated plans within eight seconds. Every remaining submission must terminate within eight seconds as explicitly reduced guidance or an explicit failure, never as a confirmed booking.
- **Notifications and correctness:** by 60 seconds, each unique completed plan has exactly one notification record. Reduced-only requests have no booking-confirmation record. Any transaction with only one side present is a contract failure, even if the caller was later given guidance.
- **Essential checks:** exercise bulkheads, graceful degradation, and retries/idempotency with slow document work and an unavailable AI worker. Also run a single network-partition transaction probe and check the eight-second response bound. The 50% useful-plan target does not apply to that separate partition probe.

The shared assessment rules use 60 base submissions at three arrivals per simulated second, faults starting at 5, 10, and 15 seconds and recovering at 25 seconds, and a 60-second observation period. The resource limits are four AI workers with two concurrent computations each, eight application workers, 60 waiting requests, 200 pending outbox records, six partitions, and six consumers per reader group. Fault schedules overlap. The full rules are in the [project README](README.md).

## 2. Storage and coordination decisions

The default healthy comparison used four AI workers × two concurrent computations, eight application workers, a queue limit of 60, six partitions/consumers, and the case defaults. The selected storage configuration is `HASH_MOD`, `FORWARD`, owner-based leader replication, `STATE`, `ACK_QUORUM`, `APP_RECONCILE`, `AT_LEAST_ONCE` with `LOG` resume, `MONOTONIC_READS`, `RAFT_STYLE`, and `TWO_PC` for the two booking records.

| Topic | Choice | Alternative or relevance | Tradeoff and evidence |
|---|---|---|---|
| Partitioning | `HASH_MOD` | Changed to `SLOTS` once. | Both healthy runs completed 60/60 with no partial effects and the same 0.434 s P95. The test did not show a benefit for changing placement. [HASH_MOD baseline](submission_evidence/use_case_6/run-20261216-175353-92ff9a/) · [SLOTS](submission_evidence/use_case_6/run-20261216-175521-22d2eb/) |
| Request routing | `FORWARD` | `CLIENT_AWARE` or `DIRECTORY_TIER` could locate an owner differently. | Routing matters when the two booking keys have different owners, but I did not isolate routing under a storage fault. Extra lookup/forwarding can cost time; do not infer a benefit from the mode name. |
| Leader replication | Owner-based (`OWNER`, represented as the default empty mode). | `SINGLE_LEADER` or `MULTI_LEADER`. | One owner is simpler for writes; multi-leader coordination could improve write availability but adds conflict risk. This was not varied independently. |
| Replication | `STATE` | `LOG` or `LOG_WITH_SNAPSHOT`. | Replication is necessary for node recovery, but the case's decisive evidence is whether the two-record transaction is complete. I did not compare replication modes under fault. |
| Write completion | `ACK_QUORUM` | Changed to `ACK_ALL` once. | Both healthy runs completed 60/60 with no partial effects and 0.434 s P95. `ACK_ALL` can require more acknowledgements and become less available during a partition; the healthy comparison alone cannot establish that tradeoff. [ACK_QUORUM baseline](submission_evidence/use_case_6/run-20261216-175353-92ff9a/) · [ACK_ALL](submission_evidence/use_case_6/run-20261216-175357-81797c/) |
| Conflict resolution | `APP_RECONCILE` | `OP_CRDT` or `STATE_CRDT`. | Room and tutor are separate records, so concurrent edits are not central in this workload. Application reconciliation is the conservative choice; no conflict-resolution advantage was measured. |
| Processing guarantees and resume | `AT_LEAST_ONCE` with `LOG`. | `AT_MOST_ONCE` risks omission; exactly-once modes and snapshots have different coordination costs. | This controls the lab's one-step storage workflow, not worker retries or notification deduplication. No independent mode comparison was made. |
| Session models | `MONOTONIC_READS` | `READ_OWN_WRITES` or `NO_SESSION`. | A read after a write should not appear to go backwards, but session consistency does not make the two-record transaction atomic. The case default was retained. |
| Leader election | `RAFT_STYLE` | `BULLY` or `RING`. | Election is a storage-coordinator setup/recovery decision, not a per-booking action. I did not infer a result from the AI-worker outage, which is a different fault. |
| Atomic commit | `TWO_PC` | Changed from the case default `SAGA`. | In a matched network-split probe, `SAGA` left partial effects for 9 requests; `TWO_PC` left none. Both had 34 completed and 26 reduced responses, all within 8 seconds. Two-phase commit sacrifices availability when participants cannot coordinate, but it met this case's complete-or-undone safety check. [SAGA probe](submission_evidence/use_case_6/run-20261216-175606-a20539/) · [TWO_PC probe](submission_evidence/use_case_6/run-20261216-175607-c3e237/) · [healthy TWO_PC comparison](submission_evidence/use_case_6/run-20261216-175356-23eaf5/) |

The three one-at-a-time healthy setting changes were `partitioning: HASH_MOD → SLOTS`, `write-completion: ACK_QUORUM → ACK_ALL`, and `atomic-commit: SAGA → TWO_PC`. They all had the same healthy response and record results. The network-split comparison, not the healthy tests, is the evidence for preferring `TWO_PC`.

## 3. Messaging and streaming

The required activity is `notifications`. I keep request delivery direct and use a direct notification activity in the recommended configuration. A retained stream is useful if independent readers need replayable history, but this case has one simulated notification record and does not require independent readers.

| Configuration | Result | Decision |
|---|---|---|
| `DIRECT`, events | 60/60 completed; 60 notices; P95 0.434 s. | Short healthy path, no broker dependency. [Direct baseline](submission_evidence/use_case_6/run-20261216-175356-23eaf5/) |
| `STREAM`, events | 60/60 completed; 60 notices; 60 retained events; no reader lag; P95 0.414 s. | A small healthy comparison; the 0.020 s difference is simulated and does not establish a production speed advantage. Retention and replay do not justify operating a broker for this single-reader case. [Matched stream run](submission_evidence/use_case_6/run-20261216-180351-f73ac6/) |

### Getting requests to the AI worker

For the matched surge comparison, both runs used 60 base submissions, the same protection chain and resource budget, `--messaging-use requests`, and `surge@5s` through 25 seconds. The surge raised the offered workload to 150:

- **DIRECT:** 120 fresh completed plans, 30 explicit overload failures, no pending work, P95 0.433 s. [Evidence](submission_evidence/use_case_6/run-20261216-180628-3ba36a/)
- **QUEUE:** 123 callers completed and 27 timed out at the eight-second deadline; P95 was 8.0 s. The queue started 143 worker calls. Its records show 124 successful transactions/notices, including request `case-6-0040-2`, whose caller timed out at 8.0 s but whose booking transaction completed. This is a late side effect after the caller stopped waiting. [Evidence](submission_evidence/use_case_6/run-20261216-180629-6f45de/)

The queue completed three more callers than DIRECT in this run, but pushed the P95 to the deadline and allowed work to complete after one caller timed out. The case needs a timely, honest confirmation more than it needs buffered work, so I prefer DIRECT. A queue can distribute work and absorb bursts, but it does not add AI-worker capacity; its consumers and partitions constrain concurrent handling. If a broker is unavailable, queued handoff can fail or wait. An outbox can preserve publication intent but cannot make the student's deadline pause. These last points are design expectations from the [lab reference](LAB_REFERENCE.md), not measurements from this surge comparison.

For the capacity tradeoff, the same protected DIRECT surge run at the maximum allowed budget produced 120/150 fresh plans (80%). At the default-sized budget—two AI workers × two slots, four application workers, queue limit 20, three partitions, and two consumers—it produced 75/150 (50%) and 75 overload failures. Both are within the stated limits; the lower budget just reaches the failure target with no margin. [Maximum-budget run](submission_evidence/use_case_6/run-20261216-180628-3ba36a/) · [Default-budget run](submission_evidence/use_case_6/run-20261216-180630-621af9/)

### Notification delivery, duplicates, and replay

With `STREAM`, notifications, and an injected duplicate delivery, `--inbox on` produced exactly 60 notification records for 60 completed plans. Turning the inbox off produced 105 notification records: 45 repeated effects. Both runs processed the deliveries by the stop time. The inbox suppresses duplicate event effects; the outbox alone would protect publication intent, not deduplicate reader effects. [Inbox on](submission_evidence/use_case_6/run-20261216-175820-20ee16/) · [Inbox off](submission_evidence/use_case_6/run-20261216-175820-954485/)

I also enabled `--replay on` with 120-second retention in a healthy stream run. It retained 60 events and recorded 60 notices. Retention/replay is useful for independent rebuilding, but the lab does not model broker disk failure or an external email recipient. The stream and duplicate tests are simulations of delivery and processing, not evidence that a real broker or notification provider is exactly-once. [Replay/retention run](submission_evidence/use_case_6/run-20261216-175819-f70d4a/)

## 4. My three problems and predictions

| Problem | CLI name | Why it matters and prediction |
|---|---|---|
| Slow plan preparation holds capacity longer. | `slow-documents` | Progressive collapse/timeout risk: expect more waiting or admission refusals; fresh work can still finish if it remains within eight seconds. |
| One AI worker refuses new attempts until recovery. | `ai-worker-unavailable` | Retries should rotate to healthy workers; bounded retries should improve fresh completion, while the breaker limits repeated calls to a failing worker. |
| Incoming demand temporarily increases. | `surge` | A thundering-herd/overload probe: offered submissions rise, but worker capacity does not. Expect shedding or longer waits; count all added requests in the denominator. |

The additional lost-reply probe exercises retries/idempotency directly. With the final chain, 45 requests used a second worker attempt; all 60 completed, with 60 notices and no partial transaction effect. [Lost-reply evidence](submission_evidence/use_case_6/run-20261216-180222-2f171a/)

## 5. Experiments and evidence

The unprotected matrix command was:

```text
python final_project/distributed_ai_lab.py matrix --use-case 6 --problems slow-documents ai-worker-unavailable surge --duration 60s --recover-at 25s --fault-spacing 5s --runners 4 --runner-capacity 2 --workers 8 --queue-limit 60 --partitions 6 --consumers 6 --pending-limit 200 --event-use notifications --atomic-commit TWO_PC
```

The protected matrix used the same workload, faults, modes, and capacity, adding:

```text
python final_project/distributed_ai_lab.py matrix --use-case 6 --problems slow-documents ai-worker-unavailable surge --duration 60s --recover-at 25s --fault-spacing 5s --runners 4 --runner-capacity 2 --workers 8 --queue-limit 60 --partitions 6 --consumers 6 --pending-limit 200 --event-use notifications --atomic-commit TWO_PC --mitigation deadline --mitigation bulkhead --mitigation degrade --mitigation idempotency --mitigation retry --mitigation circuit-breaker --mitigation attempt-timeout --deadline 8s --attempt-timeout 4s --max-attempts 3
```

The complete 16-child evidence folders are [unprotected matrix](submission_evidence/use_case_6/matrix-20261216-175624-213d81/) and [protected matrix](submission_evidence/use_case_6/matrix-20261216-180221-d63919/). Each child contains its command/config, summary, request/observation records, and SQLite state. In the table, U is unprotected and P is protected. `fresh` means completed with `transaction_ok=true` and no partial effect. Other status counts are explicit terminal failures (`overloaded` or `dependency-error`) or reduced guidance (`degraded`). The threshold column is `ceil(0.5 × offered)`.

| Schedule (A=slow documents, B=worker unavailable, C=surge) | Minimum fresh | U: fresh / offered; other outcomes | P: fresh / offered; other outcomes | U / P evidence | Verdict |
|---|---:|---|---|---|---|
| Baseline | 60 | 60/60; none | 60/60; none | [U](submission_evidence/use_case_6/matrix-20261216-175624-213d81/00-baseline/) / [P](submission_evidence/use_case_6/matrix-20261216-180221-d63919/00-baseline/) | Met |
| A | 30 | 56/60; 4 overloaded | 52/60; 8 overloaded | [U](submission_evidence/use_case_6/matrix-20261216-175624-213d81/01-slow-documents/) / [P](submission_evidence/use_case_6/matrix-20261216-180221-d63919/01-slow-documents/) | Met |
| B | 30 | 48/60; 12 dependency errors | 60/60; none | [U](submission_evidence/use_case_6/matrix-20261216-175624-213d81/02-ai-worker-unavailable/) / [P](submission_evidence/use_case_6/matrix-20261216-180221-d63919/02-ai-worker-unavailable/) | Met |
| C | 75 | 150/150; none | 120/150; 30 overloaded | [U](submission_evidence/use_case_6/matrix-20261216-175624-213d81/03-surge/) / [P](submission_evidence/use_case_6/matrix-20261216-180221-d63919/03-surge/) | Met |
| A→B | 30 | 49/60; 8 dependency errors, 3 overloaded | 52/60; 8 overloaded | [U](submission_evidence/use_case_6/matrix-20261216-175624-213d81/04-slow-documents-then-ai-worker-unavailable/) / [P](submission_evidence/use_case_6/matrix-20261216-180221-d63919/04-slow-documents-then-ai-worker-unavailable/) | Met |
| A→C | 60 | 66/120; 54 overloaded | 73/120; 47 overloaded | [U](submission_evidence/use_case_6/matrix-20261216-175624-213d81/05-slow-documents-then-surge/) / [P](submission_evidence/use_case_6/matrix-20261216-180221-d63919/05-slow-documents-then-surge/) | Met |
| B→A | 30 | 45/60; 12 dependency errors, 3 overloaded | 53/60; 5 overloaded, 2 degraded | [U](submission_evidence/use_case_6/matrix-20261216-175624-213d81/06-ai-worker-unavailable-then-slow-documents/) / [P](submission_evidence/use_case_6/matrix-20261216-180221-d63919/06-ai-worker-unavailable-then-slow-documents/) | Met |
| B→C | 60 | 93/120; 27 dependency errors | 104/120; 16 overloaded | [U](submission_evidence/use_case_6/matrix-20261216-175624-213d81/07-ai-worker-unavailable-then-surge/) / [P](submission_evidence/use_case_6/matrix-20261216-180221-d63919/07-ai-worker-unavailable-then-surge/) | Met |
| C→A | 75 | 98/150; 52 overloaded | 95/150; 55 overloaded | [U](submission_evidence/use_case_6/matrix-20261216-175624-213d81/08-surge-then-slow-documents/) / [P](submission_evidence/use_case_6/matrix-20261216-180221-d63919/08-surge-then-slow-documents/) | Met |
| C→B | 75 | 128/150; 22 dependency errors | 120/150; 30 overloaded | [U](submission_evidence/use_case_6/matrix-20261216-175624-213d81/09-surge-then-ai-worker-unavailable/) / [P](submission_evidence/use_case_6/matrix-20261216-180221-d63919/09-surge-then-ai-worker-unavailable/) | Met |
| A→B→C | 45 | 58/90; 15 dependency errors, 17 overloaded | 64/90; 26 overloaded | [U](submission_evidence/use_case_6/matrix-20261216-175624-213d81/10-slow-documents-then-ai-worker-unavailable-then-surge/) / [P](submission_evidence/use_case_6/matrix-20261216-180221-d63919/10-slow-documents-then-ai-worker-unavailable-then-surge/) | Met |
| A→C→B | 60 | 61/120; 12 dependency errors, 47 overloaded | 71/120; 49 overloaded | [U](submission_evidence/use_case_6/matrix-20261216-175624-213d81/11-slow-documents-then-surge-then-ai-worker-unavailable/) / [P](submission_evidence/use_case_6/matrix-20261216-180221-d63919/11-slow-documents-then-surge-then-ai-worker-unavailable/) | Met |
| B→A→C | 45 | 51/90; 19 dependency errors, 20 overloaded | 62/90; 25 overloaded, 3 degraded | [U](submission_evidence/use_case_6/matrix-20261216-175624-213d81/12-ai-worker-unavailable-then-slow-documents-then-surge/) / [P](submission_evidence/use_case_6/matrix-20261216-180221-d63919/12-ai-worker-unavailable-then-slow-documents-then-surge/) | Met |
| B→C→A | 60 | 74/120; 27 dependency errors, 19 overloaded | 88/120; 30 overloaded, 2 degraded | [U](submission_evidence/use_case_6/matrix-20261216-175624-213d81/13-ai-worker-unavailable-then-surge-then-slow-documents/) / [P](submission_evidence/use_case_6/matrix-20261216-180221-d63919/13-ai-worker-unavailable-then-surge-then-slow-documents/) | Met |
| C→A→B | 75 | 93/150; 11 dependency errors, 46 overloaded | 91/150; 57 overloaded, 2 degraded | [U](submission_evidence/use_case_6/matrix-20261216-175624-213d81/14-surge-then-slow-documents-then-ai-worker-unavailable/) / [P](submission_evidence/use_case_6/matrix-20261216-180221-d63919/14-surge-then-slow-documents-then-ai-worker-unavailable/) | Met |
| C→B→A | 75 | 110/150; 22 dependency errors, 18 overloaded | 102/150; 46 overloaded, 2 degraded | [U](submission_evidence/use_case_6/matrix-20261216-175624-213d81/15-surge-then-ai-worker-unavailable-then-slow-documents/) / [P](submission_evidence/use_case_6/matrix-20261216-180221-d63919/15-surge-then-ai-worker-unavailable-then-slow-documents/) | Met |

**Verdict: met for both matrices on the assessed failure threshold and terminal-response rules.** Every schedule is at or above its minimum fresh count. Every offered submission had a terminal outcome, with no pending work. The highest observed elapsed time was 3.439 s in U and 3.639 s in P, below the eight-second bound. For every child in both matrices, the number of notification records equals the number of fresh completed plans; every observed partial-effect flag is false. The underlying per-request `observations.jsonl` and `state.sqlite3` are in each linked child folder. The protected baseline therefore also meets the normal-service requirement: 60/60 fresh, fully coordinated plans and 60 notices.

The separate partition probe is not part of the 50% matrix threshold:

| Probe | Fresh / reduced | Partial effects | Max response | Notices | Verdict |
|---|---:|---:|---:|---:|---|
| `network-split@5s`, `SAGA` | 34 / 26 | 9 requests had a partial effect | 0.437 s | 34 | **Not met** complete-or-undone; do not describe the 9 effects as compensated. [Evidence](submission_evidence/use_case_6/run-20261216-175606-a20539/) |
| `network-split@5s`, `TWO_PC` | 34 / 26 | 0 | 0.437 s | 34 | **Met** complete-or-undone and eight-second bound. The lower fresh count is permitted for this separate safety probe. [Evidence](submission_evidence/use_case_6/run-20261216-175607-c3e237/) |

The two `TWO_PC` transaction failures returned reduced responses, did not create notices, and left no observed one-sided booking. This is why a caller response alone is not the transaction evidence.

## 6. Protection order

The protected matrix used this outer-to-inner chain:

```text
deadline → bulkhead → graceful degradation → idempotency
         → retry → circuit breaker → attempt timeout → worker
```

The eight-second deadline starts at original submission and covers waiting and retries. The bulkhead allocates application admission capacity between quick and document work; it does not create AI workers or a waiting queue. Graceful degradation is outside retry, so it only returns guidance after inner work fails. Idempotency wraps the retry sequence. Retry is bounded to three attempts with the default exponential backoff; the circuit breaker protects repeated worker failures, and each attempt has a four-second timeout. The single unavailable-worker matrix schedule used seven second attempts and completed all 60 plans; 45 requests retried on the separate lost-reply probe and all 60 then completed. [Unavailable-worker run](submission_evidence/use_case_6/matrix-20261216-180221-d63919/02-ai-worker-unavailable/) · [Lost-reply run](submission_evidence/use_case_6/run-20261216-180222-2f171a/)

I changed only the order of the same protections for one ordered pair and two ordered triples. The alternate chain moved bulkhead inside retry:

```text
deadline → graceful degradation → idempotency → retry
         → bulkhead → circuit breaker → attempt timeout → worker
```

That lets an attempt release its bulkhead admission slot during retry backoff. It also lets graceful degradation mark capacity failures as reduced guidance instead of leaving them as overload refusals. Results were:

| Schedule | Matrix order: fresh; other | Alternate order: fresh; other | Evidence |
|---|---|---|---|
| A→C | 73/120; 47 overload | 83/120; 37 degraded | [Matrix](submission_evidence/use_case_6/matrix-20261216-180221-d63919/05-slow-documents-then-surge/) · [Alternate](submission_evidence/use_case_6/run-20261216-180220-d7341e/) |
| A→B→C | 64/90; 26 overload | 68/90; 22 degraded | [Matrix](submission_evidence/use_case_6/matrix-20261216-180221-d63919/10-slow-documents-then-ai-worker-unavailable-then-surge/) · [Alternate](submission_evidence/use_case_6/run-20261216-180223-25de3f/) |
| C→B→A | 102/150; 46 overload, 2 degraded | 129/150; 21 degraded | [Matrix](submission_evidence/use_case_6/matrix-20261216-180221-d63919/15-surge-then-ai-worker-unavailable-then-slow-documents/) · [Alternate](submission_evidence/use_case_6/run-20261216-180222-ee665b/) |

All six outcomes exceed the corresponding 50% floor. The alternate had more fresh plans in these schedules, but it changed some explicit overloads into reduced guidance; guidance is not a booking. The alternate P95s were 3.551 s, 3.608 s, and 1.015 s respectively, compared with 3.406 s, 3.433 s, and 0.921 s in the matrix order. Thus it improved fresh counts in these samples at the cost of more reduced responses and slightly higher P95. This small fixed workload does not establish a universal best order. In either chain, the outer deadline is the total budget; an inner four-second timeout may fire on an attempt, and retry backoff still consumes the original deadline.

## 7. Recovery and streaming investigation

The essential single checks are present in the protected matrix: slow documents completed 52/60 fresh with eight explicit overload refusals; an unavailable worker completed all 60 fresh, with seven submissions requiring a second attempt. In the compound schedules, graceful degradation appeared for a small number of requests only after retries/capacity were insufficient. The reduced requests had no notification record. The separate lost-reply probe completed 60/60, with 45 second attempts, 60 notices, no partial transactions, and a 1.047 s P95. This exercises retry after a lost response and keeps the two-record side effect from being duplicated.

The network-split comparison demonstrates why naming a saga is not proof of compensation: the saved `SAGA` outcomes included nine partial effects, while the same probe with `TWO_PC` had none. The 26 incomplete `TWO_PC` attempts were reduced, not confirmed. This is an availability/safety tradeoff; the simulation does not implement a real distributed calendar.

The notification stream retained event records until the simulated readers processed them. In the duplicate test, publication/delivery was distinct from notification processing: inbox deduplication kept effects to one record per booking; without it, repeated deliveries created 45 extra records. In a real system, the broker's storage, acknowledgements, partition leaders, retention policy, reader offsets, and external notification provider would need separate verification. The supplied simulator runs on one machine and its local outbox is not proof of durability after a host crash.

These observations connect to the [messaging and streaming outline](LAB_REFERENCE.md) and [resilience terminology](TERMINOLOGY.md): temporal decoupling does not imply completed work; timeouts do not stop remote work; bounded retries can add load; idempotency must protect the effect boundary; bulkheads shed work to limit progressive collapse; and overload must count every offered request. The lab does not implement production autoscaling, independent service cells, or a standby site.

## 8. Recommendation and limitations

I recommend four AI workers with two concurrent computations each, eight application workers, a configured queue limit of 60 (the queue middleware itself is off), six partitions/consumers, `TWO_PC`, and direct requests/notifications. Keep the deadline at eight seconds, retry at most three times with the circuit breaker and attempt timeout, place degradation outside retries, and use idempotency around retry work. This uses the allowed capacity ceiling, not unlimited capacity. The resource comparison shows the smaller default budget only just met the 50% threshold under surge, while the larger tested budget reached 80%.

Recommended assessed command:

```text
python final_project/distributed_ai_lab.py run --use-case 6 --duration 60s --runners 4 --runner-capacity 2 --workers 8 --queue-limit 60 --partitions 6 --consumers 6 --pending-limit 200 --event-use notifications --atomic-commit TWO_PC --messaging-streaming DIRECT --messaging-use events --mitigation deadline --mitigation bulkhead --mitigation degrade --mitigation idempotency --mitigation retry --mitigation circuit-breaker --mitigation attempt-timeout --deadline 8s --attempt-timeout 4s --max-attempts 3
```

The selected configuration **met** the normal baseline, every required matrix schedule, notification cardinality, and the separate `TWO_PC` partition-safety probe. The `SAGA` comparison **did not meet** complete-or-undone. The QUEUE experiment is not the recommendation: it timed out 27 callers at the deadline and completed one booking after that caller had timed out. Use a retained stream instead if the application later needs independent readers or replay, and accept its broker/retention operational costs explicitly.

These are deterministic simulated times and records, not measured production latency or real reservations. The simulation does not establish behavior under real network partitions, durable broker failure, actual tutor/room coordination, or generated-answer quality. See [how the lab compares with real AI services](REAL_AI_SERVICES.md).

## 9. Individual contribution and sources

The report draft and experiment execution in this checkout used Copilot assistance. The course requires each student's own commands, observations, and final reasoning; Amanda should review and independently verify the evidence, rewrite this contribution statement truthfully, and select the final-exam option before submitting. Submit the report and complete `submission_evidence/use_case_6/` on the group's `main` branch following the [submission instructions](README.md).

Sources: [use-case 6 requirements](use_cases/use_case_6.md), [project instructions](README.md), [lab reference](LAB_REFERENCE.md), [terminology guide](TERMINOLOGY.md), and [real-service limitations](REAL_AI_SERVICES.md). Every important measured claim above links to the saved run or matrix evidence.
