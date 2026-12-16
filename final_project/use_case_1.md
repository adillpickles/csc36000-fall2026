# Individual report: use case 1 — AI lecture captions

- Student: Almasur Antor
- Group: CSC36000-Fall2026-2
- Course: CSC 36000 Modern Distributed Computing, Fall 2026
- Repository checkout commit: `288d483034b9897e85aae54a9855254b2939a715` (clean instructor source)
- Final exam choice: 100-question multiple-choice quiz
- All reported times are simulated.

## 1. My use case and its required outcomes

Students need a live caption within 350 ms. By 50 s, the service must save and count every generated caption. The handler sends a simulated request to an AI worker, which returns fixed text. The service writes and reads the caption through three storage nodes, commits a separate result in SQLite and sends a completion notice to archive and metrics. A request abandoned before generation produces no completion event. The lab uses no audio and cannot test caption accuracy.

| Acceptance checklist | Verdict for recommended configuration | How checked |
|---|---|---|
| Healthy service requires 60/60 fresh within 350 ms of original arrival | met | Checked each caller’s elapsed time, archive record and count. [Healthy callers](submission_evidence/use_case_1/matrix-20261216-195853-f61790/00-baseline/observations.jsonl) |
| During faults, every submission finishes within 350 ms with a fresh caption or explicit timeout/rejection | met | Every offered ID, including surge traffic. [final matrix](submission_evidence/use_case_1/matrix-20261216-195853-f61790/matrix.json) |
| At least 95% of requests arriving outside worker slowdown receive fresh captions within 350 ms | met | Matched each outcome to the faults active at arrival. Section 5 shows the eligible counts and minimums. |
| Archive and metrics enabled, one archive record per unique generated completion by 50 s | met | Each committed completion ID appeared exactly once in the archive. [Late-event state](submission_evidence/use_case_1/matrix-20261216-195853-f61790/03-late-events/state.sqlite3) |
| Count each event once in its original non-overlapping 5 s event-time window, including late events. Total equals generated completions. | met | Checked each update and the final counts by tenant and window. See section 7. |
| Every submission and required event accounted for at stop | met | Checked pending callers, unresolved publications, per-reader lag and the two application views. |
| Single-fault checks for slow-worker timeouts and out-of-sequence messages | met | [Slow worker](submission_evidence/use_case_1/matrix-20261216-195853-f61790/01-ai-worker-slow/summary.json) · [Delayed messages](submission_evidence/use_case_1/matrix-20261216-195853-f61790/03-late-events/summary.json) |

Section 5 gives verdicts for each schedule. [Case specification](use_cases/use_case_1.md) · [Shared requirements](README.md)

## 2. Storage and coordination decisions

Each of three healthy runs changed one baseline setting. In all four runs, the service acknowledged 60 writes, n1 read matching bytes and every caption had three copies. The maximum response time stayed at 143.669 ms because storage RPCs add no simulated delay. Total RPCs were 1,102 at baseline, 1,102 with quorum, 1,028 with client-aware routing and 1,120 with read-own-writes. [Baseline](submission_evidence/use_case_1/run-20261216-195733-20e942/summary.json) · [Quorum](submission_evidence/use_case_1/run-20261216-195759-3c25eb/summary.json) · [Client-aware](submission_evidence/use_case_1/run-20261216-195800-e667fa/summary.json) · [Read-own-writes](submission_evidence/use_case_1/run-20261216-195801-8edc53/summary.json)

| Topic | Choice, alternative and evidence |
|---|---|
| Partitioning | HASH_MOD distributed the keys across n0 (23), n1 (18) and n2 (19). DIRECTORY allows manual placement but requires maintaining the mapping. |
| Request routing | With FORWARD, the entry node finds the owner. CLIENT_AWARE saved 74 RPCs but requires the caller to know the owner. All three matrices used FORWARD. |
| Leader replication | OWNER uses ordinary owner routing. SINGLE_LEADER could concentrate writes at one node. No leader failure was injected. |
| Replication | STATE copies current values. LOG could retain update history for catch-up. Each key gets one caption, so there is little history to retain. All 60 baseline records had three copies. |
| Write completion | ACK_ONE allows a write to finish after one acknowledgment. It met the tested workload without requiring a majority. ACK_QUORUM offers stronger confirmation. Both copied to peers in healthy runs. Replica failure remains untested. |
| Conflict resolution | APP_RECONCILE is the supplied timestamp-based replacement policy. A set-merging CRDT changes the meaning of caption text. Distinct request keys offered no competing caption updates. |
| Processing guarantees and resume | AT_MOST_ONCE with LOG applies to the one-step Week 6 operation. AT_LEAST_ONCE can retry uncertain steps. These runs establish neither crash recovery nor exactly-once display. |
| Session models | NO_SESSION sufficed for one read per distinct caption key. The instructor’s READ_OWN_WRITES added 18 RPCs with the same 60 matches. This test says little about successive versions of one key. |
| Leader election | With RAFT_STYLE, all three baseline nodes reported n0 as leader. BULLY is an alternative. The selected faults leave storage failover untested. |
| Atomic commit | SINGLE_KEY_ONLY fits one caption per key. TWO_PC and SAGA address two-key updates, which case 1 never runs. SQLite handles the local result and outbox in one transaction. |

