# Individual report: use case 4 — AI document analysis

**Report due: December 16, 2026, at 6:30 p.m.** Submit it on the main branch of your group's repository.

- Student name: Oluwadamilola Babajide
- Group: CSC36000-Fall2026- 2
- Repository checkout commit: `4fcca5506d185bcfa204ee1acfd8ba0800048387`
- Final exam choice: 100-question multiple-choice quiz

Presentations will be recorded for later evaluation.

## 1. My use case and its required outcomes

For my final project, I chose Use Case 4 (AI document analysis). In this use case, a librarian submits a total of 60 documents, 50 from tenant `alpha` and 10 from tenant `beta`. The purpose of the AI service is to generate a short summary of each document. However, for this use case, generating the summaries alone does not mean that the system has successfully completed its job. Each document also needs to be accounted for, meaning that the summary must be saved in the archive and counted once in metrics. These are three separate steps that the system needs to complete.

The main components of the distributed system are:
- Request handler: Receives 3 document requests per simulated second for about 20 seconds, applies the request protections in order, and sends the requests to the AI workers.
- AI workers: Generate the example summaries for the documents. The number of workers is limited by the resource budget, and in my experiments there were at most 2 active AI workers at a time.
- Storage nodes (`n0`, `n1`, `n2`): Store copies of the document records based on the partitioning, routing, replication, and write-completion settings being used.
- Message broker & independent readers (`archive` and `metrics`): The message broker uses a retained `STREAM` to send completion events to both readers. The `archive` reader saves the summaries, while the `metrics` reader counts the completed documents in separate 10-second event-time windows.

Simulation limits: It is important to note that `distributed_ai_lab.py` is a deterministic simulation that runs on a single machine. The times shown in my results are simulated seconds and do not represent the actual latency of a production system. The AI workers generate fixed example summaries instead of using an actual LLM. Additionally, the storage and broker policies are simulated within the same process, and SQLite is used to handle local transactions for the results, events, and views.

I referred to `final_project/use_cases/use_case_4.md` for the specific requirements of my use case and the project README for the general workload, fault, recovery, and resource requirements.

### Acceptance checklist

| Required outcome | Schedule or probe | Met / not met / not demonstrated | Evidence and explanation |
| --- | --- | --- | --- |
| Normal service: All 60 documents have fresh results within 60 simulated seconds of submission; by 80s, all 60 appear in `archive` and contribute once to `metrics`. | Baseline (`00-baseline`, protected matrix) | Met | [Protected baseline summary](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/00-baseline/summary.json): 60/60 completed, 0 pending, p95 = 0.651 simulated seconds, `archive` = 60, `metrics` = 60, 0 dropped. (Note: the default CLI baseline [run-20261216-182253-abde4b](submission_evidence/use_case_4/run-20261216-182253-abde4b/summary.json) had `archive` = 0 because the archive reader was not enabled by default. This is why I needed to explicitly include `--event-use archive --event-use metrics`.) |
| During failure (timing & pending): All 60 documents produce generated results within 60s after recovery; 0 pending caller work at 80s. | All 15 fault schedules (protected matrix) | Met | [Protected matrix](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/matrix.json): In each of my 15 fault schedules (01 through 15), I observed 60/60 completed, 0 degraded, 0 pending at 80s, with p95 = 0.651 simulated seconds. |
| Data & recovery (non-poison schedules): Both `archive` and `metrics` process all 60 unique valid events by 80s using 10s event-time windows, even after `consumer-loss` and/or `broker-outage`. | Schedules 01, 02, 04, 06 (protected matrix) | Met | [01-consumer-loss](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/01-consumer-loss/summary.json), [02-broker-outage](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/02-broker-outage/summary.json), [04-consumer-loss-then-broker-outage](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/04-consumer-loss-then-broker-outage/summary.json), [06-broker-outage-then-consumer-loss](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/06-broker-outage-then-consumer-loss/summary.json): in all four of these experiments, I got `archive` = 60, `metrics` = 60, `late_window_updates_dropped` = 0, `outbox_pending` = 0, and `reader_lag` = 0. (Earlier protected matrix [matrix-20261216-184202-79bd93](submission_evidence/use_case_4/matrix-20261216-184202-79bd93/01-consumer-loss/summary.json) without `--allowed-lateness 60s` was Not met, dropping 7–8 late metrics updates.) |
| Data & recovery (invalid format / DLQ): Unsupported-schema completions are quarantined after at most 5 attempts, do not contribute to `metrics`, and allow all remaining valid events to be archived and counted once (union of valid + quarantined = 60). | Schedules 03, 05, 07–15 (protected matrix) | Met | After enabling `--dead-letter on`, I was able to prevent invalid events from blocking the remaining valid events: 03, 08, 09, 14, 15 processed 51 valid (9 quarantined, 51 + 9 = 60); 05, 07, 11, 13 processed 54 valid (6 quarantined, 54 + 6 = 60); 10, 12 processed 57 valid (3 quarantined, 57 + 3 = 60). In all cases `archive == metrics`, 0 late drops, and 0 pending. See [03-poison-event](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/03-poison-event/summary.json) and [10-triple](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/10-consumer-loss-then-broker-outage-then-poison-event/summary.json). |
| Essential checks: Exercise Message replay, Delivery vs. processing, and Dead letter queue with `consumer-loss`, `broker-outage`, and `poison-event`. | Protected matrix schedules 01, 02, 03 | Met | I tested these through the use of `--replay on --state-recovery changelog`, `--outbox on --inbox on`, and `--dead-letter on` in [matrix-20261216-192212-895f8e](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/matrix.json). The restored reader states and cursors accounted for all 60 documents, either as valid events or as quarantined IDs. |

