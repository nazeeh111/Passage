# Evidence planning under outages

Start with [two leases](../cases/adaptive.json). The old allocator might have accepted A, B, both or neither. There are three unit-cost questions and a nine-unit archive lookup. In the absence of outages, asking A first and then either *any* or *both* achieves worst cost two. The [price proof](optimality.md) checks that optimum.

A missing reply is a separate observation. It says nothing about acceptance. The original binary worker program stops on that branch. The host can keep using the same immutable seal to ask a different question.

## Replan on a real observation

```sh
P=out/passage
R=cases/adaptive.json
D=$(mktemp -d)
$P diff "$R"
$P snapshot "$R" > "$D/blank.json"
$P assess "$R" cases/rollout/probe-down.json
$P assess "$R" cases/rollout/aggregate.json
$P stage "$R" cases/rollout/aggregate.json > "$D/staged.json"
$P status "$R" "$D/staged.json"
```

The first [snapshot](../cases/rollout/probe-down.json) records a failed A lookup. All four histories remain possible. The fallback asks the B archive first and can require ten more units. In the [second snapshot](../cases/rollout/aggregate.json), a separate aggregate provider confirms *both*. This answer alone implies the posterior. The minimal support costs one. The earlier attempt was still incurred.

A snapshot binds one run, generation, exact request and seal. Put only authenticated statements about that frozen cut into it. Use `observations REQUEST JOURNAL` to recover an uninstalled program's prior answers. Stop using the previous program under the lease before installing a replacement. The planner has no ability to revoke another dispatcher.

`assess` accepts out-of-order facts. It rejects contradictions, ignores unavailable questions as evidence, removes them from the remaining menu, and recomputes coverage and price over the surviving histories. The price assumes the remaining questions answer. It proposes `seal`, `ask`, `install` or `review`. A recommendation to install is still subject to validation. `stage` emits a checked journal **immediately before** the ownership transfer.

For each possible world excluded by supplied readings, form the set of readings it contradicts. Every retained subset that implies the posterior must hit every such set. Conversely, hitting them all excludes exactly those worlds. Passage minimizes total cost, then number of readings, over these hitting sets. It preserves correlations even when they do not affect the first command. On small cuts the retained observations are compiled into a complete checked tree. Its off-path price need not be optimal. The [large-cut path](scale.md) uses a checked guard.

## Plan for failures before asking

```sh
$P harden "$R" 1 > "$D/policy.json"
$P route "$R" "$D/policy.json"
$P route "$R" "$D/policy.json" cases/rollout/probe-down.json
$P balance "$R" "$D/policy.json" > "$D/balanced.json"
$P route "$R" "$D/balanced.json"
$P outages "$R" > "$D/all-single-outages.json"
```

`harden` chooses an observation strategy against up to K permanently unavailable instruments. `route` independently validates the proof against the trusted request before giving any guidance. Use the same ordered snapshot while collecting replies. With an empty seal it reports `seal` and can preview the first question. A different question, an extra failure or an out-of-order reading invalidates that route's price claim. Use `assess` for a fresh decision on the facts actually in hand. Either path requires `stage` before installation.

The [shipped proof](../results/adaptive.policy.json) covers five availability scenarios. It certifies a price of 11, including the failed query. Its [checked worst path](../results/adaptive.route.json) has A absent, the *any* service unavailable and B absent. The example paths and world numbers in a route describe simulated adversaries. They never supply a provider receipt.

| Output | How to read it |
| --- | --- |
| `transferable_if_healthy` | World count with all probes available |
| `minimum_transferable` | Smallest count over any allowed fixed outage set |
| `always_transferable` | Concrete effect masks that transfer under **every** allowed outage set |
| `policy_cost` | Worst sum of attempted question prices for this selected strategy |
| `minimum_worst`, `ceiling` | Lowest achievable peak and the price ceiling selected by the operator |
| `spent`, `worst_remaining` | Cost already paid and worst remaining cost on this checked path |
| `total_cost` | In a balanced policy, the minimum sum over all history and outage pairs at the proved ceiling |
| `checked_states`, `checked_allocations` | Validated proof sizes, including alternatives the selected route will never take |

The distinction between the minimum count and the intersection matters. Remove B-archive. With all three remaining instruments, four histories transfer. With any one down, two histories transfer. No single history transfers under **every** failure. An algorithm that planned only for the intersection would give up on ten safe handoffs across the sixteen history and outage pairs. The regression [checks every pair](../examples/policy_tests.blood).

## Why the strategy is optimal in this model

Let B be the nonempty set of consistent acceptance masks and D the instruments that returned unknown. A successful question narrows B. A failed question leaves B alone and adds one member to D. No probe is retried within the strategy. Each distinction is relative to **one** sealed provider state. The outage model charges the full declared price even on failure.

