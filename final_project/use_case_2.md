# Individual report: use case 2 — AI Writing Assistant

**Due:** December 16, 2026, 6:30 PM

**Student name:** Mamuna Chaudhry  
**Group:** Group 2   
**Repository checkout commit:** `d751f8f7b7bdbb134589dbe3792e273e0e6b470f`  
**Final exam choice:** 100-question multiple-choice quiz

## 1. My use case and its required outcomes

My use case is Case 2: AI Writing Assistant. The service receives an email draft, sends it to an AI worker for revision, saves the generated revision, updates the latest revision for the conversation, and records revision history.

The system needs to meet these requirements:

- Normally, each request should receive a fresh revision within 2 seconds.
- During specified temporary problems, a revision should be returned within 6 seconds.
- A completed revision must have a confirmed distributed storage write.
- An immediate read must return the same revision that was just generated.
- A slow history update must not make the user wait for the entire history backlog.
- Within 60 seconds, the archive must contain every unique generated revision exactly once.
- Memory must contain the greatest completed sequence number for each conversation.
- A delayed older event must never replace a newer revision.
- A request with a failed write acknowledgment or stale read must be considered unsuccessful, even if a separate local result store contains the answer.

My healthy baseline completed all 60 requests, with a P50 latency of approximately 0.291 seconds and P95 latency of approximately 0.351 seconds. This met the normal latency target in the tested healthy scenario.

However, the experiments also showed that a completed request does not automatically mean that every storage correctness requirement has been satisfied.

## 2. Storage and coordination decisions

The baseline configuration used these settings:

| Setting | Baseline |
|---|---|
| Write completion | ACK_QUORUM |
| Replication | STATE |
| Partitioning | SLOTS |
| Session model | READ_OWN_WRITES |
| Read repair | APP_RECONCILE |
| Consensus | RAFT_STYLE |
| Delivery guarantee | AT_LEAST_ONCE |
| Ordering | FORWARD |
| Resume behavior | LOG |
| Transaction scope | SINGLE_KEY_ONLY |

I changed three relevant settings individually to observe their effects.

**Experiment 1: ACK_QUORUM compared with ACK_ALL**

I changed only the write completion setting from ACK_QUORUM to ACK_ALL.

The healthy ACK_ALL experiment completed 60 requests with a P50 of approximately 0.291 seconds and P95 of approximately 0.351 seconds. Its healthy results were almost identical to the baseline.

Under storage loss, ACK_ALL had 15 write failures, 15 run failures, and 6 view mismatches. The ACK_QUORUM experiment had 6 write failures, 6 run failures, and 6 view mismatches.

ACK_QUORUM had fewer observed write and run failures in this experiment. However, neither setting eliminated correctness problems. A successful request count alone is not enough; the system must also verify the write acknowledgment and immediate read.

Evidence:

- `run-20261214-225812-062a25`
- `run-20261214-230536-1126fb`
- `run-20261214-231220-a12885`

**Experiment 2: Replication LOG**

I changed the replication setting from STATE to LOG while keeping the other settings unchanged.

The experiment completed 60 requests, recorded 60 archive updates, retained 60 events, and had zero reader lag. P50 latency was approximately 0.271 seconds and P95 was approximately 0.331 seconds.

This showed that LOG worked successfully in the healthy test. It did not prove that LOG was more reliable than STATE during failures because this experiment did not compare their failure behavior.

Evidence:

- `run-20261215-001459-6f695a`

**Experiment 3: MONOTONIC_READS**

I changed the session model from READ_OWN_WRITES to MONOTONIC_READS.

The experiment completed all 60 requests, recorded 60 archive updates, and had zero reader lag. P50 latency was approximately 0.271 seconds and P95 was approximately 0.331 seconds.

This demonstrated successful healthy behavior, but did not establish that MONOTONIC_READS was more reliable during failures.

Evidence:

- `run-20261215-001808-be305f`

Overall, these experiments showed that storage and coordination settings affect consistency, availability, and performance. No single setting guarantees every required outcome.

## 3. Messaging and streaming

I compared DIRECT and STREAM request delivery while keeping the other important settings consistent.

| Metric | DIRECT | STREAM |
|---|---:|---:|
| Requests completed | 60 | 60 |
| Pending requests | 0 | 0 |
| P50 latency | 0.291 s | 0.397 s |
| P95 latency | 0.351 s | 0.498 s |
| Archive updates | 60 | 60 |
| Reader lag | 0 | 0 |