Across all 61 runs, every generated result had an acknowledged write and a matching read. [Baseline storage operations](submission_evidence/use_case_1/run-20261216-195733-20e942/events.jsonl) · [Storage options](LAB_REFERENCE.md)

## 3. Messaging and streaming

The handler calls the AI worker directly to avoid broker polling. A retained STREAM lets archive save each completion and metrics count it independently. The broker stores messages and tracks each reader’s position. A QUEUE destination in this lab supports only one activity.

Under surge, both DIRECT and STREAM delivered 240/240 fresh captions. The slowest response took 327.338 ms with DIRECT and 287.338 ms with STREAM. DIRECT held an admission slot while the caller waited for both readers. [STREAM events](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/02-surge/summary.json) · [DIRECT events](submission_evidence/use_case_1/run-20261216-195804-751d40/summary.json)

**Getting requests to the AI worker.** During the same surge, changing STREAM from `events` to `both` made requests wait for broker polling and a free consumer. Peak simultaneous computations fell from four to two. Only 102 of 240 callers received captions, below the required 228. Of the 138 timeouts, 112 never reached a worker and 26 started computation. All callers finished within 350 ms. An expired request is discarded on delivery. [Brokered requests](submission_evidence/use_case_1/run-20261216-195805-a96ad2/observations.jsonl) · [Direct requests](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/02-surge/observations.jsonl)

A broker outage could prevent handoff before any worker retry begins. Duplicate delivery could repeat work without idempotency, and a lost reply could leave a caller uncertain after computation. The surge comparison tested waiting and expiry.

**Normal demand versus surge.** With direct dispatch, workers started and completed all 60 healthy requests. The surge added four requests at each of 45 arrivals. Workers started and completed all 240 requests. Forty-five waited for admission, at most one at a time. Neither run had retries, refusals or timeouts. [Normal demand](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/00-baseline/summary.json) · [Surge](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/02-surge/summary.json)

## 4. My three problems and predictions

| Problem | Effect on captions | Prediction |
|---|---|---|
| A · `ai-worker-slow` · Timeouts | Computation takes eight times as long. | Unprotected captions arrive late. A timeout can release the caller sooner. |
| B · `surge` · Thundering Herds | Five requests arrive together. | With four active slots, the fifth request may wait. |
| C · `late-events` · Time Windows and Out-of-Sequence Events | During the fault, the first publication attempt for every third distinct broker message is delayed eight seconds. | Some notices will reach closed windows and need revision. |

The log records predictions for all 16 schedules before the initial and protected runs. [Original prediction log](submission_evidence/use_case_1/predictions.md) · [Reading terminology](TERMINOLOGY.md)

## 5. Experiments and evidence

Each run used seed 7 and 60 base requests at three per second. Faults began at 5, 10 and 15 s as needed, overlapped until 25 s and ended together. The run stopped at 50 s.

Three AI workers with two slots each could handle a burst of five. With four application workers, the fifth request could wait in a queue that held up to six requests. Extra slots cost resources, and waiting uses part of the 350 ms deadline. The stream used three partitions and two consumers per group. The outbox limit was 200 records. The attempt cap was three, with request retries off.

**Reading the tables.** Completed includes late captions. A timely fresh caption arrives within 350 ms and has a correct archive record and window count by 50 s. Healthy service requires 60/60 fresh captions. During faults, each caller must receive a fresh caption or an explicit timeout or refusal within 350 ms.

The separate 95% minimum is `ceil(0.95 × arrivals outside slowdown)`. Slowdown failures still reduce the overall fresh fraction. The last column checks archive IDs, window assignments and total count. Every run ended with zero pending callers, reader lag and pending outbox records. A lost notice can leave all three at zero.

