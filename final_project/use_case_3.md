# Individual report: use case 3 — AI wildlife labeling

- Student name: Adil Ahmed
- Group: Group 2
- Repository checkout commit: `281001951db072ecc8c2e4f7ccc3567da552b65b`
- Final exam choice: individual presentation

All times in this report are simulated seconds, not real-world measurements.

## 1. My use case and its required outcomes

> **[WRITE #1]** In your own words, 4–6 sentences: who uses this, what happens to one photo request, what must never happen, and what the simulator does not do (no real photos, no real AI).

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

## 2. Storage and coordination decisions

### Changes tested one at a time

Each run uses the same 60 requests and the same network partition (5 s to 25 s). "Labels kept" counts the 12 copies (4 photos on 3 computers) that end with both labels.

| Change | Labels kept | Acknowledged additions | Evidence |
| --- | --- | --- | --- |
| Starting settings: `APP_RECONCILE` (replace) | 0/12 | 60/60 | [summary](submission_evidence/use_case_3/run-20261216-034326-33dbe3/summary.json) |
| Conflicts changed to `OP_CRDT` (merge) | 12/12 | 60/60 | [summary](submission_evidence/use_case_3/run-20261216-034327-b1d85d/summary.json) |
| Conflicts changed to `STATE_CRDT` (merge) | 12/12 | 60/60 | [summary](submission_evidence/use_case_3/run-20261216-034327-8f0f48/summary.json) |
| `OP_CRDT`, write completion changed to `ACK_QUORUM` | 12/12 | 39/60 | [summary](submission_evidence/use_case_3/run-20261216-034327-70d0e6/summary.json) |
| `OP_CRDT`, write completion changed to `ACK_ALL` | 12/12 | 15/60 | [summary](submission_evidence/use_case_3/run-20261216-034328-46d1bd/summary.json) |
| `OP_CRDT`, leader replication changed to `SINGLE_LEADER` | 12/12 | 39/60 | [summary](submission_evidence/use_case_3/run-20261216-034328-33b56e/summary.json) |

Replacement loses labels even with no fault at all: 0/12 copies kept both labels in the [healthy starting run](submission_evidence/use_case_3/run-20261216-034324-ae4634/summary.json), compared with 12/12 in the [healthy merge run](submission_evidence/use_case_3/run-20261216-034326-465ab9/summary.json).

> **[WRITE #2]** Conflict resolution: why does replacing lose a label even when nothing is broken? Why does merging fix it? What is the downside of merging?


> **[WRITE #3]** Write completion and leader replication: why do `ACK_QUORUM`, `ACK_ALL` and `SINGLE_LEADER` refuse additions during the split? Why did you choose `ACK_ONE` and `MULTI_LEADER`, and what risk do you accept?

### All ten topics

| Topic | My choice | Alternative tested | What changed in the result |
| --- | --- | --- | --- |
| Partitioning | `HASH_MOD` | `KEY_RANGE` | Outcome the same. `KEY_RANGE` put all 60 requests' records on n1; `HASH_MOD` split them 45 on n1 and 15 on n2. [evidence](submission_evidence/use_case_3/run-20261216-034442-d05a4f/summary.json) |
| Request routing | `FORWARD` | `CLIENT_AWARE` | Outcome the same. Calls between computers rose from 1176 to 1275. [evidence](submission_evidence/use_case_3/run-20261216-034442-b1cd52/summary.json) |
| Leader replication | `MULTI_LEADER` | `SINGLE_LEADER` | Acknowledged additions fell from 60 to 39. [evidence](submission_evidence/use_case_3/run-20261216-034328-33b56e/summary.json) |
| Replication | `STATE` | `LOG` | No difference in this case. [evidence](submission_evidence/use_case_3/run-20261216-034442-601ca1/summary.json) |
| Write completion | `ACK_ONE` | `ACK_QUORUM`, `ACK_ALL` | Acknowledged additions fell from 60 to 39 and 15. [quorum](submission_evidence/use_case_3/run-20261216-034327-70d0e6/summary.json), [all](submission_evidence/use_case_3/run-20261216-034328-46d1bd/summary.json) |
| Conflict resolution | `OP_CRDT` | `APP_RECONCILE`, `STATE_CRDT` | Replacement kept 0 of 12; both merge modes kept 12 of 12. [replace](submission_evidence/use_case_3/run-20261216-034326-33dbe3/summary.json), [state merge](submission_evidence/use_case_3/run-20261216-034327-8f0f48/summary.json) |
| Processing guarantees and resume | `AT_LEAST_ONCE`, `LOG` | `EXACTLY_ONCE` | No difference in this case. [evidence](submission_evidence/use_case_3/run-20261216-034443-3c8dfb/summary.json) |
| Session models | `NO_SESSION` | `MONOTONIC_READS` | Outcome the same. [evidence](submission_evidence/use_case_3/run-20261216-034443-cf1b02/summary.json) |
| Leader election | `RAFT_STYLE` | `BULLY` | Outcome the same. [evidence](submission_evidence/use_case_3/run-20261216-034443-8cd9bb/summary.json) |
| Atomic commit | `SINGLE_KEY_ONLY` | Not tested | This case does not run the two-record transaction, so this setting is not exercised. |

> **[WRITE #4]** The topics that made no difference: in 3–5 sentences, why aren't partitioning, routing, replication mode, processing guarantees, session models, leader election and atomic commit central to this case?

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

> **[WRITE #5]** Why a stream for the completion notices instead of direct calls? What does the outbox do for you? What does using a stream cost?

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

> **[WRITE #6]** Why send requests directly instead of through the stream? What happens to a request if the broker is down, or if it waits past 15 seconds?

### Normal demand compared with a surge

This is an extra investigation. `surge` is not on the case 3 problem menu. It adds two extra submissions per arrival while active, so 150 are offered instead of 60.

| Configuration | Demand | Successful | Other outcomes | Evidence |
| --- | --- | --- | --- | --- |
| No protections | Normal | 60/60 | none | [summary](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/00-baseline/summary.json) |
| No protections | Surge | 118/150 | 32 overloaded | [summary](submission_evidence/use_case_3/run-20261216-034347-4b0aed/summary.json) |
| With protections | Normal | 60/60 | none | [summary](submission_evidence/use_case_3/matrix-20261216-034333-005c04/00-baseline/summary.json) |
| With protections | Surge | 150/150 | none | [summary](submission_evidence/use_case_3/run-20261216-034348-889ec7/summary.json) |

> **[WRITE #7]** What did the surge do without protections, and what did the waiting queue change?

## 4. My three problems and predictions

| Problem | What happens | CLI name | My prediction |
| --- | --- | --- | --- |
| A | Network partition: storage computer n2 cannot talk to n0 or n1, so the two departments' copies drift apart | `network-split` | [PREDICTION A] |
| B | Timeouts / Progressive Collapse: document preparation takes 3 extra seconds and ties up the AI workers | `slow-documents` | [PREDICTION B] |
| C | Delivery guarantees / Idempotent operations: the same completion notice arrives twice | `duplicate-events` | [PREDICTION C] |

Both essential single-problem checks for this case (network partition and duplicate delivery) are in my matrix.


> **[WRITE #8]** Why do these three problems matter to the two departments? One sentence each.

## 5. Experiments and evidence

Problems start at 5, 10 and 15 s in the order shown, overlap, and are all removed at 25 s. Each run lasts 60 s. Both matrices use the same storage settings and the same capacity: 2 AI workers with 2 slots each, 4 application workers, 3 partitions and 2 consumers.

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
| No problem | [PREDICTION] | **Pass.** 60/60 successful, slowest 0.42 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/00-baseline/summary.json) | **Pass.** 60/60 successful, slowest 0.42 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/00-baseline/summary.json) |
| A | [PREDICTION] | **Pass.** 60/60 successful, slowest 0.42 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/01-network-split/summary.json) | **Pass.** 60/60 successful, slowest 0.42 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/01-network-split/summary.json) |
| B | [PREDICTION] | **Fail.** 41/60 successful, slowest 3.41 s, 41 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/02-slow-documents/summary.json) | **Pass.** 60/60 successful, slowest 11.21 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/02-slow-documents/summary.json) |
| C | [PREDICTION] | **Fail.** 60/60 successful, slowest 0.42 s, 105 records (45 duplicates). [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/03-duplicate-events/summary.json) | **Pass.** 60/60 successful, slowest 0.42 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/03-duplicate-events/summary.json) |
| A → B | [PREDICTION] | **Fail.** 45/60 successful, slowest 3.42 s, 45 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/04-network-split-then-slow-documents/summary.json) | **Pass.** 60/60 successful, slowest 9.47 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/04-network-split-then-slow-documents/summary.json) |
| B → A | [PREDICTION] | **Fail.** 41/60 successful, slowest 3.41 s, 41 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/06-slow-documents-then-network-split/summary.json) | **Pass.** 60/60 successful, slowest 11.21 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/06-slow-documents-then-network-split/summary.json) |
| A → C | [PREDICTION] | **Fail.** 60/60 successful, slowest 0.42 s, 91 records (31 duplicates). [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/05-network-split-then-duplicate-events/summary.json) | **Pass.** 60/60 successful, slowest 0.42 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/05-network-split-then-duplicate-events/summary.json) |
| C → A | [PREDICTION] | **Fail.** 60/60 successful, slowest 0.42 s, 105 records (45 duplicates). [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/08-duplicate-events-then-network-split/summary.json) | **Pass.** 60/60 successful, slowest 0.42 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/08-duplicate-events-then-network-split/summary.json) |
| B → C | [PREDICTION] | **Fail.** 41/60 successful, slowest 3.41 s, 61 records (20 duplicates). [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/07-slow-documents-then-duplicate-events/summary.json) | **Pass.** 60/60 successful, slowest 11.21 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/07-slow-documents-then-duplicate-events/summary.json) |
| C → B | [PREDICTION] | **Fail.** 45/60 successful, slowest 3.42 s, 75 records (30 duplicates). [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/09-duplicate-events-then-slow-documents/summary.json) | **Pass.** 60/60 successful, slowest 9.47 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/09-duplicate-events-then-slow-documents/summary.json) |
| A → B → C | [PREDICTION] | **Fail.** 45/60 successful, slowest 3.42 s, 56 records (11 duplicates). [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/10-network-split-then-slow-documents-then-duplicate-events/summary.json) | **Pass.** 60/60 successful, slowest 9.47 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/10-network-split-then-slow-documents-then-duplicate-events/summary.json) |
| A → C → B | [PREDICTION] | **Fail.** 53/60 successful, slowest 3.42 s, 77 records (24 duplicates). [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/11-network-split-then-duplicate-events-then-slow-documents/summary.json) | **Pass.** 59/60 successful, slowest 5.11 s, 59 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/11-network-split-then-duplicate-events-then-slow-documents/summary.json) |
| B → A → C | [PREDICTION] | **Fail.** 41/60 successful, slowest 3.41 s, 54 records (13 duplicates). [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/12-slow-documents-then-network-split-then-duplicate-events/summary.json) | **Pass.** 60/60 successful, slowest 11.21 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/12-slow-documents-then-network-split-then-duplicate-events/summary.json) |
| B → C → A | [PREDICTION] | **Fail.** 41/60 successful, slowest 3.41 s, 61 records (20 duplicates). [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/13-slow-documents-then-duplicate-events-then-network-split/summary.json) | **Pass.** 60/60 successful, slowest 11.21 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/13-slow-documents-then-duplicate-events-then-network-split/summary.json) |
| C → A → B | [PREDICTION] | **Fail.** 53/60 successful, slowest 3.42 s, 91 records (38 duplicates). [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/14-duplicate-events-then-network-split-then-slow-documents/summary.json) | **Pass.** 59/60 successful, slowest 5.11 s, 59 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/14-duplicate-events-then-network-split-then-slow-documents/summary.json) |
| C → B → A | [PREDICTION] | **Fail.** 45/60 successful, slowest 3.42 s, 75 records (30 duplicates). [evidence](submission_evidence/use_case_3/matrix-20261216-034329-b7c5ec/15-duplicate-events-then-slow-documents-then-network-split/summary.json) | **Pass.** 60/60 successful, slowest 9.47 s, 60 records. [evidence](submission_evidence/use_case_3/matrix-20261216-034333-005c04/15-duplicate-events-then-slow-documents-then-network-split/summary.json) |

