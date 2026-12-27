# Larger workflows and guarded handoffs

A small decision tree represents at most six unresolved sends and twelve binary questions. A real workflow may have dozens of independent jobs and one final aggregation. Creating a row for every possible combination wastes the structure that makes this case tractable.

## Reproduce the 31-job example

```sh
P=out/passage
R=cases/rollout/shards.json
S=cases/rollout/shard-readings.json
D=$(mktemp -d)
$P diff "$R"
$P fanout "$R"
$P assess "$R" "$S"
$P stage "$R" "$S" > "$D/shards.json"
$P status "$R" "$D/shards.json"
```

Each of 31 jobs has a lost reply. The target adds an aggregation that depends on every shard and requires a publication grant. There are **2,147,483,648** joint acceptance histories. The planner analyzes 31 two-state questions, for 62 local states and 93 local instructions. With all instruments available the price bound is 31. One unavailable singleton is sufficient to lose coverage. `diff` supplies the example masks 0 and 1, identical except for that lost bit.

The [sample findings](../cases/rollout/shard-readings.json) confirm 16 jobs and establish the final absence of 15. The stage ends before installation. On installation the new owner adopts 16 jobs, runs only the 15 missing jobs and obtains the new approval before aggregation. The [test](../examples/shards_tests.blood) executes and reopens the resulting journal. These counts come from decomposition and a concrete replay. The joint state graph was never enumerated.

## What can be separated

The [factorization](../passage/factors.blood) uses the union of the two graphs and the open sends after checking the complete history. Confirmed completions are facts. Open acceptances are independent binary variables under the declared model. A local component is a set of these variables requiring joint reasoning.

Join variables when they can affect the same decision.

1. A nonconstant threshold observes them together. A question already forced by the minimum or maximum accepted count adds no coupling. Recorded answers to such questions are still checked.
2. A keyed normalization could depend on a still-uncertain prerequisite. If an approval is absent or some prerequisite is certainly missing, that normalization is unavailable regardless of the other uncertain bits.
3. They share a strongly connected component of the pending union. Even if each version is acyclic, a cycle created by merging versions can require joint knowledge. The reachability check includes paths through unsent jobs.

A common downstream aggregation alone does not couple the upstream acceptance variables. One fixed failure, such as an irreparable historical violation, can block every component.

The first condition makes the answer classes products of local answer classes. Historical incompatibilities are per-key facts. Every possible residual cycle is contained in an original strongly connected component, since removing completed jobs cannot create new cycles. The second condition localizes every test for a mixed keyed retry. Therefore a global answer class admits a common residual exactly when each factor admits its part. The number of transferable joint histories is the product of the local counts. A failure in any factor is sufficient to block the class. When all pass, the target still needs one global order.

During planning, effects outside a component may be marked complete in a private projection solely to isolate the local feasibility question. No local projection can be installed. The sum of the component evidence costs is an upper bound on the cost of handling the whole input. Early reconciliation can avoid other lookups. The `price_scope` field on `diff` distinguishes this bound from exact whole-tree prices. Its minimum outage witness places the other components in valid transferable contexts.

## Independent checks before transfer

The [guard verifier](../passage/guarded.blood) uses a different grouping. It considers only the overlap of **observed** nonconstant predicates. It enumerates each small truth table, rejecting contradictions and computing the intersection and union of accepted keys and the product of the compatible history counts. A strict historical violation in any still-possible acceptance fails. A mixed key must be keyed, have its approvals and have all dependencies in the intersection.

The planner must agree with the resulting bounds. Removing redundant evidence must preserve them, including the count. The verifier builds one global order and separately checks each position for readiness, uniqueness and completeness. It checks the encoded program and replays the exact sealed evidence prefix before accepting any target record. The ordinary whole-tree loader cannot turn a `passage-guarded/1` branch into unqualified transfer authority. Reopen the **journal** using `recover`, `status` or the worker. A standalone generated module or whole-tree price certificate is unavailable for this representation.

## Limits

Up to 32 effects including completed and target-only work, 48 declared probes, 63 scoped approval rules and 4,096 historical events. Each coupled component must fit six unresolved sends and twelve informative probes. These limits apply after removing constant predicates. An oversized coupled component fails explicitly. Supply better-separated instrumentation or establish additional final facts at a new trusted cut. Never split one coupled run into independently executable journals.

`fanout`, `diff`, `assess`, `stage`, rollout and journal replay support the larger mode. Whole-tree compilation, `advise`, history enumeration, adaptive price proofs, contingency policies, simulation and exhaustive fault exploration retain their own smaller limits. The [model](model.md) states the assumptions behind both modes.