DIRECT had lower latency in this healthy experiment. STREAM had approximately 42% higher P95 latency, but it retained events and supported independent readers.

For this use case, STREAM is useful because memory and archive are separate readers of generated revision events. A slow archive reader should not block the user-facing request. The archive can process retained events later.

The event activities used were:

- **Memory:** Maintains the latest revision for each conversation.
- **Archive:** Stores revision history.

I used STREAM for these independent readers because the lab's QUEUE option supports only one event activity.

**Normal demand compared with surge**

The normal experiment offered and completed 60 requests.

The surge experiment offered 150 requests. It accepted and completed 146, while 4 were rejected as overloaded. All accepted requests completed, with zero pending requests.

| Metric | Normal | Surge |
|---|---:|---:|
| Offered requests | 60 | 150 |
| Accepted requests | 60 | 146 |
| Completed requests | 60 | 146 |
| Rejected/overloaded | 0 | 4 |
| P95 latency | 0.351 s | 0.331 s |
| Archive updates | 60 | 146 |

The surge experiment showed that the system handled more accepted requests than the normal test, but it did not accept every offered request. The 4 rejected requests are important when evaluating capacity.

Evidence:

- DIRECT: `run-20261215-002338-55d101`
- STREAM: `run-20261215-002516-19272a`
- Normal baseline: `run-20261214-224844-bb6efa`
- Surge: `run-20261215-002719-ecdeb0`

## 4. My three problems and predictions

I investigated three problems:

| Problem | Prediction |
|---|---|
| Lost AI worker reply | A worker may finish a revision, but the caller may not receive the reply. Retrying could create duplicate work unless requests are idempotent. |
| Slow history consumer | The user-facing request should still complete without waiting for the history reader to catch up. |
| Storage node temporarily unreachable | Some writes may fail or become inconsistent. Retries and other protections may improve availability, but correctness must still be checked. |

These problems represent different failure types: lost responses, delayed event processing, and storage availability.

## 5. Experiments and evidence

### Healthy baseline

The healthy baseline completed 60 out of 60 requests.

- P50: approximately 0.291 seconds.
- P95: approximately 0.351 seconds.
- Pending requests: 0.
- Archive updates: 60.
- Reader lag: 0.

This established the normal operating baseline.

**Evidence:** `run-20261214-224844-bb6efa`

### Essential check 1: Retries and Idempotency — Is Retrying Safe?

I simulated lost AI worker replies and enabled retries and idempotency.

**Command:**

```powershell
python final_project/distributed_ai_lab.py run --use-case 2 --requests 60 --duration 60s --messaging-streaming STREAM --messaging-use events --event-use memory --event-use archive --fault lost-reply@5s --recover-at 25s --mitigation retry --mitigation idempotency --max-attempts 3 --backoff exponential --jitter on --retry-policy transient
```

**Results:**

- 60 requests were accepted.
- 60 AI worker starts and completions occurred.
- 45 worker replies were lost.
- 60 requests entered retry.
- 90 retries occurred.
- 90 duplicate requests were suppressed by idempotency.
- Only 15 requests completed.
- 45 requests ended with dependency errors.
- No pending requests remained.
- Duplicate usage charges: 0.

Idempotency prevented duplicate requests from creating duplicate usage charges. However, it did not restore availability. Only 15 requests completed, so this experiment did not meet the required outcome.

This showed that retrying is safer when idempotency is used, but retries alone cannot guarantee success when the underlying problem continues.

**Evidence:** `run-20261214-235934-243769`

### Essential check 2: Temporal decoupling

I simulated a slow history consumer while using STREAM.

The protected matrix experiment showed that all 60 requests completed, with zero pending requests. The slow history consumer did not prevent the user-facing requests from completing.

This supports temporal decoupling: the request path can finish independently while the history reader processes events separately.

The separate storage-loss protected experiment also showed zero reader lag across the memory, archive, and execution readers in all three partitions.

**Evidence:**

- Protected matrix: `matrix-20261214-233259-414151`
- Storage-loss protected child run: inside `matrix-20261214-233259-414151`

### Essential check 3: When retries are appropriate

I tested a temporarily unreachable storage node.

With ACK_ALL, the experiment had 15 write failures, 15 run failures, and 6 view mismatches.