### Initial configuration, no request middleware

[initial matrix](submission_evidence/use_case_1/matrix-20261216-195737-d89b8c/matrix.json)

| Schedule / evidence | Offered | Completed / timeout / refused | Max ms / late callers | Timely fresh | Service | Eligible fresh / eligible (min) | 95% | Generated / archived / counted | Archive / windows / total |
|---|---:|---:|---:|---:|---|---:|---|---:|---|
|[Healthy](submission_evidence/use_case_1/matrix-20261216-195737-d89b8c/00-baseline/summary.json)|60|60 / 0 / 0|143.669 / 0|60|met|—|—|60 / 60 / 60|met / met / met|
|[A](submission_evidence/use_case_1/matrix-20261216-195737-d89b8c/01-ai-worker-slow/summary.json)|60|60 / 0 / 0|1149.351 / 45|15|**not met**|15/15 (15)|met|60 / 60 / 60|met / met / met|
|[B](submission_evidence/use_case_1/matrix-20261216-195737-d89b8c/02-surge/summary.json)|240|240 / 0 / 0|143.669 / 0|240|met|240/240 (228)|met|240 / 240 / 240|met / met / met|
|[C](submission_evidence/use_case_1/matrix-20261216-195737-d89b8c/03-late-events/summary.json)|60|60 / 0 / 0|143.669 / 0|60|met|60/60 (57)|met|60 / 60 / 60|met / met / met|
|[A→B](submission_evidence/use_case_1/matrix-20261216-195737-d89b8c/04-ai-worker-slow-then-surge/summary.json)|180|84 / 0 / 96|1149.351 / 69|15|**not met**|15/15 (15)|met|84 / 84 / 84|met / met / met|
|[A→C](submission_evidence/use_case_1/matrix-20261216-195737-d89b8c/05-ai-worker-slow-then-late-events/summary.json)|60|60 / 0 / 0|1149.351 / 45|15|**not met**|15/15 (15)|met|60 / 60 / 60|met / met / met|
|[B→A](submission_evidence/use_case_1/matrix-20261216-195737-d89b8c/06-surge-then-ai-worker-slow/summary.json)|240|144 / 0 / 96|1149.351 / 54|90|**not met**|90/90 (86)|met|144 / 144 / 144|met / met / met|
|[B→C](submission_evidence/use_case_1/matrix-20261216-195737-d89b8c/07-surge-then-late-events/summary.json)|240|240 / 0 / 0|143.669 / 0|240|met|240/240 (228)|met|240 / 240 / 240|met / met / met|
|[C→A](submission_evidence/use_case_1/matrix-20261216-195737-d89b8c/08-late-events-then-ai-worker-slow/summary.json)|60|60 / 0 / 0|1149.351 / 30|30|**not met**|30/30 (29)|met|60 / 60 / 60|met / met / met|
|[C→B](submission_evidence/use_case_1/matrix-20261216-195737-d89b8c/09-late-events-then-surge/summary.json)|180|180 / 0 / 0|143.669 / 0|180|met|180/180 (171)|met|180 / 180 / 180|met / met / met|
|[A→B→C](submission_evidence/use_case_1/matrix-20261216-195737-d89b8c/10-ai-worker-slow-then-surge-then-late-events/summary.json)|180|84 / 0 / 96|1149.351 / 69|15|**not met**|15/15 (15)|met|84 / 84 / 84|met / met / met|
|[A→C→B](submission_evidence/use_case_1/matrix-20261216-195737-d89b8c/11-ai-worker-slow-then-late-events-then-surge/summary.json)|120|74 / 0 / 46|1149.351 / 59|15|**not met**|15/15 (15)|met|74 / 74 / 74|met / met / met|
|[B→A→C](submission_evidence/use_case_1/matrix-20261216-195737-d89b8c/12-surge-then-ai-worker-slow-then-late-events/summary.json)|240|144 / 0 / 96|1149.351 / 54|90|**not met**|90/90 (86)|met|144 / 144 / 144|met / met / met|
|[B→C→A](submission_evidence/use_case_1/matrix-20261216-195737-d89b8c/13-surge-then-late-events-then-ai-worker-slow/summary.json)|240|195 / 0 / 45|1077.534 / 30|165|**not met**|165/165 (157)|met|195 / 195 / 195|met / met / met|
|[C→A→B](submission_evidence/use_case_1/matrix-20261216-195737-d89b8c/14-late-events-then-ai-worker-slow-then-surge/summary.json)|120|74 / 0 / 46|1149.351 / 44|30|**not met**|30/30 (29)|met|74 / 74 / 74|met / met / met|
|[C→B→A](submission_evidence/use_case_1/matrix-20261216-195737-d89b8c/15-late-events-then-surge-then-ai-worker-slow/summary.json)|180|135 / 0 / 45|1077.534 / 30|105|**not met**|105/105 (100)|met|135 / 135 / 135|met / met / met|

