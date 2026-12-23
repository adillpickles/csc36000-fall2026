# Individual report: use case 3 — AI wildlife labeling

- Student name: Adil Ahmed
- Group: Group 2
- Repository checkout commit: `281001951db072ecc8c2e4f7ccc3567da552b65b`
- Final exam choice: 100-question multiple-choice quiz

All times in this report are simulated seconds, not real-world measurements.

## 1. My use case and its required outcomes

Two university departments use the labeling service on the same set of wildlife photographs. One department adds animal labels such as `bird`, and the other adds habitat labels such as `wetland`, so one photograph's record gets additions from both sides. A request goes to an AI worker, which returns a label. The service writes that label into the photograph's record, and the three storage computers keep copies of it. What must never happen is that one department's addition erases the other's, or that a repeated completion notice creates a second history entry for the same work. The simulator uses fixed example labels and simulated time; it does not look at real photographs or run an AI model.

My case description and exact requirements are in [use_cases/use_case_3.md](use_cases/use_case_3.md).

### Requirement checklist for my final configuration

Evidence is from the protected matrix, which runs my final configuration through all 16 schedules.

| Required outcome | Schedule or probe | Verdict | Evidence |
| --- | --- | --- | --- |
| Normal service: all 60 submissions get fresh, acknowledged results within 15 s | Baseline | Met | 60/60, slowest 0.42 s. [summary](submission_evidence/use_case_3/matrix-20261216-034333-005c04/00-baseline/summary.json) |
| During failure: at least 95% (57 of 60) get fresh, acknowledged results within 15 s | All 15 fault schedules | Met | Lowest result 59/60, slowest response 11.21 s. See section 5 |
| Every other submission gets an explicit failure within 15 s | All 15 fault schedules | Met | 2 schedules had one explicit `overloaded` refusal: [A → C → B](submission_evidence/use_case_3/matrix-20261216-034333-005c04/11-network-split-then-duplicate-events-then-slow-documents/observations.jsonl), [C → A → B](submission_evidence/use_case_3/matrix-20261216-034333-005c04/14-duplicate-events-then-network-split-then-slow-documents/observations.jsonl) |
| No submission pending at the end | All 16 schedules | Met | 0 pending in every run. See section 5 |
| At 60 s, all 3 storage computers hold both `bird` and `wetland` for all 4 photos | All 16 schedules | Met | 12 of 12 copies correct in every run (`week06.shared_labels`). See section 5 |
| Archive activity enabled; every completion event present exactly once | All 16 schedules | Met | Archive records = unique event IDs = stored results in every run. See section 5 |
| Essential check: conflict resolution and replication under a network partition | Single A | Met | [summary](submission_evidence/use_case_3/matrix-20261216-034333-005c04/01-network-split/summary.json) |
| Essential check: duplicate delivery must not create a second archive entry | Single C | Met | [summary](submission_evidence/use_case_3/matrix-20261216-034333-005c04/03-duplicate-events/summary.json) |
| Accepted additions are not discarded after a split | All 16 schedules | Met | 12 of 12 copies hold `bird,wetland` in every run (`week06.shared_labels`). See section 5 |
| A repeated notice does not add an extra label | Single C and all C schedules | Met | 12 of 12 copies hold `bird,wetland`; see [single C](submission_evidence/use_case_3/matrix-20261216-034333-005c04/03-duplicate-events/summary.json) and section 5 |

## 2. Storage and coordination decisions

### Changes tested one at a time

Each run uses the same 60 requests and the same network partition (5 s to 25 s). "Labels kept" counts the 12 copies (4 photos on 3 computers) that end with both labels. The single-change runs add one flag to the single A run command, `python final_project/distributed_ai_lab.py run --use-case 3 --duration 60s --event-use archive --messaging-streaming STREAM --messaging-use events --conflicts OP_CRDT --fault network-split@5s --recover-at 25s`; the flag is the setting named in the row. The starting `APP_RECONCILE` run leaves out `--conflicts OP_CRDT`.