## 2. Storage and coordination decisions

I considered all ten distributed storage and coordination topics below. To better understand the tradeoffs of my storage decisions, I ran three additional experiments where I changed one setting at a time using the `consumer-loss@5s` protected baseline (`matrix-20261216-192212-895f8e/01-consumer-loss`, 586 RPCs, p95 = 0.651s):
1. `--write-completion ACK_ALL`: [run-20261216-192912-8ef642](submission_evidence/use_case_4/run-20261216-192912-8ef642/summary.json) (60/60 completed, p95 = 0.651s, 586 RPCs, `archive`=60, `metrics`=60).
2. `--replication LOG_WITH_SNAPSHOT`: [run-20261216-192922-6afd03](submission_evidence/use_case_4/run-20261216-192922-6afd03/summary.json) (60/60 completed, p95 = 0.651s, 586 RPCs, `archive`=60, `metrics`=60).
3. `--processing-guarantees EXACTLY_ONCE`: [run-20261216-192930-8abfe2](submission_evidence/use_case_4/run-20261216-192930-8abfe2/summary.json) (60/60 completed, p95 = 0.651s, 586 RPCs, `archive`=60, `metrics`=60).

| Topic | My choice | Alternative or relevance | Tradeoff and evidence |
| --- | --- | --- | --- |
| Partitioning | Default (`HASH`) | Range partitioning | This distributes the 60 document keys across `n0` (23), `n1` (14), and `n2` (23) in [01-consumer-loss](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/01-consumer-loss/summary.json), so that the requests are not all concentrated on one node. |
| Request routing | Default (`FORWARDING`) | Direct-to-owner routing | I chose forwarding because any node can accept the write and send it to the node responsible for it. This makes routing simpler for the client, but adds an extra step within the system. |
| Leader replication | Default (`SINGLE_LEADER`) | Multi-leader / leaderless | Having one leader (`n2` across `n0`/`n1`/`n2` in `week06.leaders`) allows writes to be performed in order and avoids conflicts between writes. |
| Replication | Default (`LOG`) | `LOG_WITH_SNAPSHOT` ([run-20261216-192922-6afd03](submission_evidence/use_case_4/run-20261216-192922-6afd03/summary.json)) | Both options gave me the same results (60/60, 586 RPCs, p95 = 0.651s). This makes sense because none of the storage nodes failed in my experiments. In an actual distributed system, snapshots could make recovery faster, but would require additional I/O to periodically create them. |
| Write completion | Default (`QUORUM`) | `ACK_ALL` ([run-20261216-192912-8ef642](submission_evidence/use_case_4/run-20261216-192912-8ef642/summary.json)) | Both options completed 60/60 documents with 586 RPCs because all 3 storage nodes were functioning. However, `QUORUM` tolerates 1 unreachable storage node whereas `ACK_ALL` would block writes if any node failed. |
| Conflict resolution | Default (not central) | LWW / CRDT / App reconcile | This is not as relevant to my use case because each of the 60 documents has a unique key (`case-4-0000-0` through `case-4-0059-0`) and there are no concurrent edits being made to the same document. |
| Processing guarantees and resume | Default (`AT_LEAST_ONCE`) | `EXACTLY_ONCE` ([run-20261216-192930-8abfe2](submission_evidence/use_case_4/run-20261216-192930-8abfe2/summary.json)) | Both options completed all 60 documents with 586 RPCs. However, the processing guarantees of the storage workflow are separate from preventing the message readers from counting duplicates, which is handled by `--inbox on`. |
| Session models | Default (not central) | Read-your-writes / monotonic reads | Session models are less relevant to my use case because the summaries are processed independently by the archive and metrics readers, rather than through a series of interactive reads. |
| Leader election | Default (setup only) | Raft/bully alternatives | The system elects `n2` as the leader at startup. A new election is not needed during my selected faults because the storage nodes continue to function. |
| Atomic commit | Not exercised | Two-phase commit | My use case does not use the lab's two-key transaction, which is only used in Cases 5 and 6. Therefore, changing this setting would not allow me to demonstrate the tradeoff between the transaction options. |

