Recorded 2026-12-16 19:57:11 UTC, before starting the simulator.

# Caption experiment predictions

Drafted by Codex from Almasur Antor’s proposed experiment settings before the runs. A is ai-worker-slow, B is surge and C is late-events. Earlier positions in a schedule imply longer exposure. All times are simulated.

| Schedule | No request middleware | Deadline → queue → attempt timeout |
| --- | --- | --- |
| healthy | All 60 timely | Similar to baseline |
| A | Slow arrivals return late | Slow attempts time out, healthy arrivals stay useful |
| B | Burst consumes runner slots | Fifth simultaneous submission waits; most finish in time |
| C | Events arrive late, live path unaffected | Same; revisions should restore window counts |
| AB | Slow work occupies slots before surge | Timeouts free slots during bursts |
| BA | Initial surge may succeed; slowdown adds late callers | Early burst arrivals should finish before later slow work |
| AC | Many slow responses, notices delayed later | Fewer completions during slowdown; readers catch up |
| CA | Archive lag begins before late responses | Early delayed events should return to original bins |
| BC | Bursts create more notices before delays | Short queue and async readers should cope |
| CB | Delays precede bursts | Archive and metrics should drain before stop |
| ABC | Slow work then bursts stress capacity; notices lag | Fail slow work on time; delayed notices reconcile |
| ACB | Delays affect slow completions before bursts | Fewer generated notices after slow start |
| BAC | Early bursts increase fresh volume before slowdown | Timely burst work before slowed attempts expire |
| BCA | More healthy burst traffic before late-start slowdown | Larger eligible denominator; delayed healthy events need revision |
| CAB | Early delayed notices, then slow responses and burst load | Archive catches up separately from slow caller failures |
| CBA | Late notices and initially healthy bursts, then slowdown | Early burst arrivals should stay fresh despite reader delays |

Storage predictions: ACK_QUORUM may add confirmation; CLIENT_AWARE may reduce forwarding; READ_OWN_WRITES may change read traffic even if bytes match. DIRECT event handling should add waiting. Brokered requests should lose useful burst throughput. Append time should move some delayed events into later windows; dropping closed-window updates should undercount. Moving the per-attempt budget outside the admission queue should reduce waiting time available for service. With no broker outage or duplicate-delivery fault in these matrices, leave outbox and inbox off initially; inspect actual losses, duplicates and backlog.

Additional probe prediction, recorded 2026-12-16 19:58:21 UTC after the primary experiments and before the outage probes: an unavailable broker should leave direct caption responses fast but lose unbuffered completion notices. Enabling the outbox should retain those notices and allow readers to recover before 50 seconds. Check original bins and archived identities after recovery.

Follow-up matrix prediction, recorded 2026-12-16 19:58:53 UTC after the outage comparison and before the additional matrix: the outbox recovered 45 otherwise unpublished notices in the outage single. Under the original 16 schedules it should preserve the protected live results, though relay polling may shift publication times and reader catch-up. Recheck every original window and every caller before recommending the change.