| Change | Labels kept | Acknowledged additions | Evidence |
| --- | --- | --- | --- |
| Starting settings: `APP_RECONCILE` (replace) | 0/12 | 60/60 | [summary](submission_evidence/use_case_3/run-20261216-034326-33dbe3/summary.json) |
| Conflicts changed to `OP_CRDT` (merge) | 12/12 | 60/60 | [summary](submission_evidence/use_case_3/run-20261216-034327-b1d85d/summary.json) |
| Conflicts changed to `STATE_CRDT` (merge) | 12/12 | 60/60 | [summary](submission_evidence/use_case_3/run-20261216-034327-8f0f48/summary.json) |
| `OP_CRDT`, write completion changed to `ACK_QUORUM` | 12/12 | 39/60 | [summary](submission_evidence/use_case_3/run-20261216-034327-70d0e6/summary.json) |
| `OP_CRDT`, write completion changed to `ACK_ALL` | 12/12 | 15/60 | [summary](submission_evidence/use_case_3/run-20261216-034328-46d1bd/summary.json) |
| `OP_CRDT`, leader replication changed to `SINGLE_LEADER` | 12/12 | 39/60 | [summary](submission_evidence/use_case_3/run-20261216-034328-33b56e/summary.json) |

Replacement loses labels even with no fault at all: 0/12 copies kept both labels in the [healthy starting run](submission_evidence/use_case_3/run-20261216-034324-ae4634/summary.json), compared with 12/12 in the [healthy merge run](submission_evidence/use_case_3/run-20261216-034326-465ab9/summary.json).

`APP_RECONCILE` replaces the old value with the new one, so the record keeps the update with the newest timestamp. Both departments write to the same photograph record, so even with no fault, one label overwrites the other. That is how the healthy starting run ended with 0 of 12 copies keeping both labels. `OP_CRDT` and `STATE_CRDT` treat the value as a set of comma separated labels and combine the additions into `bird,wetland`, and 12 of 12 copies kept both. The cost is that this merge only adds labels. It cannot remove or correct one, and it only works because the value here is a set of short tokens. The 56 of 60 `week06_view_mismatches` in the healthy summaries are expected: a merged record holds both labels, while the write check compares against only the single label one department asked for, as the case description warns.

`ACK_QUORUM` needs 2 of 3 acknowledgments and `ACK_ALL` needs all 3. During the split n2 is unreachable, so a write that reaches n2 can only collect one acknowledgment, and once all three are needed every write during the split fails. With `SINGLE_LEADER` the other nodes must forward to the leader, and n2 cannot reach the leader while the link is cut. In the runs that changed one setting, acknowledged additions fell from 60 to 39 with `ACK_QUORUM`, 15 with `ACK_ALL`, and 39 with `SINGLE_LEADER`. Both the quorum and the all-copies runs still reported 60 completions, while `write_acknowledged` was false for 21 and 45 of them, so a caller was told `completed` even when the save was not confirmed. I chose `ACK_ONE` and `MULTI_LEADER` because each side can still accept its department's additions during the split, and the merge repairs the copies afterwards. The risk is that a write is acknowledged when the accepting node stores it, before the other copies arrive. If that node lost its data before repair, the addition would be lost.

### All ten topics