## 3. Messaging and streaming

Once an AI worker finishes generating a summary, a completion message is created. The message contains the `event_id`, `request_id`, `tenant`, `occurred` timestamp, and the summary text. In my use case, this message needs to be processed by two separate readers: `archive`, which saves the summary, and `metrics`, which counts the completed documents in 10-second event-time windows.

I decided to use `--messaging-streaming STREAM --messaging-use events` with `--event-use archive --event-use metrics`. The reason I chose a stream instead of a queue is that, in this lab, a `QUEUE` only supports one event activity, whereas my use case requires both readers to process the same events. I also did not choose `DIRECT` for the completion events because it directly connects the caller to the downstream readers and does not keep a log of the events that can be replayed after `consumer-loss`. By using a `STREAM`, all 60 events can be retained, allowing the readers to recover and process any events they missed. The downside is that more storage is needed to retain those events, and the archive and metrics may not be updated immediately.

| Configuration | Purpose and activities | Result and evidence | Benefit / cost |
| --- | --- | --- | --- |
| `STREAM` (`--messaging-use events`, protected) | Requests are sent directly to the AI workers, but the completion events are sent to the retained stream for both `archive` and `metrics`. | [02-broker-outage](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/02-broker-outage/summary.json): 60/60 completed, p95 = 0.651s, `archive` = 60, `metrics` = 60, `outbox_pending` = 0. | Benefit: In this experiment, the broker outage did not affect the caller's latency. The outbox and stream allowed all 60 completion events to be delivered after recovery. Cost: Requires additional outbox, inbox, and replay management. |
| `STREAM` (`--messaging-use both`, protected) | Both incoming requests and completion notices travel through the `STREAM`. | [run-20261216-193125-e90165](submission_evidence/use_case_4/run-20261216-193125-e90165/summary.json): 60/60 completed, p95 = 31.431s, `archive` = 60, `metrics` = 60, 0 pending. | Benefit: Allows requests to be buffered separately from the AI workers. Cost: The broker outage from 5s to 25s delayed the requests from reaching the workers, increasing p95 latency by about 48x (0.651s → 31.431s). |

### Getting requests to the AI worker

To determine how requests should be sent to the AI workers, I compared direct request delivery (`--messaging-use events` in [02-broker-outage](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/02-broker-outage/summary.json)) against stream-carried requests (`--messaging-use both` in [run-20261216-193125-e90165](submission_evidence/use_case_4/run-20261216-193125-e90165/summary.json)) using the same `broker-outage@5s --recover-at 25s` fault schedule and protections. These were my results:
- Direct delivery (`events`): Since requests do not go through the broker, they can still reach the AI workers during the outage (p95 = 0.651s). The completion events are stored in the local outbox until the broker recovers at 25s, at which point they are sent to both readers (60/60).
- Stream delivery (`both`): When the broker fails at 5s, new requests cannot be sent to the AI workers until it recovers at 25s. This waiting time counts toward the caller's 60-second deadline, causing p95 latency to increase to 31.431s. If a caller spent more than its entire 60-second deadline waiting for the broker, it could time out even if the AI workers were functioning.
- Recommendation: Based on these results, I would use direct request delivery (`--messaging-use events`) so that an unavailable broker does not stop the workers from summarizing documents. I would still use `STREAM` and `--outbox on` for the completion events so they can be processed once the broker recovers.