### Protected and confirmation matrices

The protected (outbox off) and confirmation (outbox on) runs matched in every column shown. [protected matrix](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/matrix.json) · [final matrix](submission_evidence/use_case_1/matrix-20261216-195853-f61790/matrix.json)

| Schedule / evidence | Offered | Completed / timeout / refused | Max ms / late callers | Timely fresh | Service | Eligible fresh / eligible (min) | 95% | Generated / archived / counted | Archive / windows / total |
|---|---:|---:|---:|---:|---|---:|---|---:|---|
|Healthy · [off](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/00-baseline/summary.json) / [on](submission_evidence/use_case_1/matrix-20261216-195853-f61790/00-baseline/summary.json)|60|60 / 0 / 0|143.669 / 0|60|met|—|—|60 / 60 / 60|met / met / met|
|A · [off](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/01-ai-worker-slow/summary.json) / [on](submission_evidence/use_case_1/matrix-20261216-195853-f61790/01-ai-worker-slow/summary.json)|60|15 / 45 / 0|200.000 / 0|15|met|15/15 (15)|met|15 / 15 / 15|met / met / met|
|B · [off](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/02-surge/summary.json) / [on](submission_evidence/use_case_1/matrix-20261216-195853-f61790/02-surge/summary.json)|240|240 / 0 / 0|287.338 / 0|240|met|240/240 (228)|met|240 / 240 / 240|met / met / met|
|C · [off](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/03-late-events/summary.json) / [on](submission_evidence/use_case_1/matrix-20261216-195853-f61790/03-late-events/summary.json)|60|60 / 0 / 0|143.669 / 0|60|met|60/60 (57)|met|60 / 60 / 60|met / met / met|
|A→B · [off](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/04-ai-worker-slow-then-surge/summary.json) / [on](submission_evidence/use_case_1/matrix-20261216-195853-f61790/04-ai-worker-slow-then-surge/summary.json)|180|15 / 165 / 0|350.000 / 0|15|met|15/15 (15)|met|15 / 15 / 15|met / met / met|
|A→C · [off](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/05-ai-worker-slow-then-late-events/summary.json) / [on](submission_evidence/use_case_1/matrix-20261216-195853-f61790/05-ai-worker-slow-then-late-events/summary.json)|60|15 / 45 / 0|200.000 / 0|15|met|15/15 (15)|met|15 / 15 / 15|met / met / met|
|B→A · [off](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/06-surge-then-ai-worker-slow/summary.json) / [on](submission_evidence/use_case_1/matrix-20261216-195853-f61790/06-surge-then-ai-worker-slow/summary.json)|240|90 / 150 / 0|350.000 / 0|90|met|90/90 (86)|met|90 / 90 / 90|met / met / met|
|B→C · [off](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/07-surge-then-late-events/summary.json) / [on](submission_evidence/use_case_1/matrix-20261216-195853-f61790/07-surge-then-late-events/summary.json)|240|240 / 0 / 0|287.338 / 0|240|met|240/240 (228)|met|240 / 240 / 240|met / met / met|
|C→A · [off](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/08-late-events-then-ai-worker-slow/summary.json) / [on](submission_evidence/use_case_1/matrix-20261216-195853-f61790/08-late-events-then-ai-worker-slow/summary.json)|60|30 / 30 / 0|200.000 / 0|30|met|30/30 (29)|met|30 / 30 / 30|met / met / met|
|C→B · [off](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/09-late-events-then-surge/summary.json) / [on](submission_evidence/use_case_1/matrix-20261216-195853-f61790/09-late-events-then-surge/summary.json)|180|180 / 0 / 0|287.338 / 0|180|met|180/180 (171)|met|180 / 180 / 180|met / met / met|
|A→B→C · [off](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/10-ai-worker-slow-then-surge-then-late-events/summary.json) / [on](submission_evidence/use_case_1/matrix-20261216-195853-f61790/10-ai-worker-slow-then-surge-then-late-events/summary.json)|180|15 / 165 / 0|350.000 / 0|15|met|15/15 (15)|met|15 / 15 / 15|met / met / met|
|A→C→B · [off](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/11-ai-worker-slow-then-late-events-then-surge/summary.json) / [on](submission_evidence/use_case_1/matrix-20261216-195853-f61790/11-ai-worker-slow-then-late-events-then-surge/summary.json)|120|15 / 105 / 0|350.000 / 0|15|met|15/15 (15)|met|15 / 15 / 15|met / met / met|
|B→A→C · [off](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/12-surge-then-ai-worker-slow-then-late-events/summary.json) / [on](submission_evidence/use_case_1/matrix-20261216-195853-f61790/12-surge-then-ai-worker-slow-then-late-events/summary.json)|240|90 / 150 / 0|350.000 / 0|90|met|90/90 (86)|met|90 / 90 / 90|met / met / met|
|B→C→A · [off](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/13-surge-then-late-events-then-ai-worker-slow/summary.json) / [on](submission_evidence/use_case_1/matrix-20261216-195853-f61790/13-surge-then-late-events-then-ai-worker-slow/summary.json)|240|165 / 75 / 0|350.000 / 0|165|met|165/165 (157)|met|165 / 165 / 165|met / met / met|
|C→A→B · [off](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/14-late-events-then-ai-worker-slow-then-surge/summary.json) / [on](submission_evidence/use_case_1/matrix-20261216-195853-f61790/14-late-events-then-ai-worker-slow-then-surge/summary.json)|120|30 / 90 / 0|350.000 / 0|30|met|30/30 (29)|met|30 / 30 / 30|met / met / met|
|C→B→A · [off](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/15-late-events-then-surge-then-ai-worker-slow/summary.json) / [on](submission_evidence/use_case_1/matrix-20261216-195853-f61790/15-late-events-then-surge-then-ai-worker-slow/summary.json)|180|105 / 75 / 0|350.000 / 0|105|met|105/105 (100)|met|105 / 105 / 105|met / met / met|

