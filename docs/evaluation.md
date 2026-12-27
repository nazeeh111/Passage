# Evaluation

Results are deterministic executions of [the Blood simulator](../passage/simulator.blood). The local queue rehearsal adds a separate process and storage check. No production GPU jobs, orchestration clusters or deployment services were used.

This experiment measures the original, single binary migration program and execution controls. Failed probes stop this worker. [The separate contingency experiment](outages.md) evaluates additional pre-install strategies and records evidence costs only. Do not combine its handoff counts with these completion counts.

## Compare identical obligations first

[Rename only](../cases/rename.json) keeps the old DAG, predicates and policies. The GPU step changes its display name. Both hidden outcomes run under eight schedules, giving 16 observations per strategy. With a 100-tick horizon, each of the four safe strategies has zero duplicates, 14 successful runs and two outage holds. The last observed release takes three ticks with Passage, manual lookup or the optimal fixed set, and 29 with pinning. Successful transfer means the old worker is no longer needed even when the target still has work left. There is no advantage over a well-written manual plan in this single-query case.

```sh
out/passage compare 100 cases/rename.json
out/passage csv 100 cases/rename.json > out/rename.csv
cmp out/rename.csv results/rename.csv
```

[Raw observations](../results/rename.csv) include attempted calls, acceptance masks, required masks, timing, holds and violations.

For a finite generation retirement time, [the cohort example](../examples/cohort.blood) creates two distinct run identities under a closed admission barrier. They have the two possible old outcomes in the rename-only workflow and start simultaneously. No faults occur. The [rehearsal](../results/cohort.json) checks both journals at ticks 0, 1, 2 and 3, and after only one worker has transferred. Retirement first becomes legal at tick 3, with two unfinished target runs. The direct manual plan also releases at 3. Pinned workers finish at 12 and 17, so the generation can retire at 17. This comparison assumes independent workers and sufficient capacity to run both jobs concurrently.

```sh
blood run examples.main -- cohort
```

## Change the workflow and the available evidence

Each of eight inputs runs once for every provider history and each of eight schedules. The 22 histories give 176 rows per strategy and [1,056 rows across six strategies](../results/matrix.csv). Every control runs against the same input-index, world and scenario tuples.

| Index | Input | Worlds | What changes |
| ---: | --- | ---: | --- |
| 0 | [GPU](../cases/gpu.json) | 2 | New submit and publish approvals, old-only cleanup |
| 1 | [Blind](../cases/blind.json) | 2 | No pre-transfer status query |
| 2 | [Strict](../cases/strict.json) | 2 | Retrospective approval check |
| 3 | [Keyed](../cases/keyed.json) | 2 | Persistent deduplication and no additional submit gate |
| 4 | [Opaque](../cases/opaque.json) | 2 | No final recovery for a new ambiguous submission |
| 5 | [Adaptive](../cases/adaptive.json) | 4 | Two open sends, aggregate observations, new join |
| 6 | [Partial](../cases/partial.json) | 4 | Only a disjunction is available |
| 7 | [Overlap](../cases/overlap.json) | 4 | A new predecessor can authorize a keyed retry |

```sh
out/passage compare 100 cases/gpu.json cases/blind.json cases/strict.json cases/keyed.json cases/opaque.json cases/adaptive.json cases/partial.json cases/overlap.json
out/passage csv 100 cases/gpu.json cases/blind.json cases/strict.json cases/keyed.json cases/opaque.json cases/adaptive.json cases/partial.json cases/overlap.json > out/matrix.csv
cmp out/matrix.csv results/matrix.csv
```

### Results at 100 logical ticks

| Strategy | Duplicates | Stranded | Held | False successes | Unsafe runs | Released | Last observed release |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Passage | 0 | 90 | 87 | 0 | 0 | 100 | 4 |
| Version pinning | 0 | 59 | 59 | 0 | 0 | 117 | 33 |
| Manual direct lookup | 0 | 97 | 94 | 0 | 0 | 93 | 12 |
| Optimal fixed set | 0 | 90 | 87 | 0 | 0 | 100 | 5 |
| Blind resend | 66 | 26 | 18 | 0 | 60 | 176 | 2 |
| Blind skip | 0 | 117 | 10 | 107 | 120 | 176 | 2 |

Pinning strands fewer runs here. Its worker finishes the original DAG and never needs the new budget approval, quality approval or join. For GPU its required mask is 15, compared with 31 for migration. It gets the same evidence optimizer and fault-recovery semantics at no extra handoff cost. It remains responsible for each run until completion. This control is generous to pinning.