### Demand surge comparison

I also wanted to see how the system would perform under a higher workload, so I compared normal demand ([00-baseline](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/00-baseline/summary.json)) to a demand surge (`--fault surge@5s --recover-at 25s` in [run-20261216-193136-1d8727](submission_evidence/use_case_4/run-20261216-193136-1d8727/summary.json)):
- Normal demand: 60 offered → 60 completed, 0 pending, p95 = 0.651s, `archive` = 60, `metrics` = 60, 586 storage RPCs.
- Surge: 150 offered (60 base + 90 surge) → 148 completed, 2 refused/failed (limiting the queue to 60 prevents the system from continuing to accept an unlimited number of requests), 0 pending, p95 = 5.110s, `archive` = 148, `metrics` = 148, 1,422 storage RPCs. Although 2 requests were not completed, all 148 documents that were completed were successfully archived and counted once.

## 4. My three problems and predictions

I chose the following three problems from the list of faults for Use Case 4 because they are directly related to the messaging and recovery requirements of my use case.

| Problem | What happens and why it matters | CLI name | My prediction |
| --- | --- | --- | --- |
| A | Reader failure with local state loss: When one of the readers fails, it loses its local in-memory state. Without state recovery, replay, and enough allowed lateness, the system may be missing archived summaries or counts in its metrics windows. | `consumer-loss` | Without protections, I predicted that `metrics` would drop late updates after the reader recovered. With protections (`--replay on --state-recovery changelog --allowed-lateness 60s`), I expected the readers to recover and process all 60 events. |
| B | Unavailable broker: The message broker stops accepting/delivering events until 25s. If there is no outbox, completion events sent during the outage can be lost even though the AI workers successfully generated the summaries. | `broker-outage` | Without protections, I predicted that documents completed between 5s and 25s would be missing from `archive` and `metrics`. With protections (`--outbox on`), I expected the completion events to be stored locally and sent after 25s, allowing all 60 to be processed. |
| C | Invalid message format: Completion events with a corrupted or unsupported format are sent to the stream. Without a dead-letter queue, the readers may get stuck trying to process an invalid event instead of continuing to process valid messages. | `poison-event` | Without protections, I predicted that valid events after a poison event would be blocked or lost. With protections (`--dead-letter on`), I expected invalid events to be placed in the dead-letter queue after retries, allowing the remaining valid events to reach `archive` and `metrics`. |

## 5. Experiments and evidence

Unprotected matrix command ([matrix-20261216-183454-c92962](submission_evidence/use_case_4/matrix-20261216-183454-c92962/matrix.json)):
```bash
python final_project/distributed_ai_lab.py matrix --use-case 4 \
  --messaging-streaming STREAM --messaging-use events \
  --event-use archive --event-use metrics \
  --problems consumer-loss broker-outage poison-event --duration 80s
```

Protected matrix command ([matrix-20261216-192212-895f8e](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/matrix.json)):
```bash
python final_project/distributed_ai_lab.py matrix --use-case 4 \
  --messaging-streaming STREAM --messaging-use events \
  --event-use archive --event-use metrics \
  --time-basis event --window-size 10s --window-advance 10s \
  --late-policy revise --allowed-lateness 60s \
  --outbox on --inbox on --dead-letter on --replay on --state-recovery changelog \
  --problems consumer-loss broker-outage poison-event --duration 80s \
  --mitigation deadline --mitigation queue --mitigation retry --mitigation attempt-timeout \
  --deadline 60s --attempt-timeout 5s --max-attempts 3 --backoff exponential --jitter on --queue-limit 60
```

*(A = `consumer-loss`, B = `broker-outage`, C = `poison-event`. All 32 runs had 60/60 AI worker completions, 0 pending, and p95 = 0.651 simulated seconds. The main differences I noticed were in the number of summaries that were archived, counted in metrics, and the number of updates that were dropped.)*