The initial configuration passed 5/16 schedules. All 11 with A missed the deadline. In A→B, slow work occupied the selected workers’ slots, causing 96 refusals. Of 84 completed captions, 69 arrived late. Both protected matrices passed 16/16. With B→A, the early surge put 90 arrivals before slowdown. With A→B, only 15 arrived before slowdown. [Initial A](submission_evidence/use_case_1/matrix-20261216-195737-d89b8c/01-ai-worker-slow/observations.jsonl) · [Protected A](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/01-ai-worker-slow/observations.jsonl) · [B then A](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/06-surge-then-ai-worker-slow/summary.json) · [A then B](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/04-ai-worker-slow-then-surge/summary.json)

### Standalone runs and controls

| Schedule / evidence | Offered | Completed / timeout / refused | Max ms / late callers | Timely fresh | Service | Eligible fresh / eligible (min) | 95% | Generated / archived / counted | Archive / windows / total |
|---|---:|---:|---:|---:|---|---:|---|---:|---|
|[Standalone baseline](submission_evidence/use_case_1/run-20261216-195733-20e942/summary.json)|60|60 / 0 / 0|143.669 / 0|60|met|—|—|60 / 60 / 60|met / met / met|
|[Quorum](submission_evidence/use_case_1/run-20261216-195759-3c25eb/summary.json)|60|60 / 0 / 0|143.669 / 0|60|met|—|—|60 / 60 / 60|met / met / met|
|[Client-aware](submission_evidence/use_case_1/run-20261216-195800-e667fa/summary.json)|60|60 / 0 / 0|143.669 / 0|60|met|—|—|60 / 60 / 60|met / met / met|
|[Own writes](submission_evidence/use_case_1/run-20261216-195801-8edc53/summary.json)|60|60 / 0 / 0|143.669 / 0|60|met|—|—|60 / 60 / 60|met / met / met|
|[DIRECT events · B](submission_evidence/use_case_1/run-20261216-195804-751d40/summary.json)|240|240 / 0 / 0|327.338 / 0|240|met|240/240 (228)|met|240 / 240 / 240|met / met / met|
|[Brokered work · B](submission_evidence/use_case_1/run-20261216-195805-a96ad2/summary.json)|240|102 / 138 / 0|350.000 / 0|102|met|102/240 (228)|**not met**|102 / 102 / 102|met / met / met|
|[Changed order · BA](submission_evidence/use_case_1/run-20261216-195801-f3c2ee/summary.json)|240|76 / 164 / 0|200.000 / 0|76|met|76/90 (86)|**not met**|76 / 76 / 76|met / met / met|
|[Changed order · BAC](submission_evidence/use_case_1/run-20261216-195802-7682ca/summary.json)|240|76 / 164 / 0|200.000 / 0|76|met|76/90 (86)|**not met**|76 / 76 / 76|met / met / met|
|[Changed order · CBA](submission_evidence/use_case_1/run-20261216-195803-03c4d1/summary.json)|180|92 / 88 / 0|200.000 / 0|92|met|92/105 (100)|**not met**|92 / 92 / 92|met / met / met|
|[Append time · C](submission_evidence/use_case_1/run-20261216-195806-0be011/summary.json)|60|60 / 0 / 0|143.669 / 0|45|**not met**|45/60 (57)|**not met**|60 / 60 / 60|met / **not met** / met|
|[Drop late · C](submission_evidence/use_case_1/run-20261216-195806-a6bbc0/summary.json)|60|60 / 0 / 0|143.669 / 0|50|**not met**|50/60 (57)|**not met**|60 / 60 / 50|met / **not met** / **not met**|
|[Outage / outbox off](submission_evidence/use_case_1/run-20261216-195821-9ba0d3/summary.json)|60|60 / 0 / 0|143.669 / 0|15|**not met**|15/60 (57)|**not met**|60 / 15 / 15|**not met** / **not met** / **not met**|
|[Outage / outbox on](submission_evidence/use_case_1/run-20261216-195822-2b844d/summary.json)|60|60 / 0 / 0|143.669 / 0|60|met|60/60 (57)|met|60 / 60 / 60|met / met / met|