| Topic | My choice | Alternative tested | What changed in the result | Cost of my choice |
| --- | --- | --- | --- | --- |
| Partitioning | `HASH_MOD` | `KEY_RANGE` | Outcome the same. `KEY_RANGE` put all 60 requests' records on n1; `HASH_MOD` split them 45 on n1 and 15 on n2. [evidence](submission_evidence/use_case_3/run-20261216-034442-d05a4f/summary.json) | Adding or removing a node remaps most keys to new owners. |
| Request routing | `FORWARD` | `CLIENT_AWARE` | Outcome the same. Calls between computers rose from 1176 to 1275. [evidence](submission_evidence/use_case_3/run-20261216-034442-b1cd52/summary.json) | The caller relies on the receiving node to forward the request to the owner. |
| Leader replication | `MULTI_LEADER` | `SINGLE_LEADER` | Acknowledged additions fell from 60 to 39. [evidence](submission_evidence/use_case_3/run-20261216-034328-33b56e/summary.json) | More than one node can accept additions at the same time, so conflicting values must be merged. |
| Replication | `STATE` | `LOG` | No difference in this case. [evidence](submission_evidence/use_case_3/run-20261216-034442-601ca1/summary.json) | `STATE` replicates whole values instead of indexed log entries. |
| Write completion | `ACK_ONE` | `ACK_QUORUM`, `ACK_ALL` | Acknowledged additions fell from 60 to 39 and 15. [quorum](submission_evidence/use_case_3/run-20261216-034327-70d0e6/summary.json), [all](submission_evidence/use_case_3/run-20261216-034328-46d1bd/summary.json) | A write is acknowledged on one copy, so a node that fails before the other copies arrive loses it. |
| Conflict resolution | `OP_CRDT` | `APP_RECONCILE`, `STATE_CRDT` | Replacement kept 0 of 12; both merge modes kept 12 of 12. [replace](submission_evidence/use_case_3/run-20261216-034326-33dbe3/summary.json), [state merge](submission_evidence/use_case_3/run-20261216-034327-8f0f48/summary.json) | It only merges token sets, so labels cannot be removed or corrected. |
| Processing guarantees and resume | `AT_LEAST_ONCE`, `LOG` | `EXACTLY_ONCE` | No difference in this case. [evidence](submission_evidence/use_case_3/run-20261216-034443-3c8dfb/summary.json) | A step can run more than once after an uncertain result, so repeated effects must be prevented elsewhere. |
| Session models | `NO_SESSION` | `MONOTONIC_READS` | Outcome the same. [evidence](submission_evidence/use_case_3/run-20261216-034443-cf1b02/summary.json) | No read guarantee, so a client might see an older copy after a newer read. |
| Leader election | `RAFT_STYLE` | `BULLY` | Outcome the same. [evidence](submission_evidence/use_case_3/run-20261216-034443-8cd9bb/summary.json) | Choosing or changing a coordinator needs a majority of the nodes to agree. |
| Atomic commit | `SINGLE_KEY_ONLY` | Not tested | This case does not run the two-record transaction, so this setting is not exercised. | A two-record change cannot be made atomic. |

Here the shared data is one photograph's label set, so several of the ten topics do not decide the outcome. Partitioning and routing only choose which computer handles a write, and the two layouts and two routes produced the same results. Replication mode and processing guarantees made no difference because each write is one step. Leader election made no difference because `MULTI_LEADER` does not depend on a single coordinator, and session models made no difference because the lab reads back from n1 after each write and the 60 results were the same in both runs. Atomic commit is not exercised because this case has no two-record transaction. Conflict resolution is the setting that decides whether both labels survive, which is why most of the experiments concentrated there. `OP_CRDT` and `STATE_CRDT` gave the same result, and I kept `OP_CRDT` because it records each addition as an operation with its own id instead of only comparing version vectors.

## 3. Messaging and streaming

Messages carry completion notices ("this photo was labeled"). The archive activity reads them and keeps the history. Requests go straight to the AI workers.

### Completion notices: direct or stream

| Configuration | Situation | Slowest response | Archive | Evidence |
| --- | --- | --- | --- | --- |
| DIRECT | No problem | 0.44 s | 60 records | [summary](submission_evidence/use_case_3/run-20261216-034341-7a613a/summary.json) |
| STREAM | No problem | 0.42 s | 60 records | [summary](submission_evidence/use_case_3/run-20261216-034326-465ab9/summary.json) |
| DIRECT | Slow archive reader | 2.42 s | 60 records | [summary](submission_evidence/use_case_3/run-20261216-034342-aecb67/summary.json) |
| STREAM | Slow archive reader | 0.42 s | 60 records | [summary](submission_evidence/use_case_3/run-20261216-034342-6ee752/summary.json) |
| STREAM, no outbox | Message broker down 5–25 s | 0.42 s | 15 records (45 missing) | [summary](submission_evidence/use_case_3/run-20261216-034342-7107be/summary.json) |
| STREAM, outbox on | Message broker down 5–25 s | 0.42 s | 60 records | [summary](submission_evidence/use_case_3/run-20261216-034343-5b88a7/summary.json) |