With ACK_QUORUM, the experiment had 6 write failures, 6 run failures, and 6 view mismatches.

The protected storage-loss matrix experiment completed all 60 requests, but still had 18 write failures, 18 run failures, and 18 view mismatches.

This showed that protections can improve request completion, but they do not automatically guarantee correct storage. A request must not be treated as successful if its required write acknowledgment or immediate read fails.

**Evidence:**

- ACK_ALL: `run-20261214-230536-1126fb`
- ACK_QUORUM: `run-20261214-231220-a12885`
- Protected matrix: `matrix-20261214-233259-414151`

### Matrix 1: Unprotected problems

I ran the matrix with three problems:

- `lost-reply`
- `consumer-slow`
- `storage-loss`

I tested each problem individually, all six possible pairs, and all six possible triples, along with the baseline and the remaining schedule combinations.

**Command:**

```powershell
python final_project/distributed_ai_lab.py matrix --use-case 2 `
  --messaging-streaming STREAM --messaging-use events `
  --event-use memory --event-use archive `
  --problems lost-reply consumer-slow storage-loss --duration 60s
```

The unprotected matrix showed:

| Scenario | Completed requests |
|---|---:|
| Baseline | 60 |
| Lost reply | 15 |
| Slow consumer | 60 |
| Storage loss | 60 |
| Lost reply then slow consumer | 15 |
| Lost reply then storage loss | 15 |
| Slow consumer then lost reply | 30 |
| Slow consumer then storage loss | 60 |
| Storage loss then lost reply | 30 |
| Storage loss then slow consumer | 60 |
| Lost reply, slow consumer, storage loss | 15 |
| Lost reply, storage loss, slow consumer | 15 |
| Slow consumer, lost reply, storage loss | 30 |
| Slow consumer, storage loss, lost reply | 45 |
| Storage loss, lost reply, slow consumer | 30 |
| Storage loss, slow consumer, lost reply | 45 |

The results showed that fault order affected completion. Lost replies caused the largest availability problem, while a slow consumer alone did not reduce request completion.

Storage loss also produced write failures and view mismatches, even when the completion count was 60.

**Evidence folder:** `matrix-20261214-232255-414151`

### Matrix 2: Protected problems

I repeated the matrix with deadline, queue, retry, circuit breaker, and attempt-timeout protections.

**Command:**

```powershell
python final_project/distributed_ai_lab.py matrix --use-case 2 `
  --messaging-streaming STREAM --messaging-use events `
  --event-use memory --event-use archive `
  --problems lost-reply consumer-slow storage-loss --duration 60s `
  --mitigation deadline --mitigation queue --mitigation retry `
  --mitigation circuit-breaker --mitigation attempt-timeout `
  --deadline 5s --attempt-timeout 500ms --max-attempts 3 `
  --backoff exponential --jitter on --queue-limit 12
```

All 16 schedules completed 60 requests, with zero pending requests.

However, storage-loss schedules still showed write failures and view mismatches. The protections improved availability and completion, but did not eliminate storage correctness problems.

**Evidence folder:** `matrix-20261214-233259-414151`

### Mitigation-order experiments

I tested a pair and two different triples using lost AI worker replies.

**Pair: Deadline → Retry**

- 60 requests completed.
- 45 lost replies occurred.
- 45 retries occurred.
- P50: approximately 0.639 seconds.
- P95: approximately 0.769 seconds.

**Evidence:** `run-20261215-002916-cdafd6`

**Triple 1: Deadline → Retry → Attempt-timeout**

- 60 requests completed.
- 45 lost replies and 45 retries occurred.
- 105 worker starts/completions occurred.
- P50: approximately 0.639 seconds.
- P95: approximately 0.769 seconds.

**Evidence:** `run-20261215-004226-3277a3`

**Triple 2: Retry → Attempt-timeout → Deadline**

- 60 requests completed.
- 45 lost replies and 45 retries occurred.
- 105 worker starts/completions occurred.
- P50: approximately 0.639 seconds.
- P95: approximately 0.769 seconds.

**Evidence:** `run-20261215-004433-637169`

All three orderings produced the same measured outcomes in these tests. Therefore, I cannot claim that one ordering was better based on this evidence.

### Additional STREAM topic investigations

**Late events**

I tested delayed events to see whether an older revision could overwrite a newer revision.