With append time, dropped late events or an outage without an outbox, all 60 callers received text on time. Missing or misplaced records reduced the fresh counts. Brokered requests and the changed protection order lost captions to timeouts.

## 6. Protection order

In `deadline → queue → attempt-timeout`, the 350 ms deadline includes admission waiting. The 200 ms timer starts after admission. The simulator scales a 120 ms base time by 0.8 to 1.2. Computation takes 96 to 144 ms normally and 768 to 1,152 ms during slowdown. A 200 ms attempt budget covers normal computation and cuts off slow work early. [Case timing](lab/catalog.py) · [Worker timing](lab/engine.py)

In `deadline → attempt-timeout → queue`, waiting uses part of the 200 ms budget. Both chains cancel remote work on timeout. With retries off, neither holds a slot during retry delays.

| Fault order | Original vs changed evidence | Eligible fresh, original → changed | Worker starts | Submissions queued | Remote cancellations | Max caller ms |
|---|---|---:|---:|---:|---:|---:|
|B→A|[Original](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/06-surge-then-ai-worker-slow/summary.json) · [Changed](submission_evidence/use_case_1/run-20261216-195801-f3c2ee/summary.json)|90/90 → 76/90|240 → 210|74 → 45|150 → 134|350 → 200|
|B→A→C|[Original](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/12-surge-then-ai-worker-slow-then-late-events/summary.json) · [Changed](submission_evidence/use_case_1/run-20261216-195802-7682ca/summary.json)|90/90 → 76/90|240 → 210|74 → 45|150 → 134|350 → 200|
|C→B→A|[Original](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/15-late-events-then-surge-then-ai-worker-slow/summary.json) · [Changed](submission_evidence/use_case_1/run-20261216-195803-03c4d1/summary.json)|105/105 → 92/105|180 → 165|44 → 30|75 → 73|350 → 200|

In B→A, starting the attempt timer earlier cut the maximum response from 350 to 200 ms but cost 14 eligible captions. Only 76 reached callers, below the required 86. With the original order, waiting more than 150 ms leaves less than 200 ms for computation, so the overall deadline can expire first.

## 7. Recovery and streaming investigation

**Timeouts.** With only the slow-worker fault, 45 unprotected captions arrived late. The slowest took 1,149.351 ms. The protected service timed out those 45 callers and cancelled their computations. Its slowest response took 200 ms. Both readers processed all 15 completions. Fresh captions reached 15/15 eligible callers (100%) but only 25% of all 60 callers. [Timeout single](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/01-ai-worker-slow/summary.json) · [Unprotected slow dependency](submission_evidence/use_case_1/matrix-20261216-195737-d89b8c/01-ai-worker-slow/summary.json)