With a direct call the caller waits for the archive reader. When the reader was slowed to two seconds, the slowest response rose from 0.44 s to 2.42 s. With a stream it stayed at 0.42 s because the archive reads at its own pace. A stream also keeps the notices for later reading. The outbox saves the intention to publish alongside the saved result: without it, a broker outage left 45 of the 60 notices unsent (15 records reached the archive), and with it the archive ended with all 60 records. The cost is that the response no longer waits for the archive, so the history can lag behind an answer the user already has. A retained stream also keeps records until retention removes them.

### Getting requests to the AI worker

Same workload, protections and archive. Only the path the requests take changes.

| Request path | Situation | Successful | Slowest response | Evidence |
| --- | --- | --- | --- | --- |
| Direct | No problem | 60/60 | 0.42 s | [summary](submission_evidence/use_case_3/matrix-20261216-034333-005c04/00-baseline/summary.json) |
| Through the stream | No problem | 60/60 | 4.54 s | [summary](submission_evidence/use_case_3/run-20261216-034344-eb55ce/summary.json) |
| Direct | Slow documents | 60/60 | 11.21 s | [summary](submission_evidence/use_case_3/matrix-20261216-034333-005c04/02-slow-documents/summary.json) |
| Through the stream (2 consumers, 3 partitions) | Slow documents | 41/60 | 15.0 s | [summary](submission_evidence/use_case_3/run-20261216-034344-519661/summary.json) |
| Through the stream (6 consumers, 6 partitions) | Slow documents | 58/60 | 15.0 s | [summary](submission_evidence/use_case_3/run-20261216-034344-91b7a4/summary.json) |
| Direct | Message broker down | 60/60 | 0.42 s | [summary](submission_evidence/use_case_3/run-20261216-034346-c3e357/summary.json) |
| Through the stream | Message broker down | 30/60 | 15.0 s | [summary](submission_evidence/use_case_3/run-20261216-034345-d7aae4/summary.json) |

Sending requests directly avoids the broker: the slowest response is 0.42 s direct against 4.54 s through the stream even in a healthy run, because a streamed request waits for the consumer that owns its partition. With two consumers and three partitions, one consumer owns two partitions that carried 45 of the 60 requests, so its work acts like a single queue. With documents slow, direct delivery still delivered 60/60 within 11.21 s, while through the stream only 41/60 made it in time. When the broker was down for 20 s, direct requests were unaffected (60/60 at 0.42 s), but through the stream only 30/60 completed and the rest timed out at 15 s. A request that waits past 15 s becomes an explicit timeout. The deadline stops the caller waiting, and expired queued work is discarded when the consumer reaches it.

### Normal demand compared with a surge

This is an extra investigation. `surge` is not on the case 3 problem menu. It adds two extra submissions per arrival while active, so 150 are offered instead of 60.

| Configuration | Demand | Successful | Other outcomes | Evidence |
| --- | --- | --- | --- | --- |
| No protections | Normal | 60/60 | none | [summary](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/00-baseline/summary.json) |
| No protections | Surge | 118/150 | 32 overloaded | [summary](submission_evidence/use_case_3/run-20261216-034347-4b0aed/summary.json) |
| With protections | Normal | 60/60 | none | [summary](submission_evidence/use_case_3/matrix-20261216-034333-005c04/00-baseline/summary.json) |
| With protections | Surge | 150/150 | none | [summary](submission_evidence/use_case_3/run-20261216-034348-889ec7/summary.json) |

During the surge the service was offered 150 requests instead of 60. Without protections, 118 completed and 32 were refused as overloaded; at each of those 32 refusals all four AI worker slots were busy. With the deadline, queue and retries, all 150 completed and the slowest response was 0.54 s. The waiting queue held requests until one of the four application worker slots was free instead of refusing them at once: 150 requests entered the queue and at most 2 waited at the same time. No retries happened in that run, so the queue alone absorbed the surge. The protections did not make the AI workers faster; they turned refusals into short waits.

## 4. My three problems and predictions

| Problem | What happens | CLI name | My prediction |
| --- | --- | --- | --- |
| A | Network partition: storage computer n2 cannot talk to n0 or n1, so the two departments' copies drift apart | `network-split` | A network split alone should not fail any request when merging is on: both sides keep accepting and the copies catch up after 25 s. |
| B | Timeouts / Progressive Collapse: document preparation takes 3 extra seconds and ties up the AI workers | `slow-documents` | Slow documents should saturate the four AI worker slots, so I expected many requests to be refused as overloaded. |
| C | Delivery guarantees / Idempotent operations: the same completion notice arrives twice | `duplicate-events` | Responses should be fine, but the archive should get more records than events, because nothing removes duplicate notices. |