| Schedule | Prediction | Without protections: outcome and evidence | With protections: outcome and evidence |
| --- | --- | --- | --- |
| No problem | 60/60 both | `arch=60, met=60, drop=0` ([00](submission_evidence/use_case_4/matrix-20261216-183454-c92962/00-baseline/summary.json)) | `arch=60, met=60, drop=0` ([00](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/00-baseline/summary.json)) |
| A | Without protections: missing metrics; with protections: 60/60 | `arch=60, met=53, drop=7` ([01](submission_evidence/use_case_4/matrix-20261216-183454-c92962/01-consumer-loss/summary.json)) | `arch=60, met=60, drop=0` ([01](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/01-consumer-loss/summary.json)) |
| B | Without protections: many events lost; with protections: 60/60 | `arch=14, met=14` (46 lost) ([02](submission_evidence/use_case_4/matrix-20261216-183454-c92962/02-broker-outage/summary.json)) | `arch=60, met=60, drop=0` ([02](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/02-broker-outage/summary.json)) |
| C | Without protections: valid events blocked; with protections: invalid events quarantined | `arch=20, met=20` (40 lost) ([03](submission_evidence/use_case_4/matrix-20261216-183454-c92962/03-poison-event/summary.json)) | `arch=51, met=51` (9 quarantined) ([03](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/03-poison-event/summary.json)) |
| A→B | Without protections: many events lost; with protections: 60/60 | `arch=29, met=29` (31 lost) ([04](submission_evidence/use_case_4/matrix-20261216-183454-c92962/04-consumer-loss-then-broker-outage/summary.json)) | `arch=60, met=60, drop=0` ([04](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/04-consumer-loss-then-broker-outage/summary.json)) |
| A→C | Without protections: valid events blocked; with protections: invalid events quarantined | `arch=33, met=33` (27 lost) ([05](submission_evidence/use_case_4/matrix-20261216-183454-c92962/05-consumer-loss-then-poison-event/summary.json)) | `arch=54, met=54` (6 quarantined) ([05](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/05-consumer-loss-then-poison-event/summary.json)) |
| B→A | Without protections: more loss than A→B; with protections: 60/60 | `arch=14, met=14` (46 lost) ([06](submission_evidence/use_case_4/matrix-20261216-183454-c92962/06-broker-outage-then-consumer-loss/summary.json)) | `arch=60, met=60, drop=0` ([06](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/06-broker-outage-then-consumer-loss/summary.json)) |
| B→C | Without protections: many events lost; with protections: invalid events quarantined | `arch=14, met=14` (46 lost) ([07](submission_evidence/use_case_4/matrix-20261216-183454-c92962/07-broker-outage-then-poison-event/summary.json)) | `arch=54, met=54` (6 quarantined) ([07](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/07-broker-outage-then-poison-event/summary.json)) |
| C→A | Without protections: early blockage; with protections: invalid events quarantined | `arch=20, met=20` (40 lost) ([08](submission_evidence/use_case_4/matrix-20261216-183454-c92962/08-poison-event-then-consumer-loss/summary.json)) | `arch=51, met=51` (9 quarantined) ([08](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/08-poison-event-then-consumer-loss/summary.json)) |
| C→B | Without protections: early blockage; with protections: invalid events quarantined | `arch=20, met=20` (40 lost) ([09](submission_evidence/use_case_4/matrix-20261216-183454-c92962/09-poison-event-then-broker-outage/summary.json)) | `arch=51, met=51` (9 quarantined) ([09](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/09-poison-event-then-broker-outage/summary.json)) |
| A→B→C | Without protections: many events lost; with protections: invalid events quarantined | `arch=29, met=29` (31 lost) ([10](submission_evidence/use_case_4/matrix-20261216-183454-c92962/10-consumer-loss-then-broker-outage-then-poison-event/summary.json)) | `arch=57, met=57` (3 quarantined) ([10](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/10-consumer-loss-then-broker-outage-then-poison-event/summary.json)) |
| A→C→B | Without protections: many events lost; with protections: invalid events quarantined | `arch=33, met=33` (27 lost) ([11](submission_evidence/use_case_4/matrix-20261216-183454-c92962/11-consumer-loss-then-poison-event-then-broker-outage/summary.json)) | `arch=54, met=54` (6 quarantined) ([11](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/11-consumer-loss-then-poison-event-then-broker-outage/summary.json)) |
| B→A→C | Without protections: greatest loss; with protections: invalid events quarantined | `arch=14, met=14` (46 lost) ([12](submission_evidence/use_case_4/matrix-20261216-183454-c92962/12-broker-outage-then-consumer-loss-then-poison-event/summary.json)) | `arch=57, met=57` (3 quarantined) ([12](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/12-broker-outage-then-consumer-loss-then-poison-event/summary.json)) |
| B→C→A | Without protections: greatest loss; with protections: invalid events quarantined | `arch=14, met=14` (46 lost) ([13](submission_evidence/use_case_4/matrix-20261216-183454-c92962/13-broker-outage-then-poison-event-then-consumer-loss/summary.json)) | `arch=54, met=54` (6 quarantined) ([13](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/13-broker-outage-then-poison-event-then-consumer-loss/summary.json)) |
| C→A→B | Without protections: early blockage; with protections: invalid events quarantined | `arch=20, met=20` (40 lost) ([14](submission_evidence/use_case_4/matrix-20261216-183454-c92962/14-poison-event-then-consumer-loss-then-broker-outage/summary.json)) | `arch=51, met=51` (9 quarantined) ([14](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/14-poison-event-then-consumer-loss-then-broker-outage/summary.json)) |
| C→B→A | Without protections: early blockage; with protections: invalid events quarantined | `arch=20, met=20` (40 lost) ([15](submission_evidence/use_case_4/matrix-20261216-183454-c92962/15-poison-event-then-broker-outage-then-consumer-loss/summary.json)) | `arch=51, met=51` (9 quarantined) ([15](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/15-poison-event-then-broker-outage-then-consumer-loss/summary.json)) |

