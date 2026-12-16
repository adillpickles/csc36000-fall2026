# Individual report: use case 1 — AI lecture captions

- Student: Almasur Antor
- Group: CSC36000-Fall2026-2
- Course: CSC 36000 Modern Distributed Computing, Fall 2026
- Repository checkout commit: `288d483034b9897e85aae54a9855254b2939a715` (clean instructor source)
- Final exam choice: 100-question multiple-choice quiz
- All reported times are simulated.

## 1. My use case and its required outcomes

A student needs a live caption within 350 ms of submitting a request. By the end of the 50 s run, the service must have saved and counted every generated caption. The handler sends a placeholder request to a worker, which returns a fixed caption. The service writes and reads a record across three storage nodes, commits the result in SQLite, and sends a completion notice to the archive and metrics readers. A request abandoned before generation creates no completion event. The lab uses no audio.

| Acceptance checklist | Verdict for recommended configuration | How checked |
|---|---|---|
| Healthy: 60/60 fresh within 350 ms of original arrival | met | All observations, individual elapsed times and reconciled effects. [Healthy callers](submission_evidence/use_case_1/matrix-20261216-195853-f61790/00-baseline/observations.jsonl) |
| Every failure submission finishes in 350 ms with fresh caption or explicit timeout/rejection | met | Every offered ID, including surge traffic. [final matrix](submission_evidence/use_case_1/matrix-20261216-195853-f61790/matrix.json) |
| ≥95% timely fresh among arrivals outside worker slowdown | met | Joined arrival fault state to each outcome. Section 5 gives numerators, denominators and minimum counts. |
| Both activities enabled; one archive record per unique generated completion by 50 s | met | Exact ID multiplicities against committed application results. [Late-event state](submission_evidence/use_case_1/matrix-20261216-195853-f61790/03-late-events/state.sqlite3) |
| Count once in original non-overlapping 5 s event-time window, including late events; total equals generation | met | Compared each metrics change and the full tenant/window map with original occurrence times. See section 7. |
| Every submission and required event accounted for at stop | met | Checked pending callers, unresolved publications, per-reader lag and the two application views. |
| Essential single-fault checks: slow-worker timeouts and out-of-sequence messages | met | [Slow worker](submission_evidence/use_case_1/matrix-20261216-195853-f61790/01-ai-worker-slow/summary.json) · [Delayed messages](submission_evidence/use_case_1/matrix-20261216-195853-f61790/03-late-events/summary.json) |

Section 5 gives verdicts for each schedule. [Case specification](use_cases/use_case_1.md) · [Shared requirements](README.md)

## 2. Storage and coordination decisions

Each probe changed one storage setting from the healthy baseline. In all four runs, all 60 writes were acknowledged, n1 read matching bytes, and every caption had three copies. The maximum response time stayed at 143.669 ms because the adapter assigns no simulated latency to storage RPCs. Total RPCs were 1,102 at baseline, 1,102 with quorum, 1,028 with client-aware routing and 1,120 with read-own-writes. [Baseline](submission_evidence/use_case_1/run-20261216-195733-20e942/summary.json) · [Quorum](submission_evidence/use_case_1/run-20261216-195759-3c25eb/summary.json) · [Client-aware](submission_evidence/use_case_1/run-20261216-195800-e667fa/summary.json) · [Read-own-writes](submission_evidence/use_case_1/run-20261216-195801-8edc53/summary.json)