Both essential single-problem checks for this case (network partition and duplicate delivery) are in my matrix. I wrote the prediction column after seeing the single-problem runs, so it is not blind.

Network partition: while n2 is cut off, each department's addition can land on a different copy, so a label is only safe if the copies are merged after the split ends. Slow documents: preparation holds AI worker slots for three extra seconds, so the departments' requests wait or fail instead of getting their labels within 15 s. This can lead to progressive collapse: a few slow document jobs can hold all four worker slots, and later requests are refused even though they would be quick. Duplicate events: the same completion notice processed twice adds a second history entry for the same work, so the archive no longer matches the 60 photos.

## 5. Experiments and evidence

Problems start at 5, 10 and 15 s in the order shown, overlap, and are all removed at 25 s. Each run lasts 60 s. Both matrices use the same storage settings and the same capacity: 2 AI workers with 2 slots each, 4 application workers, 3 partitions and 2 consumers. Each linked run's `config.json` records its exact command and settings.

**Without protections** ([all 16 runs](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/matrix.json)):

```bash
python final_project/distributed_ai_lab.py matrix --use-case 3 --duration 60s --event-use archive --messaging-streaming STREAM --messaging-use events --conflicts OP_CRDT --problems network-split slow-documents duplicate-events
```

**With protections** ([all 16 runs](submission_evidence/use_case_3/matrix-20261216-034333-005c04/matrix.json)):

```bash
python final_project/distributed_ai_lab.py matrix --use-case 3 --duration 60s --event-use archive --messaging-streaming STREAM --messaging-use events --conflicts OP_CRDT --inbox on --outbox on --mitigation deadline --mitigation queue --mitigation retry --deadline 15s --max-attempts 3 --backoff exponential --jitter on --problems network-split slow-documents duplicate-events
```

"Successful" means fresh, acknowledged and within 15 s. All 12 label copies were correct in all 32 runs, and no request was left pending.