What I noticed about the order of the faults: The order in which the faults occurred had an impact on the results. When `broker-outage` occurred first at 5s, the unprotected system had the most loss, with only 14 out of 60 events being processed by the archive and metrics readers. This was because 46 documents were completed during the outage from 5s to 25s, and their completion events were dropped. I also noticed that the earlier `poison-event` occurred, the more invalid events were generated. At 5s, 10s, and 15s there were 9, 6, and 3 invalid events respectively, which explains why the protected results had 51, 54, or 57 valid events.

## 6. Protection order

Chosen order: `deadline → queue → retry → attempt-timeout`
`--mitigation deadline --mitigation queue --mitigation retry --mitigation attempt-timeout --deadline 60s --attempt-timeout 5s --max-attempts 3 --backoff exponential --jitter on --queue-limit 60`

- I placed `deadline` first because I wanted the 60-second deadline to include the entire time it takes to complete a request, including time spent waiting in the queue, retrying, and executing the request.
- I placed `queue` next to limit the number of requests waiting to 60. A request holds its queue/admission slot while it waits between retry attempts.
- Lastly, I placed `retry` before `attempt-timeout` (5s) so that every attempt has its own 5-second timeout. If the attempt fails, the request can be retried using exponential backoff with jitter, up to 3 total attempts. The outer deadline still limits the total time to 60 seconds.

Changed-order comparison (`queue → deadline → retry → attempt-timeout`):
To see if changing the order would affect my results, I placed `queue` before `deadline` and kept all the other settings the same. I tested the new order on one pair and two triples of faults:
- Pair (`consumer-loss → broker-outage`): [run-20261216-192445-a44e0d](submission_evidence/use_case_4/run-20261216-192445-a44e0d/summary.json) — 60/60 completed, p95 = 0.651s, `arch=60, met=60`.
- Triple 1 (`consumer-loss → broker-outage → poison-event`): [run-20261216-192506-303bd6](submission_evidence/use_case_4/run-20261216-192506-303bd6/summary.json) — 60/60 completed, p95 = 0.651s, `arch=57, met=57`.
- Triple 2 (`poison-event → consumer-loss → broker-outage`): [run-20261216-192516-d4579d](submission_evidence/use_case_4/run-20261216-192516-d4579d/summary.json) — 60/60 completed, p95 = 0.651s, `arch=51, met=51`.

Why I would keep my original order: I did not see a difference in the results when I changed the order of the protections. This makes sense because the maximum queue depth was only 2 during these faults, meaning that neither configuration reached the 60-second deadline. However, if the system experienced a higher workload or the AI workers became slower, placing `queue` before `deadline` could become a problem. The deadline would not start until a request left the queue, meaning that the total time spent waiting and processing could exceed 60 seconds. For this reason, I believe that keeping `deadline` first is the better option for my use case.

## 7. Recovery and streaming investigation

For this part of my project, I focused on state recovery and replay, late data and event-time windows, and the difference between delivery and processing (outbox/inbox/DLQ).