| Topic | Choice, alternative and evidence |
|---|---|
| Partitioning | HASH_MOD distributes caption keys. Baseline projection owners were n0 for 23, n1 for 18 and n2 for 19. DIRECTORY could pin selected keys but adds placement administration. |
| Request routing | FORWARD lets the entry node find the owner. CLIENT_AWARE used 74 fewer total RPCs and requires the caller to know placement. All three matrices used FORWARD. |
| Leader replication | OWNER uses ordinary owner routing. SINGLE_LEADER could concentrate writes at one node. No leader failure was injected. |
| Replication | STATE copies current values. LOG could retain update history for catch-up. Per-request keys receive one caption, and all 60 baseline projections found three copies. |
| Write completion | ACK_ONE permits success with one acknowledgment. ACK_QUORUM would require a majority. Both attempted copying in the healthy cluster. These healthy runs leave replica failure untested. |
| Conflict resolution | APP_RECONCILE is the supplied timestamp-based replacement policy. A set-merging CRDT changes the meaning of caption text. Distinct request keys offered no competing caption updates. |
| Processing guarantees and resume | AT_MOST_ONCE with LOG applies to the one-step Week 6 operation. AT_LEAST_ONCE can retry uncertain steps. These runs did not establish how a crashed writer resumes or exactly-once display at a viewer. |
| Session models | NO_SESSION used ordinary reads. READ_OWN_WRITES added 18 total RPCs with the same 60 matching projections. The simulator loads the instructor implementation. A byte match on a distinct key gives limited evidence about repeated versions in a session. |
| Leader election | With RAFT_STYLE, all three baseline nodes reported n0 as leader. BULLY is an alternative. The caption faults affect workers, demand and messaging; they did not test storage failover. |
| Atomic commit | SINGLE_KEY_ONLY fits the individual caption record. TWO_PC or SAGA would address coordinated updates to two records. Case 1 never invokes that exercise. Local result/outbox atomicity is a separate SQLite operation. |

Across all 61 runs, every generated result had an acknowledged write and a matching read. [Baseline storage operations](submission_evidence/use_case_1/run-20261216-195733-20e942/events.jsonl) · [Storage options](LAB_REFERENCE.md)

## 3. Messaging and streaming

Direct requests keep broker waiting off the live path. A retained STREAM lets archive and metrics consume the same completion at their own pace. A QUEUE distributes each result to one activity. Independent readers cost storage for retained messages and coordination of their positions.

During a surge, DIRECT and STREAM completion handling both delivered 240/240 fresh captions. The slowest caller waited 327.338 ms with DIRECT and 287.338 ms with STREAM. With DIRECT, the caller waited for the readers, holding an admission slot longer. [STREAM events](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/02-surge/summary.json) · [DIRECT events](submission_evidence/use_case_1/run-20261216-195804-751d40/summary.json)

**Getting requests to the AI worker.** Changing STREAM from `events` to `both` put requests behind broker polling and partition consumers. Only 102 of 240 received captions. Of the 138 timeouts, 112 never reached computation and 26 started at a worker. Peak active computation fell from four to two. All callers finished within 350 ms, but the brokered path missed the 228-caption minimum. A failed handoff can keep work from reaching a worker. A duplicate can repeat work without idempotency. An expired job is discarded on later delivery. A lost worker reply could leave a caller uncertain even after computation. This surge probe exercised waiting and expiry. [Brokered requests](submission_evidence/use_case_1/run-20261216-195805-a96ad2/observations.jsonl) · [Direct requests](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/02-surge/observations.jsonl)

**Normal demand versus surge.** Direct dispatch started and completed all 60 healthy submissions. The surge added four submissions at each of 45 arrivals, raising demand to 240. All 240 started and completed. Forty-five waited for admission, with at most one waiting at a time. Neither run had retries, refusals or timeouts. [Normal demand](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/00-baseline/summary.json) · [Surge](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/02-surge/summary.json)

## 4. My three problems and predictions

A is `ai-worker-slow` (**Timeouts**). Computation takes eight times as long. B is `surge` (**Five ways to handle too much work / Thundering Herds**). Five simultaneous requests can contend for worker slots. C is `late-events` (**Time Windows; Out-of-Sequence Events**). The first publication attempt for every third distinct broker message during the fault is delayed eight seconds. The occurrence time stays attached to the completion.

The prediction was that A would produce late unprotected successes, B could make the fifth simultaneous request wait, and C would require readers to revise earlier windows. The log records predictions for each order before its matrix ran. [Original prediction log](submission_evidence/use_case_1/predictions.md) · [Reading terminology](TERMINOLOGY.md)

## 5. Experiments and evidence

Every run offered 60 base requests at three per second with seed 7. Faults started at 5, 10 and 15 s in schedule order, overlapped until 25 s, and were removed together. Observation ended at 50 s. The allocation was three AI workers with two computation slots each, four application workers, six waiting places, three partitions and two consumers per group. The pending outbox limit was 200 and the attempt cap was three. No retry middleware was selected. Extra slots cost capacity, and a longer queue spends the caller’s deadline.