**Time windows and out-of-sequence events.** Fifteen delayed notices crossed a window boundary. Ten reached a closed window. The metrics reader uses the greatest timestamp seen as its watermark. It can revise a closed window until the watermark reaches the window end plus 15 s. This covered the 8 s delay and kept all 60 events in their original windows.

For example, `case-1-0017-0:completed` occurred at 5.799009 s and was appended at 13.799009 s. Event time credited alpha’s `[5, 10)` window. Append time credited `[10, 15)` and misplaced 15 events overall, even though the total was 60. Dropping late events skipped this event and nine others, leaving 50 counts. [Occurrence-time state](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/03-late-events/state.sqlite3) · [Append-time state](submission_evidence/use_case_1/run-20261216-195806-0be011/state.sqlite3) · [Drop-policy state](submission_evidence/use_case_1/run-20261216-195806-a6bbc0/state.sqlite3)

**Broker recovery.** During the 5–25 s broker outage, all 60 callers received captions on time. Without an outbox, 45 notices went unpublished, leaving only 15 archived and counted. With an outbox, pending notices peaked at 45 and drained by 50 s. All 60 IDs and window counts matched. The outbox stores each pending notice in the same local transaction as its result, using space until the broker accepts it. Inbox deduplication stayed off because the selected faults do not inject duplicates. [Unbuffered outage](submission_evidence/use_case_1/run-20261216-195821-9ba0d3/summary.json) · [Outbox outage](submission_evidence/use_case_1/run-20261216-195822-2b844d/summary.json) · [final matrix](submission_evidence/use_case_1/matrix-20261216-195853-f61790/matrix.json)

**Evidence checks.** Each submission ID linked the faults active at arrival to the caller’s final outcome. Each committed SQLite result required one matching archive record. For metrics, the checks matched each processed event to its watermark and window update in the SQLite changelog, then compared the tenant, interval and final counts with the expected event-time windows. [Reader events](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/03-late-events/events.jsonl) · [Caller observations](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/03-late-events/observations.jsonl) · [Application database](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/03-late-events/state.sqlite3)

The outage shows temporal decoupling. Live delivery finished while archive and metrics still had work to do. [Study guide and outline terminology](TERMINOLOGY.md) · [Messaging and resilience reference](LAB_REFERENCE.md)

## 8. Recommendation and limitations

Use direct requests and a STREAM with separate archive and metrics readers. Keep the attempt timeout after admission and use five-second event-time windows with revision and 15 s allowed lateness. Enable the outbox. In the separate outage test, it recovered all 45 notices that went unpublished without it. This configuration met all case requirements in 16/16 confirmation schedules. [final matrix](submission_evidence/use_case_1/matrix-20261216-195853-f61790/matrix.json) · [Outage recovery](submission_evidence/use_case_1/run-20261216-195822-2b844d/summary.json)

Run the recommended matrix from the instructor repository root with the environment in section 9 active.

```bash
python final_project/distributed_ai_lab.py matrix \
  --use-case 1 --requests 60 --rate 3 --duration 50s --recover-at 25s \
  --workers 4 --runners 3 --runner-capacity 2 --queue-limit 6 --partitions 3 \
  --consumers 2 --event-use archive --event-use metrics --window-size 5s \
  --window-advance 5s --allowed-lateness 15s --messaging-streaming STREAM \
  --messaging-use events --time-basis event --late-policy revise \
  --problems ai-worker-slow surge late-events --fault-spacing 5s \
  --deadline 350ms --attempt-timeout 200ms --cancel-remote on --mitigation deadline \
  --mitigation queue --mitigation attempt-timeout --outbox on
```

A timeout still leaves a student without a caption. When slowdown preceded the surge, the service delivered 15 of 180 captions and timed out 165. All base requests arrived before recovery at 25 s, so the runs tested background catch-up. Demand after recovery, duplicate delivery and crashes remain untested. Longer buffering might preserve more speech for an offline transcript. A real deployment would need measurements of inference and network delays and tests of broker storage and failover. [A then B](submission_evidence/use_case_1/matrix-20261216-195853-f61790/04-ai-worker-slow-then-surge/summary.json) · [Simulation scope](REAL_AI_SERVICES.md)

## 9. Individual contribution and sources

Almasur Antor chose the case and quiz and supplied an AI-assisted experiment plan. Codex recorded predictions, set up and ran the experiments, analyzed the results, recommended the configuration and wrote and edited the report. [Individual-work instructions](README.md) · [Exam requirements](FINAL_EXAM.md)

