# Passage 0.2.0 · verification

27 December 2026 · [Source 77eec0d](https://github.com/nazeeh111/Passage/tree/77eec0d49377aaf5946a2dd5fd5e42377f58b26b) · Blood 0.0.24 · MIT

## What ran

| Check | Observed result |
| --- | --- |
| Clean tracked tree | 119 of 119 tests executed with the verdict cache disabled. Zero failures, skips or refusals. Source check and lint passed |
| Optimized native tests | 117 of 117 passed under release optimization. The two deterministic task tests use the VM |
| Deterministic VM tests | 16 delivery schedules plus the separate provider fence test passed |
| Original binary programs | All eleven compiled, loaded and proved their evidence prices. Their program bytes matched 0.1.0 |
| Fault exploration | 2,641 reachable states and 7,982 transitions, no safety counterexamples. Every state was checked for an all-success path to completion or an explicit hold |
| Negative controls | Five unsafe strategies regenerated the original replay files and reproduced the expected violations |
| Local upgrade across releases | The 0.1.0 queue accepted a job and was interrupted before checkpoint. The 0.2.0 reader left the prepared journal unchanged, then recovered by inspection. One GPU receipt remained and another restart changed neither durable file |
| Worker process loss | A second driver was refused. Interrupting after the submit line led to inspection of the same attempt under a new dispatch ID. A stale reply and repeated resolution failed. A matching late finding resumed collection |
| Installation race | A late cheaper probe displaced an installation in a pre-release build. The release freezes the offered support, preserves an unrelated worker's progress and checks rebasing of the original acknowledgement |
| Four concurrent workers | Replayed the four-run intake, withheld retirement through three installations, completed all four targets, verified independent drain and observed no write on terminal restart |
| 1,000-run cohort | Every preview matched the subsequent commit. The gate withheld release at 0, 500 and 750 installations. At 1,000 installations it authorized retirement with zero completed jobs. Exact replay of the first batch left the ledger unchanged. A single target then completed with the other 999 handoffs preserved |
| Temporal adapter | Scanned six upstream SDK fixtures and tested two synthetic open prefixes, the authored GPU history, malformed exports and changed mappings. No live Temporal connection |
| Large guarded handoff | 31 independent pending sends represented by 62 local states. The checked alternating snapshot kept 16 jobs, ran the other 15, then required approval for the join |
| Redundant status sources | Six keys with two sources each, up to two failures. Checked price 8 in 17,496 states across 79 outage sets |
| Controls and costs | Both original CSV matrices regenerated exactly. Two additional 1,250-configuration sweeps exercise 210,000 availability and acceptance pairs. The backup strategies have identical transfer coverage in those inputs. Balancing reduces total cost by 4.16% against reactive repair across this sweep |
| Public dependency | A separate Blood project locked the GitHub tag at the source revision above with just the `passage` dependency. It reproduced four transferable histories, prices 2 and 3, outage ceiling 11 and aggregate 112 |
| Distribution | Tracked files matched the exported source and a fresh bundle clone. The extracted macOS CLI, queue and examples ran without the Blood compiler. All three universal executables passed signature checks and their two extracted slices compared byte for byte with the individual builds |

The [lookup and execution study](https://github.com/nazeeh111/Passage/blob/v0.2.0/docs/evaluation.md) and [outage study](https://github.com/nazeeh111/Passage/blob/v0.2.0/docs/outages.md) have different denominators. The latter measures the right to transfer a run, not its successful completion. In 64 of 2,500 configurations, the tighter worst-case bound increased total evidence expenditure.

## Try it

Run `out/passage demo` in the extracted macOS package. Open `out/demo.html` for the three possible provider responses. The reports are static files produced by Blood. The tests check the generated paths and controls. The local browser denied file access and loopback serving was unavailable, so interactive browser rendering was not verified.

The native executables are ad hoc linker-signed and unnotarized. Apple Silicon was tested natively on macOS. The x86-64 target was cross-compiled and smoke-tested under Rosetta. Native Intel hardware and other operating systems were not tested. Build the portable source with the matching [Blood compiler](https://github.com/anomalyco/blood/releases/tag/v0.0.24) and platform linker. See [reproduction commands](https://github.com/nazeeh111/Passage/blob/v0.2.0/CONTRIBUTING.md).

These results are bounded, local and conditional on the [hosting contract](https://github.com/nazeeh111/Passage/blob/v0.2.0/docs/contracts.md). An authentic, complete old log, exclusive generation fencing, truthful final receipts, provider-side idempotency where declared and trustworthy durable storage are external obligations. Nothing in this distribution deploys a worker, authenticates a provider or exercises paid GPU infrastructure.