For each D, recompute the [conflicting action classes](model.md#exact-synthesis-within-the-declared-grammar) after deleting D. Hold when no member of B can transfer even with all surviving questions. This remains true after more failures, since information can only be lost. Transfer when one legal residual works for every member. Otherwise choose a nonconstant question. Each terminal is necessary or safe as appropriate. If the actual outage set is larger than D but still within the budget, the same argument applies after each newly discovered failure. Asking every remaining informative question can always realize the best coverage for that particular outage set.

For a splitting question q, charge its cost plus the maximum of the prices at its nonempty yes and no children, and also its failure child when the budget permits. Minimize over all splitting q. Every step reduces either the number of candidate histories or the available menu. An adaptive adversary on one path is realizable by a single fixed outage set, namely the failed questions on the path. A compatible world supplies all successful answers. The resulting table is a finite lower and upper bound. The [checker](../passage/policy_check.blood) reconstructs admissible classes, validates each competitor and checks that all rows contribute to the root. It does not call the search procedure.

Equal-price probes with identical full truth columns are interchangeable as first choices. Swapping their names bijects the failure scenarios. The checker requires the lowest available representative. A failed representative leaves the other physical instruments available. Different prices are kept distinct.

## Spend less within the worst-case bound

A strategy that is cheapest on the most expensive path can spend needlessly on the other paths. `balance` keeps the root minimax price and searches all choices that can still meet it. It minimizes the **integer sum** of costs when each possible acceptance history is paired once with each possible outage set of size at most K. This is a reproducible workload definition. It is not a forecast of a service's failure rates.

For a primary decision, carry remaining credit and the number of prior attempts. If n probes are untried and k failures remain, the number of physical scenarios at that state is

```text
N = |B| × sum(choose(n,j) for j in 0..min(n,k))
```

Previously successful questions cannot split B again. Their identities do not affect the count of compatible untried outage sets. For each affordable first question, multiply its price by N and add the optimal totals of the child scenarios, each at the remaining credit. Choose the smallest sum. A child can spend more than its own minimum worst price when the root guarantee permits it.

The [allocation checker](../passage/balance_check.blood) counts masks by enumeration, verifies that child counts add up, rejects any missing affordable competitor and checks the selected cost, maximum and root. The [direct oracle](../examples/balance_tests.blood) separately enumerates physical pairs and action sequences on all sixteen two-job menus and all applicable budgets. The [evaluation](outages.md) reports the larger sweep.

## Compare price ceilings

If average work matters more than the last unit of peak protection, ask for the efficient frontier. A point is dominated when another strategy offers at least as good a peak and total, with one strictly better.

```sh
R=cases/rollout/capacity.json
$P frontier "$R" 1
$P harden "$R" 1 > "$D/base-policy.json"
$P balance "$R" "$D/base-policy.json" 17 > "$D/limit-17.json"
$P route "$R" "$D/limit-17.json"
```

Here all 80 scenarios can hand off. A ceiling of 16 requires a total price of 934 and asks status-2 first. Allowing 17 lowers the optimal total to 774 and asks aggregate-1 first. A larger ceiling buys no further improvement. The [recorded frontier](../results/price-frontier.json) shows both. The default when no limit is given remains the minimax price.

The [frontier algorithm](../passage/frontier.blood) starts at the sum of all probe prices. It minimizes total at that ceiling, breaking ties by lower actual worst price. Until the ceiling drops below that actual maximum, the solution remains feasible and optimal. The next iteration sets the ceiling to one less than the observed maximum. Repeat until the proved minimum worst price is reached. This skips a whole interval of possibly enormous integer prices without missing a nondominated point. Each returned point can be regenerated as a checked policy by passing its worst price to `balance`. The frontier returns at most 128 points and fails explicitly on overflow.

## Scope and failure behavior

These are exact results for the finite, deterministic, nonconstant-query grammar with truthful binary replies, immutable facts, additive positive prices and at most one attempt per physical probe. The model excludes changing availability during the policy, correlated priors, retries with different fees, partial answers and latency overlap. Replanning with an externally restored probe is a new decision.

`harden`, `balance`, `frontier`, `route` and `outages` take at most six uncertain effects and twelve probes. K ranges from zero to the number of probes. The primary proof and optional allocation proof have separate limits of 32,768 states each. An oversized proof fails explicitly. A primary proof remains usable if refinement exceeds its own limit. The CLI reads policy files up to 64 MiB. Use integer-preserving JSON tools for 64-bit masks.

The [outage drill](../passage/outages.blood) replays a healthy menu and each single outage, including failures of unrequested probes. It checks the observed ceiling, aggregate sum and coverage against the proof. It measures permission to transfer. It never calls a provider or certifies completion.