The [manual runbook](../passage/controls.blood) buys the cheapest direct lookup for each unresolved effect unless a keyed operation is already safe. It carries the same obligations, observes the same policy and refuses to guess. In the partial case it holds all 32 rows. Passage can act on the seven rows in which a working aggregate query proves neither job was accepted. This accounts for the seven fewer stranded runs. The fixed control knows every probe and gets the globally cheapest non-adaptive subset. It matches Passage’s coverage. In the adaptive case, the last observed release takes four ticks with Passage, five with the optimal fixed set and twelve with direct lookup.

Blind resend and skip are deliberately unsafe controls, not descriptions of real operators. Resend treats an unconfirmed send as absent. Skip treats it as accepted. Both can release the old worker early and still lose correctness. In particular, zero duplicates by itself does not distinguish skip from a safe migration.

### How to read the counters

* A duplicate is an additional provider acceptance of a single-shot key. Two duplicates on one run count twice. Keyed retries that return the original result count as calls only.
* Stranded means the worker has not reported completion by the horizon **or** a required effect is missing at the provider. It includes explicit holds, still-running requests and false successes. A held run retains the outstanding obligations and its owner. Three Passage rows are still running at tick 100. The other 87 stranded rows are explicit holds.
* An unconfirmed completion is a stranded row where the provider already has all required effects. In the pinning control 49 of 59 stranded runs lack a provider effect. The other ten are held with every old effect already accepted. No other strategy has an unconfirmed row in this matrix. The CSV exposes both masks, and the summary reports this subset separately.
* A false success means the worker reported completion with at least one missing effect. An unsafe run has any safety violation, including a duplicate, a false adoption or a policy violation.
* Release is the first target installation, or old completion for pinning. A zero `retired_at` means the observation ended before release. The table’s last tick is the maximum over observed releases only. Different groups have different censoring. No finite time to retire all workers can be inferred from these scenarios. Only [the roster check](../passage/fleet.blood) can authorize the host to retire a closed generation, conditional on its inputs.

### Timing and faults

The [experiment code](../passage/compare.blood) charges one logical tick per protocol transition, except declared query costs, zero-cost resume on the pinned path, three extra ticks per delivered submission and 40 extra ticks per delayed approval. For each key, the fault schedule applies to the first eligible attempt of that key, regardless of how many questions came earlier. Initial conditions are never sampled. No schedule weights represent real-world probabilities.

| Scenario | Injection |
| --- | --- |
| clean | Every enabled operation succeeds |
| prepared-crash | Lose the worker after preparing, before sending |
| lost-ack | Provider accepts but the reply disappears |
| lost-request | Provider receives nothing and the reply disappears |
| two-losses | Lose the request, then lose the acknowledgement on the next attempt |
| slow-approval | Delay each requested grant |
| probe-outage | A requested pre-transfer probe returns unknown |
| denied | Deny a requested new grant |

All clocks are synthetic. Compile time, resource prices, human staffing and provider-specific service latency are outside the model. At horizons 15, 100 and 250, Passage strands 152, 90 and 87 runs respectively. The manual control strands 165, 97 and 94. Pinning strands 110, 59 and 59. Remaining differences at long horizons reflect holds or different obligations, not processor speed.

## Crash and model checks

The GPU case has 60 reachable states and 241 enabled transitions in the standalone explorer. The six-shard frontier has 2,176 states and 6,272 transitions. The explorer starts from every feasible provider history and tracks real acceptances separately from the worker. It merges indistinguishable protocol states, excluding incidental revision numbers and receipt spellings. It checks every reachable prefix for safety and follows the all-success suffix from each one to detect nonterminal cycles. Reachability counts are states, not independent runs or an empirical failure rate.

[Blood’s verifier](../checks/model_tests.blood) checks the protocol through another graph engine. The liveness property is eventual success or explicit hold under strong fairness for successful delivery at each recurring phase. The engines share the interpreter and core monitor. The [small action oracle](../examples/belief_tests.blood), [price checker](../passage/price.blood) and [two-file recovery test](../queue/disk_tests.blood) probe different failure modes. The VM additionally schedules both orders of the provider acceptance and generation barrier.

The queue rehearsal initializes two identical worker journals with different provider files. The interrupted branch has a durable GPU receipt while the worker’s final record is still prepared. Restart first inspects the provider, then collects, releases and publishes. It finishes with one GPU receipt. The previously accepted branch issues no new GPU submission. Terminal replay leaves both files unchanged.

A separate [append fault layer](../queue/disk_tests.blood) tests the six ways an append can fail immediately before or after persisting the prepare, recovery marker or acceptance. The failed in-memory session cannot take another step. Recovery reads the last durable revision before deciding whether inspection, a fresh intent or the next obligation is due.

The five [counterexamples](../replays) are shortest paths by number of abstract events in their respective models. Replaying one verifies the expected violation, so a successful replay command reports a failing policy. A test budget or incomplete graph never counts as a successful proof.