Results:

- 60 requests completed.
- 15 delayed publications occurred.
- 11 stale memory updates were ignored.
- Archive updates: 60.
- Reader lag: 0.

This showed that stale memory updates were rejected and the readers caught up.

**Evidence:** `run-20261215-004627-e6c4a7`

**Duplicate events**

I tested duplicate event delivery.

Results:

- 60 requests completed.
- 105 archive updates occurred.
- 45 repeated archive records occurred.
- Duplicate usage charges: 0.
- Reader lag: 0.

The system avoided duplicate usage charges, but the archive still processed repeated records. This means the test did not demonstrate exactly-once archive storage.

**Evidence:** `run-20261215-004829-1a6b51`

## 6. Protection order

The protection order I tested was:

1. Deadline
2. Queue
3. Retry
4. Circuit breaker
5. Attempt timeout

I also tested a pair and two different triples:

- Deadline → Retry
- Deadline → Retry → Attempt-timeout
- Retry → Attempt-timeout → Deadline

All three lost-reply experiments completed 60 requests and produced the same measured P50 and P95 latency.

The results suggest that these protections helped the system complete requests during lost replies. However, changing the order did not produce a measurable difference in these particular tests.

The storage-loss experiments also showed that request protections cannot replace storage correctness checks.

## 7. Recovery and streaming investigation

I investigated recovery behavior through the lost-reply, late-event, and duplicate-event experiments.

For lost replies, retry and idempotency prevented duplicate work from creating duplicate usage charges. However, the essential retry/idempotency experiment still had 45 dependency errors and only 15 completed requests.

For late events, 11 stale memory updates were ignored. This is important because an older revision should never replace the newest completed revision.

For duplicate events, the archive processed 45 repeated records. Therefore, duplicate delivery was handled without duplicate usage charges, but the archive did not achieve exactly-once record storage.

The streaming experiments also showed that memory and archive can process events independently. This supports using STREAM for the separate readers in this use case.

The recovery tests demonstrate that retries, idempotency, stale-event protection, and independent readers each solve different problems. None of them alone guarantees every requirement.

## 8. Recommendation and limitations

I recommend using STREAM for the memory and archive event activities because they are independent readers and should not block the user-facing request. I would also use retries with idempotency, deadlines, attempt timeouts, and circuit breakers to improve resilience. Memory should reject stale revisions, and the archive should have deduplication so that repeated event delivery does not create repeated history records.

The most important limitation found in the experiments is storage correctness. Some protected tests completed all 60 requests but still had write failures and view mismatches. Therefore, the system must verify the distributed write acknowledgment and immediate read before reporting success.

The duplicate-event experiment also showed that repeated archive records can occur. Additional archive deduplication is needed to meet the requirement that each unique generated revision appears exactly once.

The healthy tests met the normal latency target, and the protected lost-reply tests completed 60 requests within the tested simulation. However, the experiments do not prove that every temporary failure scenario meets the 6-second requirement. The simulator also uses fixed response text. Its output does not establish whether the AI understood previous paragraphs or produced a meaningful revision. These tests evaluate distributed-system behavior, not the quality of the generated writing.

Overall, the system demonstrated good healthy performance and improved availability with protections, but further work is needed to guarantee storage correctness and exactly-once archive records.

## 9. Individual contribution and sources

I configured and ran the Case 2 experiments, collected simulator evidence, compared storage and messaging settings, tested fault combinations, and analyzed the results.

My work included:

- Establishing a healthy baseline.
- Comparing ACK_QUORUM and ACK_ALL.
- Testing LOG replication.
- Testing MONOTONIC_READS.
- Comparing DIRECT and STREAM request delivery.
- Comparing normal demand and surge.
- Running unprotected and protected fault matrices.
- Testing retry and idempotency.
- Testing temporal decoupling with a slow history consumer.
- Testing storage loss.
- Comparing mitigation orders.
- Investigating late and duplicate STREAM events.
- Reviewing completion counts, latency, write failures, view mismatches, archive updates, and reader lag.

**Sources and evidence:**  

All results in this report are from my Case 2 simulator experiments.
- Course project instructions and Case 2 requirements.
- `final_project/distributed_ai_lab.py`
- `final_project/README.md`
- `final_project/submission_evidence/use_case_2/`
- Experiment run IDs and matrix folders listed throughout this report.