1. Late data and event-time windows: One issue that I did not initially expect was the loss of metrics updates even when replay and recovery were enabled. In my first protected matrix ([matrix-20261216-184202-79bd93](submission_evidence/use_case_4/matrix-20261216-184202-79bd93/01-consumer-loss/summary.json)), `--late-policy revise` was enabled, but I had left `--allowed-lateness` at its default value. After the reader recovered from `consumer-loss` at 25s, events belonging to the 0–10s window were arriving around 15–20s late. As a result, 8 updates were dropped. This meant that even though `archive` contained all 60 summaries and `reader_lag` was 0, `metrics` had only counted 52 out of 60 documents. I addressed this issue by adding `--allowed-lateness 60s` ([run-20261216-185748-4cbc21](submission_evidence/use_case_4/run-20261216-185748-4cbc21/summary.json) and [matrix-20261216-192212-895f8e](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/01-consumer-loss/summary.json)) to my configuration. After doing this, `window_revisions` increased from 16 to 24, `late_window_updates_dropped` decreased to 0, and `metrics` was able to count all 60/60 documents.
2. Delivery vs. processing & state recovery: Another important thing I learned from my experiments was the difference between successfully generating a summary and successfully processing its completion event. During the unprotected `broker-outage` run, `completed=60`, but only 14 out of 60 summaries were archived and counted in metrics. Using `--outbox on` allowed the completion events to be saved until the broker recovered. I also used `--replay on --state-recovery changelog` to restore the state lost during reader failure (`state_restorations=1`) and `--inbox on` to prevent events from being counted more than once if they were delivered again.
3. Simulation vs. production: Since the project is a simulation, implementing the same protections in an actual distributed system would require additional considerations. For example, a system using Kafka and Flink/Postgres would also need durable broker replication across different machines, persistent checkpoints for the readers' state (such as using RocksDB or a database), and separate transactional outbox relays rather than just in-process memory.

## 8. Recommendation and limitations

Based on the results of my experiments, this is the configuration I would recommend for Use Case 4:

```bash
python final_project/distributed_ai_lab.py run --use-case 4 \
  --messaging-streaming STREAM --messaging-use events \
  --event-use archive --event-use metrics \
  --time-basis event --window-size 10s --window-advance 10s \
  --late-policy revise --allowed-lateness 60s \
  --outbox on --inbox on --dead-letter on --replay on --state-recovery changelog \
  --duration 80s \
  --mitigation deadline --mitigation queue --mitigation retry --mitigation attempt-timeout \
  --deadline 60s --attempt-timeout 5s --max-attempts 3 --backoff exponential --jitter on --queue-limit 60
```

- Final results: This configuration met all of the requirements of Use Case 4 in the baseline and all 15 fault schedules in [matrix-20261216-192212-895f8e](submission_evidence/use_case_4/matrix-20261216-192212-895f8e/matrix.json) (all times are simulated).
- Limitations & when to choose differently: Although my configuration met the requirements, there are still some tradeoffs. Using `--allowed-lateness 60s` allows the system to account for late events, but it also means that the windows have to remain open for longer, which would require more memory and state in an actual streaming system. Under a 2.5x demand surge ([run-20261216-193136-1d8727](submission_evidence/use_case_4/run-20261216-193136-1d8727/summary.json)), 2 of 150 requests were still rejected by the 60-slot queue. If the system needed to handle large increases in requests while AI workers were unavailable, and higher latency was acceptable, I would consider using `--messaging-use both` instead. However, for my use case I prefer sending the requests directly to the AI workers because of the difference in latency that I observed during the broker outage.

## 9. Individual contribution and sources

For my individual contribution, I chose Use Case 4 and was responsible for running the baseline, the unprotected matrix, and the initial and revised protected matrices. I also experimented with changing the order of the protections, compared three storage settings individually, compared direct request delivery to stream request delivery, and tested the system under a demand surge. I reviewed the results in the `summary.json` files to better understand the behavior of the system. This was how I identified that some late metrics updates were being dropped and figured out how to address the issue by changing the allowed lateness setting.

- Course sources: `final_project/README.md`, `final_project/use_cases/use_case_4.md`, `final_project/TERMINOLOGY.md`, and course readings on messaging/streaming, resilience, and distributed storage.
- Evidence folder: [submission_evidence/use_case_4/](submission_evidence/use_case_4/)