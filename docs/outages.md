# How much does an unavailable probe cost?

This experiment fixes the true acceptance history and the physical unavailable set, then replays the same case under four observation strategies. The question is whether the run **can transfer**, and at what evidence cost. See [the separate execution study](evaluation.md) for duplicate effects, approval faults, stranding and retirement time.

## Strategies

| Strategy | Decision when a probe fails |
| --- | --- |
| Compiled | Follow the original binary program. Stop on a missing answer |
| Reactive | Follow that program up to the failure. Then solve the residual optimally with the remaining questions |
| Hardened | Plan for one possible failure before choosing the first question. Minimize the worst price while preserving maximal coverage for each failure set |
| Balanced | Keep the hardened worst-case ceiling. Minimize total cost across equally counted pairs of acceptance histories and failure sets |

All attempts incur the full integer cost in the contract. The failure budget in this comparison is one. The reactive control gets the same optimal residual choice as the hardened controller once that failure has been consumed. No controller sees the simulated acceptance mask or outage set. The [replay implementation](../passage/outages.blood) checks equal transfer decisions across the three fallback strategies, compares the observed peak and total with the proof and refuses disagreement.

## Start with two jobs

```sh
out/passage outages cases/adaptive.json
```

Four acceptance histories crossed with a healthy menu and four possible single failures produce 20 trials. The original tree moves 12. All three fallback strategies move 20. For the sixteen trials with a failed instrument those figures are 8 and 16 respectively. The worst price moves from 2 when stopping early to 11 with full fallback coverage. These instruments are sufficient to resolve every case. The [partial-menu test](../examples/policy_tests.blood) demonstrates that other instrument sets require holds.

## Three-job sweep

The [Blood generator](../examples/inventory.blood) deterministically varies three direct prices, three or four aggregate questions, and three backup checks with their own prices. All three effects are single-shot. Every job has redundant status evidence by construction. Full transfer under a single outage is therefore expected from a correct fallback strategy. There are eight acceptance histories and ten or eleven availability scenarios per configuration, including the healthy menu.

The first range was used to look for diagnostic cases. The next range uses the same generator and was evaluated separately. These are synthetic indexed configurations, possibly correlated. They are not independent field samples. The second range also informed subsequent optimization of the total cost objective.

| Measurement | [Indices 0–1,249](../results/outages-search.csv) | [Indices 1,250–2,499](../results/outages-check.csv) | Combined |
| --- | ---: | ---: | ---: |
| Configuration and scenario pairs including histories | 105,000 | 105,000 | 210,000 |
| Original handoffs | 74,992 | 74,980 | 149,972 |
| Handoffs for each fallback strategy | 105,000 | 105,000 | 210,000 |
| Configurations with lower worst cost than reactive | 92 | 88 | 180 |
| Largest reduction in worst cost | 5 | 4 | 5 |
| Reactive total cost | 965,791 | 962,114 | 1,927,905 |
| Hardened total cost | 1,028,224 | 1,027,900 | 2,056,124 |
| Balanced total cost | 924,139 | 923,558 | 1,847,697 |

At equal fallback coverage, balancing used 80,208 fewer units than reactive repair in the combined sweep, about **4.16%**. Comparing each configuration separately, balancing spent less in 1,696, the same in 740, and more in 64. In those 64, the tighter worst-case ceiling excluded the cheaper reactive strategy. The average across the suite does not guarantee savings on any individual workflow.

### Inspect a win and a tradeoff

The [priority example](../cases/rollout/priority.json) is index 489, selected because it gave the largest observed worst-price reduction in the first range. The [complete 88-case record](../results/outages-priority.json) includes every instrument choice and response.

| Controller | Handoffs | Worst price | Total price |
| --- | ---: | ---: | ---: |
| Compiled | 64 | 13 | 838 |
| Reactive | 88 | 24 | 1,022 |
| Hardened | 88 | 19 | 1,118 |
| Balanced | 88 | 19 | 944 |

The lower compiled-only price comes with 24 holds. On [index 1368](../cases/rollout/capacity.json), balancing at the tightest ceiling costs **934** over 80 trials, versus **778** for reactive repair. The worst prices are 16 and 17. Inspect [the price frontier](../results/price-frontier.json) to decide how much total work a one-unit change in reserve can save. At a limit of 17 the optimized total is 774.

## Reproduce

Build the examples and CLI with the pinned compiler from the repository root. These workloads are generated locally. The sweep records a row per configuration. Use `outages` on any generated inventory for every paired path.

```sh
mkdir -p out
blood --frozen build examples.main -o out/examples
blood --frozen build passage_cli.main -o out/passage
out/examples sweep 0 1250 > out/search.csv
out/examples sweep 1250 1250 > out/check.csv
cmp out/search.csv results/outages-search.csv
cmp out/check.csv results/outages-check.csv
out/examples inventory 489 > out/priority.json
out/passage outages out/priority.json > out/priority-results.json
cmp out/priority-results.json results/outages-priority.json
out/examples inventory 1368 > out/capacity.json
out/passage frontier out/capacity.json 1
```

The CSV records handoffs, peaks and totals for the first three strategies and the balanced total. Balanced coverage and peak equal the hardened values, checked during each replay. Prices measure declared observation costs only. They exclude CPU, storage, queue latency, target effects and human time.