| Schedule | Prediction | Without protections | With protections |
| --- | --- | --- | --- |
| No problem | Pass both | **Pass.** 60/60 successful, slowest 0.42 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/00-baseline/summary.json) | **Pass.** 60/60 successful, slowest 0.42 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/00-baseline/summary.json) |
| A | Pass both | **Pass.** 60/60 successful, slowest 0.42 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/01-network-split/summary.json) | **Pass.** 60/60 successful, slowest 0.42 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/01-network-split/summary.json) |
| B | Fail unprotected; pass protected | **Fail.** 41/60 successful, slowest 3.41 s, 41 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/02-slow-documents/summary.json) | **Pass.** 60/60 successful, slowest 11.21 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/02-slow-documents/summary.json) |
| C | Fail unprotected; pass protected | **Fail.** 60/60 successful, slowest 0.42 s, 105 records (45 duplicates). [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/03-duplicate-events/summary.json) | **Pass.** 60/60 successful, slowest 0.42 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/03-duplicate-events/summary.json) |
| A → B | Fail unprotected (like B alone); pass protected | **Fail.** 45/60 successful, slowest 3.42 s, 45 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/04-network-split-then-slow-documents/summary.json) | **Pass.** 60/60 successful, slowest 9.47 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/04-network-split-then-slow-documents/summary.json) |
| B → A | Fail unprotected; pass protected | **Fail.** 41/60 successful, slowest 3.41 s, 41 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/06-slow-documents-then-network-split/summary.json) | **Pass.** 60/60 successful, slowest 11.21 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/06-slow-documents-then-network-split/summary.json) |
| A → C | Fail unprotected; pass protected | **Fail.** 60/60 successful, slowest 0.42 s, 91 records (31 duplicates). [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/05-network-split-then-duplicate-events/summary.json) | **Pass.** 60/60 successful, slowest 0.42 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/05-network-split-then-duplicate-events/summary.json) |
| C → A | Fail unprotected; pass protected | **Fail.** 60/60 successful, slowest 0.42 s, 105 records (45 duplicates). [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/08-duplicate-events-then-network-split/summary.json) | **Pass.** 60/60 successful, slowest 0.42 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/08-duplicate-events-then-network-split/summary.json) |
| B → C | Fail unprotected; pass protected | **Fail.** 41/60 successful, slowest 3.41 s, 61 records (20 duplicates). [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/07-slow-documents-then-duplicate-events/summary.json) | **Pass.** 60/60 successful, slowest 11.21 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/07-slow-documents-then-duplicate-events/summary.json) |
| C → B | Fail unprotected; pass protected | **Fail.** 45/60 successful, slowest 3.42 s, 75 records (30 duplicates). [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/09-duplicate-events-then-slow-documents/summary.json) | **Pass.** 60/60 successful, slowest 9.47 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/09-duplicate-events-then-slow-documents/summary.json) |
| A → B → C | Fail unprotected; pass protected | **Fail.** 45/60 successful, slowest 3.42 s, 56 records (11 duplicates). [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/10-network-split-then-slow-documents-then-duplicate-events/summary.json) | **Pass.** 60/60 successful, slowest 9.47 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/10-network-split-then-slow-documents-then-duplicate-events/summary.json) |
| A → C → B | Fail unprotected; pass protected | **Fail.** 53/60 successful, slowest 3.42 s, 77 records (24 duplicates). [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/11-network-split-then-duplicate-events-then-slow-documents/summary.json) | **Pass.** 59/60 successful, slowest 5.11 s, 59 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/11-network-split-then-duplicate-events-then-slow-documents/summary.json) |
| B → A → C | Fail unprotected; pass protected | **Fail.** 41/60 successful, slowest 3.41 s, 54 records (13 duplicates). [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/12-slow-documents-then-network-split-then-duplicate-events/summary.json) | **Pass.** 60/60 successful, slowest 11.21 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/12-slow-documents-then-network-split-then-duplicate-events/summary.json) |
| B → C → A | Fail unprotected; pass protected | **Fail.** 41/60 successful, slowest 3.41 s, 61 records (20 duplicates). [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/13-slow-documents-then-duplicate-events-then-network-split/summary.json) | **Pass.** 60/60 successful, slowest 11.21 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/13-slow-documents-then-duplicate-events-then-network-split/summary.json) |
| C → A → B | Fail unprotected; pass protected | **Fail.** 53/60 successful, slowest 3.42 s, 91 records (38 duplicates). [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/14-duplicate-events-then-network-split-then-slow-documents/summary.json) | **Pass.** 59/60 successful, slowest 5.11 s, 59 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/14-duplicate-events-then-network-split-then-slow-documents/summary.json) |
| C → B → A | Fail unprotected; pass protected | **Fail.** 45/60 successful, slowest 3.42 s, 75 records (30 duplicates). [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/15-duplicate-events-then-slow-documents-then-network-split/summary.json) | **Pass.** 60/60 successful, slowest 9.47 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/15-duplicate-events-then-slow-documents-then-network-split/summary.json) |

Without protections, 2 of 16 schedules met every requirement. With protections, 16 of 16 did.

B is what broke the response target. With document preparation taking about 3.3 s instead of 0.35 s, the two AI workers with two slots each could not serve three arrivals a second, and the worker chosen by fixed rotation refused what it could not take: 19 of 60 requests were overloaded and 41 succeeded. Retry alone stayed at 41/60, queue alone reached 44/60, and only the full chain let each request wait for a slot and then try another worker, after which all 60 finished within 11.21 s. C broke the archive instead: without the inbox every repeated notice was processed again, so a C schedule had up to 105 archive records for 60 photos (45 repeats), and with the inbox on every C schedule ended at 60 records. The order changes the numbers because the faults start 5 s apart and all end at 25 s: B at 5, 10 or 15 s gives 41, 45 or 53 successes, and C's duplicate count depends on how long C is active and how many requests complete while it is on: 45 when C runs alone for the full 20 s, down to 11 to 13 when C starts at 15 s. A never caused a failure by itself; it only shifted when B or C started. I predicted B and C correctly, but I got the count wrong for A to B: I expected it to match B alone at 41/60 and it was 45/60, because B started at 10 s, not 5 s.