Without protections, 2 of 16 schedules met every requirement. With protections, 16 of 16 did.

> **[WRITE #9]** What explains the pattern? Cover: what B broke and how it was fixed, what C broke and how it was fixed, and why the order of the problems changes the numbers. Compare with your predictions, including anything you got wrong.

## 6. Protection order

My chain, outermost first:

```text
--mitigation deadline --mitigation queue --mitigation retry
--deadline 15s --max-attempts 3 --backoff exponential --jitter on
```

- `deadline` covers the whole request, from arrival to answer.
- `queue` lets 4 requests work at once. The rest wait in line.
- `retry` tries again when the AI worker it was sent to is full.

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

> **[WRITE #10]** Why does the order matter? What does each request keep or give up while it waits to retry? Which limit runs out first in each order: the 3 tries or the 15 seconds?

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

> **[WRITE #11]** Why wasn't the saved reading position enough to recover after the crash? Why did more partitions and consumers help? Why is "delivered" not the same as "processed once"?

## 8. Recommendation and limitations

My final configuration:

```bash
python final_project/distributed_ai_lab.py matrix --use-case 3 --duration 60s --event-use archive --messaging-streaming STREAM --messaging-use events --conflicts OP_CRDT --inbox on --outbox on --mitigation deadline --mitigation queue --mitigation retry --deadline 15s --max-attempts 3 --backoff exponential --jitter on --problems network-split slow-documents duplicate-events
```

Every fixed requirement was **met** in all 16 schedules (section 1).

> **[WRITE #12]** What do you recommend and why? Name at least two weaknesses, and one situation where you would choose differently.

## 9. Individual contribution and sources

> **[WRITE #13]** What you personally did, and any help you had.

Sources:

- [Case 3 description](use_cases/use_case_3.md), [project README](README.md), [lab reference](LAB_REFERENCE.md) and [terminology guide](TERMINOLOGY.md)
- [How the lab compares with real AI services](REAL_AI_SERVICES.md)
- [ADD: the course readings you actually used]

All evidence is in [submission_evidence/use_case_3/](submission_evidence/use_case_3/).