**Reading the tables.** Completed includes late captions. Fresh counts only timely captions with the required data effects. On healthy rows, service requires 60/60 fresh. On fault rows, every caller must receive a fresh caption or an explicit timeout or refusal within 350 ms. The 95% check covers arrivals outside slowdown. The three data verdicts check archive identities, original windows and the total count, respectively. All runs ended with zero pending callers, reader lag and pending outbox records.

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

The outbox-off and outbox-on runs had identical values for every column shown. Each row links both runs. [protected matrix](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/matrix.json) · [final matrix](submission_evidence/use_case_1/matrix-20261216-195853-f61790/matrix.json)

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

Every initial schedule containing A missed the live deadline (11 of 16). The other five passed. The protected and confirmation matrices each passed all 16. In the protected runs, starting B before A allowed 90 healthy-worker arrivals, compared with 15 when A started first. [Initial A](submission_evidence/use_case_1/matrix-20261216-195737-d89b8c/01-ai-worker-slow/observations.jsonl) · [Protected A](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/01-ai-worker-slow/observations.jsonl) · [B then A](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/06-surge-then-ai-worker-slow/summary.json) · [A then B](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/04-ai-worker-slow-then-surge/summary.json)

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

In the append-time, drop and unbuffered-outage controls, all 60 callers received caption text on time. Missing or misplaced data effects reduced the fresh counts. Brokered requests and the changed mitigation order instead lost useful work to timeouts.

## 6. Protection order

With `deadline → queue → attempt-timeout`, the 350 ms deadline starts at submission. The queue admits four active requests. Each admitted request then gets up to 200 ms at the worker. Moving the 200 ms timer outside the queue makes waiting consume that budget. Both chains cancel remote work. Neither retries.

| Fault order | Original vs changed evidence | Eligible fresh, original → changed | Worker starts | Submissions queued | Remote cancellations | Max caller ms |
|---|---|---:|---:|---:|---:|---:|
|B→A|[Original](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/06-surge-then-ai-worker-slow/summary.json) · [Changed](submission_evidence/use_case_1/run-20261216-195801-f3c2ee/summary.json)|90/90 → 76/90|240 → 210|74 → 45|150 → 134|350 → 200|
|B→A→C|[Original](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/12-surge-then-ai-worker-slow-then-late-events/summary.json) · [Changed](submission_evidence/use_case_1/run-20261216-195802-7682ca/summary.json)|90/90 → 76/90|240 → 210|74 → 45|150 → 134|350 → 200|
|C→B→A|[Original](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/15-late-events-then-surge-then-ai-worker-slow/summary.json) · [Changed](submission_evidence/use_case_1/run-20261216-195803-03c4d1/summary.json)|105/105 → 92/105|180 → 165|44 → 30|75 → 73|350 → 200|

In B→A, the shorter wait cut the worst response time from 350 to 200 ms but reduced eligible fresh captions from 90 to 76, below the minimum of 86. In the original chain, the overall deadline can expire first for a caller that has already spent more than 150 ms waiting.

## 7. Recovery and streaming investigation

**Timeouts.** In the slow-worker single, the unprotected service returned 45 late captions and took up to 1,149.351 ms. The protected service timed out those 45 callers, cancelled their computations and delivered 15/15 eligible captions. Its slowest response took 200 ms, and both readers accounted for all 15 completions. That is 100% fresh among eligible callers and 25% across all 60. [Timeout single](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/01-ai-worker-slow/summary.json) · [Unprotected slow dependency](submission_evidence/use_case_1/matrix-20261216-195737-d89b8c/01-ai-worker-slow/summary.json)

**Time windows and out-of-sequence events.** Fifteen delayed notices crossed a window boundary; ten reached a window that had already closed. The protected reader placed all 60 correctly. For example, `case-1-0017-0:completed` occurred at 5.799009 s and was appended at 13.799009 s. Event time with revision credited alpha’s [5, 10) window. Append time credited [10, 15), misplacing 15 events even though the total was 60. The drop policy skipped this event and nine others, leaving 50 counts. [Occurrence-time state](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/03-late-events/state.sqlite3) · [Append-time state](submission_evidence/use_case_1/run-20261216-195806-0be011/state.sqlite3) · [Drop-policy state](submission_evidence/use_case_1/run-20261216-195806-a6bbc0/state.sqlite3)

