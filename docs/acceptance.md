# Acceptance criteria

Passage is a Blood package for synthesizing a temporary, replayable migration program from workflow versions, histories and effect contracts. The library, compiler, durable interpreter, simulator, CLI, examples and tests must be Blood. Input, trace and documentation files are data.

The reference outcome is a GPU submission with a lost acknowledgement. Two possible providers must be indistinguishable to the worker, require different single-shot actions, and be separable by one authoritative, fenced observation. When evidence is inadequate the interpreter must withhold unsafe work. A changed approval rule must never manufacture a grant. A source-only obligation must survive the handoff.

Review the algorithm’s stated safety, maximal coverage and cost claims within the grammar. Confirm that a saved program cannot turn an unvalidated skip or retry into an executable action. Confirm interruption safety across prepare, provider acceptance and checkpoint. Compare controls honestly, count uncompleted work and distinguish a per-run handoff from retirement of a closed fleet.

Reproducibility requires typed examples, durable replay fixtures, a standalone native CLI, a capability-limited reusable library, runnable tests, inspectable counterexamples, explicit provider assumptions and an open-source license.

## Operational checks for 0.2

The deployment interface uses a closed roster and an event ledger. Its behavior is tested independently of the finite graph experiment below.

| Adversarial input | Expected outcome and evidence |
| --- | --- |
| Two status sources confirm the same key at different prices | An offer already eligible for installation stays frozen. A late cheaper observation is refused. An unrelated commit permits rebasing the exact original acknowledgement. See [rollout tests](../examples/rollout_tests.blood) |
| A blind send and a second active worker | Manual findings advance only the held run, require a new seal and preserve the other journal. A missing admission barrier still blocks retirement. See [findings tests](../examples/findings_tests.blood) |
| Committed intent, lost reply or no input | Recovery inspects the exact attempt before any retry. A stale response, changed key, opaque inspection and approval denial cannot grant a resolution. See [protocol tests](../examples/worker_tests.blood) |
| A nearly exhausted record slice or full file | An intentional pause happens before prepare. The writer reserves capacity for recovery, inspection and a late receipt. See [CLI tests](../cmd/worker_tests.blood) |
| Thirty-one unresolved sends plus one join | The checker validates a guarded global transfer, preserves sixteen acceptances and dispatches only fifteen training jobs. A forced threshold cannot couple seven independent jobs. See [shard tests](../examples/shards_tests.blood) |
| Two replicas for each of six jobs, up to two failures | The symmetry reduction verifies a price of 8 in 17,496 states. Losing both replicas of the same key can still force reconciliation. See [price tests](../examples/policy_tests.blood) |
| Every subset of a four-question menu | [Direct enumeration](../examples/balance_tests.blood) agrees with the constrained aggregate optimizer. Deleted proof rows, inflated prices and changed requests fail verification |
| Missing starts, mixed Activity types, pagination, duplicate fields, resets or altered payloads | [Temporal tests](../checks/temporal_tests.blood) check the supported subset. [Compatibility notes](temporal.md#compatibility-evidence) record separate SDK examples |

To reproduce the larger admission test, build both binaries as described in the [README](../README.md). This uses invented provider receipts and never calls a real service.

```sh
D=$(mktemp -d)
out/examples intake 1000 > "$D/runs.jsonl"
out/passage roster cases/rollout/template.json "$D/runs.jsonl" close-19 > "$D/roster.json"
out/passage rollout init "$D/roster.json" "$D/state.json" > "$D/initial.txt"
for i in 0 1 2 3
do
    out/examples exercise 1000 "$i" > "$D/batch-$i.json" || break
    out/passage rollout preview "$D/roster.json" "$D/state.json" "$D/batch-$i.json" > "$D/preview-$i.txt" || break
    out/passage rollout apply "$D/roster.json" "$D/state.json" "$D/batch-$i.json" > "$D/step-$i.txt" || break
done
out/passage rollout gate "$D/roster.json" "$D/state.json" > "$D/final.json"
```

The rehearsal reaches 0, 500, 750 and 1,000 installed runs in that order. The gate opens only at the final step. There are 750 recorded query attempts, including 250 unavailable results that were later resolved. The target still has 1,000 unfinished workflows at this instant. This is an input size and state-preservation check. It does not measure production throughput.

## Whole-tree validation record

The Apple Silicon release was checked with Blood 0.0.24. The optimized CLI compiled, reloaded and checked all eleven example requests. Each coverage fraction counts the provider histories the program can safely transfer, assuming all declared probes answer. The two prices are the worst-case adaptive price and the optimal fixed price. Both are measured in declared observation units.

| Input | Transferable | Adaptive | Fixed | Instructions | States | Transitions |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| gpu | 2/2 | 1 | 1 | 3 | 60 | 241 |
| blind | 0/2 | 0 | 0 | 1 | 6 | 8 |
| strict | 1/2 | 1 | 1 | 3 | 39 | 142 |
| keyed | 2/2 | 0 | 0 | 1 | 57 | 251 |
| opaque | 2/2 | 1 | 1 | 3 | 60 | 241 |
| adaptive | 4/4 | 2 | 3 | 7 | 80 | 272 |
| partial | 1/4 | 1 | 1 | 3 | 39 | 110 |
| overlap | 2/4 | 1 | 1 | 3 | 43 | 149 |
| collision | 1/4 | 1 | 1 | 3 | 39 | 130 |
| rename | 2/2 | 1 | 1 | 3 | 42 | 166 |
| frontier | 64/64 | 6 | 6 | 127 | 2,176 | 6,272 |

The standalone explorer checked every reachable prefix for an all-success recovery suffix. It found no safety violations in 2,641 reachable states and 7,982 transitions across these finite models. The [five unsafe alternatives](../replays) all produced a reproducible violation. A hold is a permissible terminal state and still counts as stranded in the operational comparison.

### Independent checks

* The bounded price proof was checked against each executable. Changing an adoption, changing the target policy and inflating a price certificate were all rejected.
* The [terminal oracle](../examples/belief_tests.blood) checks all 256 combinations of four binary contract or policy choices and 16 probe inventories. It enumerates possible terminal actions independently of the compiler. A second [price oracle](../examples/oracle_tests.blood) varies the probe costs.
* The closed [two-run rehearsal](../results/cohort.json) withholds retirement through the first installation. The [file-backed example](../queue/disk_tests.blood) tests both sides of each checkpoint and verifies that a committed job is not issued again.
* A standalone offline consumer imported only the library. Its package lock had no dependencies. The consumer compiled the generated adaptive, collision and six-shard modules, using distinct module names, and compared the checked programs to dynamic synthesis.
* The CLI regenerated both CSV files and all five counterexample files byte for byte. These are synthetic controls. See [the evaluation](evaluation.md) for definitions and censoring.

### Reproduce one row

```sh
out/passage compile cases/frontier.json > out/frontier.program
out/passage prove cases/frontier.json > out/frontier.proof
out/passage check cases/frontier.json out/frontier.program out/frontier.proof
out/passage verify cases/frontier.json
```

[Run the complete Blood suite](../CONTRIBUTING.md) to exercise the checker, virtual-time races, independent oracles, storage faults, emitted module and regression files. The operational guarantees depend on the [host contract](contracts.md).