## 6. Protection order

My chain, outermost first:

```text
--mitigation deadline --mitigation queue --mitigation retry
--deadline 15s --max-attempts 3 --backoff exponential --jitter on
```

- `deadline` covers the whole request, from arrival to answer.
- `queue` lets 4 requests work at once. The rest wait in line.
- `retry` tries again when the AI worker it was sent to is full: up to 3 attempts, with exponential backoff and jitter so retries from different requests are spread out instead of arriving together (a thundering herd).

The inbox and outbox are separate settings. Their position in the command does not matter.

### Each protection alone, under slow documents

| Protections | Successful | Evidence |
| --- | --- | --- |
| None | 41/60 | [summary](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/02-slow-documents/summary.json) |
| Retry only | 41/60 | [summary](submission_evidence/use_case_3/run-20261216-034339-d39852/summary.json) |
| Queue only | 44/60 | [summary](submission_evidence/use_case_3/run-20261216-034339-a57568/summary.json) |
| Deadline, queue and retry | 60/60 | [summary](submission_evidence/use_case_3/matrix-20261216-034333-005c04/02-slow-documents/summary.json) |

### Swapping queue and retry

Everything else is the same.

| Schedule | deadline → queue → retry | deadline → retry → queue | Evidence (swapped) |
| --- | --- | --- | --- |
| B | 60/60 | 52/60 (7 overloaded, 1 timed-out) | [summary](submission_evidence/use_case_3/run-20261216-034340-a9f6b8/summary.json) |
| B → A | 60/60 | 52/60 (7 overloaded, 1 timed-out) | [summary](submission_evidence/use_case_3/run-20261216-034340-7a9e3f/summary.json) |
| B → A → C | 60/60 | 52/60 (7 overloaded, 1 timed-out) | [summary](submission_evidence/use_case_3/run-20261216-034340-1e1a5d/summary.json) |
| A → B → C | 60/60 | 56/60 (4 overloaded) | [summary](submission_evidence/use_case_3/run-20261216-034341-37572a/summary.json) |

The swapped order fails the 57 of 60 target in every schedule tested.

```bash
python final_project/distributed_ai_lab.py run --use-case 3 --duration 60s --event-use archive --messaging-streaming STREAM --messaging-use events --conflicts OP_CRDT --inbox on --outbox on --mitigation deadline --mitigation retry --mitigation queue --deadline 15s --max-attempts 3 --backoff exponential --jitter on --fault slow-documents@5s --fault network-split@10s --fault duplicate-events@15s --recover-at 25s
```

With `deadline`, `queue`, `retry`, the first protection, `deadline`, starts the 15 s clock at arrival and covers everything inside it: queue waiting, backoff and attempts. The queue then limits how many requests are active at once, and `retry` works inside the slot it was given. A request gets one of the four queue slots and keeps it while it retries: the slot is held through the exponential backoff, so other requests wait, and the request does not have to queue again for each attempt. With `deadline`, `retry`, `queue`, the retry is outside, so every attempt goes back through the queue. The request gives up its place between attempts and competes again with new arrivals; one request here waited a further 3.5 s for its second attempt. In the runs, that cost is visible. In the normal order the queue never filled (peak 18 waiting of the 20 allowed), no request timed out, and the slowest success was 11.21 s, but one request in each of A → C → B and C → A → B used all three attempts and was refused as overloaded after 2.5 s, so those two schedules ended at 59/60. In the swapped order the three attempts run out first for up to 7 requests, which fail as overloaded 5 to 13 s after arriving, and one more request hits the 15 s deadline in three of the four swapped runs. Keeping the queue slot during the backoff is what makes the retries work: with the retry outside, each attempt has to wait in the queue again and the attempts spread out until they are gone.

## 7. Recovery and streaming investigation

### Investigation 1: state and recovery

The archive reader crashes at 5 s and loses its local copy.

| Recovery setting | Archive at the end | Evidence |
| --- | --- | --- |
| `--state-recovery none` | 46 records (14 missing) | [summary](submission_evidence/use_case_3/run-20261216-034348-569b55/summary.json) |
| `--state-recovery changelog` (my choice) | 60 records | [summary](submission_evidence/use_case_3/run-20261216-034349-d3f586/summary.json) |