**Broker recovery.** During the 5–25 s broker outage, all 60 callers received captions on time. Without an outbox, 45 notices went unpublished, leaving only 15 archived and counted. With an outbox, pending notices peaked at 45 and drained by 50 s. All 60 IDs and window counts reconciled. The outbox saves publication intent in the same local transaction as the result. It costs storage until the broker accepts the notice. This result prompted the outbox-on confirmation matrix. Inbox deduplication stayed off; none of the selected faults injects duplicates. [Unbuffered outage](submission_evidence/use_case_1/run-20261216-195821-9ba0d3/summary.json) · [Outbox outage](submission_evidence/use_case_1/run-20261216-195822-2b844d/summary.json) · [final matrix](submission_evidence/use_case_1/matrix-20261216-195853-f61790/matrix.json)

**Evidence checks.** Each submission was matched to its arrival fault state and terminal outcome. Each committed SQLite result supplied an expected completion ID. Archive IDs had to match that set once each. For metrics, each reader event was matched in processing order to its watermark and window update in the SQLite changelog. The credited tenant and five-second interval had to match the original occurrence time. Final window totals were also checked. This exposed wrong-window updates that a matching grand total would hide. [Reader events](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/03-late-events/events.jsonl) · [Caller observations](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/03-late-events/observations.jsonl) · [Application database](submission_evidence/use_case_1/matrix-20261216-195748-b7cb57/03-late-events/state.sqlite3)

The stream illustrates temporal decoupling: live delivery can finish while the archive and metrics readers still have work. [Study guide and outline terminology](TERMINOLOGY.md) · [Messaging and resilience reference](LAB_REFERENCE.md)

## 8. Recommendation and limitations

Use direct request dispatch and STREAM completion notices with an outbox. Give archive and metrics independent readers. Keep five-second event-time windows, revision and a 15 s late allowance. Use the 350 ms overall deadline, four active application slots, six waiting places and a 200 ms attempt timeout after admission. This configuration passed all 16 confirmation schedules and recovered the 45 buffered notices in the outage probe. [final matrix](submission_evidence/use_case_1/matrix-20261216-195853-f61790/matrix.json) · [Outage recovery](submission_evidence/use_case_1/run-20261216-195822-2b844d/summary.json)

Run from the instructor checkout, using the isolated interpreter. This command reproduces the recommended matrix.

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

A timely timeout still leaves a student without the next caption. With slowdown before surge, the recommended configuration delivered 15 of 180 captions and timed out 165. All base arrivals ended before 25 s, so this workload tests background catch-up after recovery. It leaves post-recovery demand, duplicate delivery and crashes untested. For an offline transcript, longer buffering could recover more speech. Real inference times and network delays would need separate measurements. [A then B](submission_evidence/use_case_1/matrix-20261216-195853-f61790/04-ai-worker-slow-then-surge/summary.json) · [Simulation scope](REAL_AI_SERVICES.md)

## 9. Individual contribution and sources

Almasur Antor selected the caption case and quiz option and supplied the proposed faults, resource settings, mitigation order and comparisons. Codex recorded the predictions, set up the environment, ran the experiments, checked the evidence, and drafted and edited the report. Independent student verification is pending. [Individual-work instructions](README.md) · [Exam requirements](FINAL_EXAM.md)

**Sources.** The resilience terms come from the course’s *StudyGuide-TopicsInResilience.pdf* and *ResilienceStudyGuideOverview.pdf*. The window and delivery terms come from *Week_07_Messaging_Streaming_and_Event_Driven_Systems_Outline.docx*, as mapped in the instructor’s terminology guide. [Reading map](TERMINOLOGY.md) · [Simulator engine](lab/engine.py) · [Week 6 adapter](lab/week06_worker.py) · [Reader and window implementation](../week06/messaging_streaming.py)

### Reproducing every comparison

All commands used the clean instructor source at the commit above, CPython 3.12.16, grpcio 1.85.1, protobuf 7.35.1, typing_extensions 4.16.0 and opentelemetry-sdk 1.45.3. Run from the repository root. To reconstruct the environment with Python 3.12 installed, use the following commands.

```bash
python3.12 -m venv .venv-ai-lab
source .venv-ai-lab/bin/activate
python -m pip install -r final_project/requirements.txt -r week06/grader/requirements.txt
```

The shell commands below reproduce all 16 invocations. Each run folder contains the exact executed command and effective settings in `config.json`. A matrix child also records its fault schedule.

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