**Sources.** The instructor’s terminology guide connects the resilience concepts to *StudyGuide-TopicsInResilience.pdf* and *ResilienceStudyGuideOverview.pdf*, and the messaging concepts to *Week_07_Messaging_Streaming_and_Event_Driven_Systems_Outline.docx*. [Reading map](TERMINOLOGY.md) · [Simulator engine](lab/engine.py) · [Week 6 adapter](lab/week06_worker.py) · [Reader and window implementation](../week06/messaging_streaming.py)

### Reproducing every comparison

The runs used the instructor checkout listed above, CPython 3.12.16, grpcio 1.85.1, protobuf 7.35.1, typing_extensions 4.16.0 and opentelemetry-sdk 1.45.3. Set up the environment from the repository root.

```bash
python3.12 -m venv .venv-ai-lab
source .venv-ai-lab/bin/activate
python -m pip install -r final_project/requirements.txt -r week06/grader/requirements.txt
```

These 16 Bash commands cover all 61 runs. Each run’s `config.json` records the exact command, settings and fault schedule.

```bash
lab=(python final_project/distributed_ai_lab.py)
common=(--use-case 1 --requests 60 --rate 3 --duration 50s --recover-at 25s --workers 4 --runners 3 --runner-capacity 2 --queue-limit 6 --partitions 3 --consumers 2 --event-use archive --event-use metrics --window-size 5s --window-advance 5s --allowed-lateness 15s)
stream=(--messaging-streaming STREAM --messaging-use events)
events=(--time-basis event --late-policy revise)
timers=(--deadline 350ms --attempt-timeout 200ms --cancel-remote on)
chain=(--mitigation deadline --mitigation queue --mitigation attempt-timeout)
changed=(--mitigation deadline --mitigation attempt-timeout --mitigation queue)
problems=(--problems ai-worker-slow surge late-events --fault-spacing 5s)

"${lab[@]}" run "${common[@]}" "${stream[@]}" "${events[@]}"
"${lab[@]}" matrix "${common[@]}" "${stream[@]}" "${events[@]}" "${problems[@]}"
"${lab[@]}" matrix "${common[@]}" "${stream[@]}" "${events[@]}" "${problems[@]}" "${timers[@]}" "${chain[@]}"
"${lab[@]}" run "${common[@]}" "${stream[@]}" "${events[@]}" --write-completion ACK_QUORUM
"${lab[@]}" run "${common[@]}" "${stream[@]}" "${events[@]}" --request-routing CLIENT_AWARE
"${lab[@]}" run "${common[@]}" "${stream[@]}" "${events[@]}" --session-models READ_OWN_WRITES
"${lab[@]}" run "${common[@]}" "${stream[@]}" "${events[@]}" "${timers[@]}" "${changed[@]}" --fault surge@5s --fault ai-worker-slow@10s
"${lab[@]}" run "${common[@]}" "${stream[@]}" "${events[@]}" "${timers[@]}" "${changed[@]}" --fault surge@5s --fault ai-worker-slow@10s --fault late-events@15s
"${lab[@]}" run "${common[@]}" "${stream[@]}" "${events[@]}" "${timers[@]}" "${changed[@]}" --fault late-events@5s --fault surge@10s --fault ai-worker-slow@15s
"${lab[@]}" run "${common[@]}" --messaging-streaming DIRECT --messaging-use events "${events[@]}" "${timers[@]}" "${chain[@]}" --fault surge@5s
"${lab[@]}" run "${common[@]}" --messaging-streaming STREAM --messaging-use both "${events[@]}" "${timers[@]}" "${chain[@]}" --fault surge@5s
"${lab[@]}" run "${common[@]}" "${stream[@]}" --time-basis append --late-policy revise "${timers[@]}" "${chain[@]}" --fault late-events@5s
"${lab[@]}" run "${common[@]}" "${stream[@]}" --time-basis event --late-policy drop "${timers[@]}" "${chain[@]}" --fault late-events@5s
"${lab[@]}" run "${common[@]}" "${stream[@]}" "${events[@]}" "${timers[@]}" "${chain[@]}" --fault broker-outage@5s --outbox off
"${lab[@]}" run "${common[@]}" "${stream[@]}" "${events[@]}" "${timers[@]}" "${chain[@]}" --fault broker-outage@5s --outbox on
"${lab[@]}" matrix "${common[@]}" "${stream[@]}" "${events[@]}" "${problems[@]}" "${timers[@]}" "${chain[@]}" --outbox on
```