### Investigation 2: partitions and parallelism

Requests go through the stream while documents are slow. The AI workers are the same in both runs.

| Partitions and consumers | Successful | Evidence |
| --- | --- | --- |
| 3 partitions, 2 consumers | 41/60 | [summary](submission_evidence/use_case_3/run-20261216-034344-519661/summary.json) |
| 6 partitions, 6 consumers | 58/60 | [summary](submission_evidence/use_case_3/run-20261216-034344-91b7a4/summary.json) |

### Delivery compared with processing

Under duplicate delivery the archive held 105 records for 60 photos [without the inbox](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/03-duplicate-events/summary.json), and 60 with [only the inbox turned on](submission_evidence/use_case_3/run-20261216-034339-b1c55e/summary.json).

After the crash the saved reading position only says where in the stream to continue; it does not restore the records the archive had already built from earlier events. With `--state-recovery none` the archive ended with 46 records (14 missing), while `--state-recovery changelog` rebuilt its local state from the change log and ended at 60. More partitions and consumers helped because a consumer handles one message at a time across all the partitions it owns: with 2 consumers only two execution handlers could work at once, and with slow documents 41/60 succeeded; with 6 partitions and 6 consumers the execution handlers peaked at 5 at once and 58/60 succeeded, though the AI workers could still run only 4. Delivery is not processing: the broker handing the same notice over again makes the reader handle it again. Under duplicate delivery the archive had 105 records for 60 photos without the inbox and 60 with it, even though the number of deliveries was the same.

## 8. Recommendation and limitations

My final configuration:

```bash
python final_project/distributed_ai_lab.py matrix --use-case 3 --duration 60s --event-use archive --messaging-streaming STREAM --messaging-use events --conflicts OP_CRDT --inbox on --outbox on --mitigation deadline --mitigation queue --mitigation retry --deadline 15s --max-attempts 3 --backoff exponential --jitter on --problems network-split slow-documents duplicate-events
```

Every fixed requirement was **met** in all 16 schedules (section 1).

I recommend the configuration in the code block above. A merge mode such as `OP_CRDT` is what makes both departments' labels survive on the same record, `ACK_ONE` with `MULTI_LEADER` keeps both sides accepting during a partition, the stream plus outbox and inbox delivers every completion notice to the archive once, and the deadline, queue and retry chain meets the 15 s response target in all 16 schedules (slowest 11.21 s). The protections cost waiting: with slow documents the median response was 5.14 s, against 0.34 s in the healthy baseline. Two weaknesses remain. First, `OP_CRDT` merges comma separated labels and cannot remove a label. `ACK_ONE` also means a successful answer can sit on one node until repair runs, so a node that failed before repair would lose the addition. Second, the margin on slow documents is small: 11.21 s against a 15 s limit, and two schedules still had one overload refusal each (59/60), so I expect a longer slowdown or one less worker slot to fail the 95% target. I would choose differently for a service where labels can be withdrawn or where an acknowledged write must never be lost: there I would use a quorum write with a single leader and accept refusals during a partition. This is all measured in the simulator; a real service would differ in ways I can only predict. The lab picks an AI worker by strict rotation and repeats the same answer on retry, while a real load balancer would send work to the least busy worker, so fewer requests would be refused there.

## 9. Individual contribution and sources

I picked use case 3 for my individual report and chose the final configuration. I ran the experiments, checked the result files the report links to, and did the analysis in sections 2 to 7. My other group members worked on their own use cases and did not contribute to this report.

Sources:

- [Case 3 description](use_cases/use_case_3.md), [project README](README.md), [lab reference](LAB_REFERENCE.md) and [terminology guide](TERMINOLOGY.md)
- [How the lab compares with real AI services](REAL_AI_SERVICES.md)
- Resilience study guide: `StudyGuide-TopicsInResilience.pdf` and `ResilienceStudyGuideOverview.pdf`
- Messaging and streaming outline: `Week_07_Messaging_Streaming_and_Event_Driven_Systems_Outline.docx`

All evidence is in [submission_evidence/use_case_3/](submission_evidence/use_case_3/).
