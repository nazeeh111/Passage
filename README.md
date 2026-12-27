# Passage

**Move running workflows to new code without guessing which external effects happened.** Passage is a migration compiler, runtime and simulator written entirely in [Blood](https://github.com/anomalyco/blood/releases/tag/v0.0.24). Give it two workflow definitions, a history and explicit provider contracts. It emits a temporary program that asks for evidence, transfers the remaining work or stops for reconciliation.

[Download 0.2.0](https://github.com/nazeeh111/Passage/releases/tag/v0.2.0) · [Run a rollout](docs/operations.md) · [Import Temporal JSON](docs/temporal.md) · [Use the library](docs/contracts.md#embedding-the-library) · [Guarantees](docs/model.md) · [MIT](LICENSE)

## The GPU job that might already exist

The old worker persisted exactly this log.

```text
send stage dataset-91
ack stage receipt-991
grant gpu owner-v1
send gpu train-a100-r17
timeout gpu ack-lost
```

| What happened at the queue | Safe next action |
| --- | --- |
| The request never arrived | Obtain the new budget approval and submit once |
| The queue accepted it and lost the reply | Adopt the job and collect its result |

Retrying can pay for two jobs. Skipping can wait forever for a job that does not exist. Any worker that sees only the five events must make the same choice in both cases.

**One authoritative bit suffices.** Did this provider accept this exact occurrence and payload before the old generation was sealed? A negative answer must rule out late delivery. Without it, [the blind case](cases/blind.json) holds both histories. A [durable submit-or-return contract](cases/keyed.json) can eliminate the question when all prerequisites and approvals already hold.

![The checked sealed-queue decision. No keeps one effect and transfers four pending effects. Yes keeps two and transfers three pending effects.](docs/gpu.svg)

Both branches retain the old reservation release and require the new quality approval before publishing. The target owns that residual after installation. The old worker can retire before the new work finishes.

## Run it in a minute

On Apple Silicon, download the **macOS ZIP** linked in the [release notes](https://github.com/nazeeh111/Passage/releases/tag/v0.2.0). Extract it and run these commands from the extracted directory. The native build targets macOS 15 or later. It has ad hoc linker signatures and is unnotarized. The release includes source, licenses and offline reports.

```sh
out/passage demo
out/passage explain cases/gpu.json
out/passage verify cases/gpu.json
```

Open `out/demo.html` to switch between unavailable, accepted and absent answers. The absent case loses another reply **after** installation. Look for `inspect gpu` before any retry. All three outcomes are computed from local simulations. No cloud account is needed.

<details>
<summary><strong>Build from source with Blood 0.0.24</strong></summary>

Use [Anomaly's matching compiler and standard store](https://github.com/anomalyco/blood/releases/tag/v0.0.24), plus the platform linker. On macOS, install the Xcode Command Line Tools. Keep `blood` next to its matching `std-store`.

```sh
git clone --branch v0.2.0 https://github.com/nazeeh111/Passage.git
cd Passage
blood pkg fetch
mkdir -p out
blood --frozen build passage_cli.main -o out/passage
blood --frozen build examples.main -o out/examples
blood --frozen build queue_demo.main -o out/queue
out/passage demo
out/passage demo html > out/demo.html
blood --frozen test --timeout 240
```

The core has zero host capabilities and no dependencies. The test suite uses Blood's official `verify` package. Other targets depend on Blood's platform support. See [contributor instructions](CONTRIBUTING.md).

</details>

## Choose a task

| Goal | Start here |
| --- | --- |
| Inspect the upgrade | `out/passage diff cases/gpu.json` shows changed dependencies, approval rules, retained work and the smallest outage that costs coverage |
| Find the minimum missing evidence | `out/passage advise cases/blind.json` supplies witness histories and direct receipt choices |
| Reproduce a broken retry | `out/passage replay replays/blind-retry.json` shows a duplicate acceptance. [Five counterexamples](replays) are included |
| Recover a real local provider commit | [Interrupt a two-file queue](docs/recovery.md) and restart from its journal |
| Migrate multiple runs | [Expand JSON Lines, dry-run batches and verify a retirement gate](docs/operations.md) |
| Connect a worker | [JSON Lines protocol](docs/worker.md) with durable intent, correlated replies, crash recovery and late inspection |
| Translate an existing history | [Map an open Temporal Activity export](docs/temporal.md) without exposing payloads to a hosted service |
| Price an outage | [Plan a backup strategy and verify its cost](docs/evidence.md) |
| Handle many independent sends | [31 jobs and one global handoff](docs/scale.md) cover over two billion possible histories using 62 local states |

## What the compiler can prove

[Two missing receipts](cases/adaptive.json) admit four histories. Ask about A. If A is absent, *either* reveals B. If A is present, *both* reveals B. An adaptive strategy costs two in the worst case. The cheapest fixed checklist costs three. The [adversarial certificate](docs/optimality.md) proves both prices.

```sh
out/passage check cases/adaptive.json results/adaptive.program.json results/adaptive.proof.json
out/passage route cases/adaptive.json results/adaptive.balanced.json
out/passage frontier cases/rollout/capacity.json 1
```

Now allow one question to fail. On the two-job input, the original worker can transfer 12 of 20 history and availability pairs. Replanning transfers all 20. The [checked policy](results/adaptive.balanced-route.json) proves that the worst price including failures is 11. The `frontier` command shows when allowing one more unit of peak cost saves work across the full workload.

Compatibility can overlap without being transitive. A keyed retry may become legal only after a prerequisite is established. Passage represents conflicts between histories and checks the entire observation class before permitting a common transfer. The [collision example](cases/collision.json) and [independent oracles](examples/belief_tests.blood) exercise this case.

## Measure the tradeoffs

These are bounded simulations. A handoff, a completed workflow and permission to retire a generation are separate outcomes.

| Study | Observed result |
| --- | --- |
| [Closed, two-run rename](results/cohort.json) | Passage and direct manual migration released the old worker at tick 3. Pinning released it at tick 17 |
| [Execution stress matrix](docs/evaluation.md) | Across 176 runs per strategy, Passage recorded zero duplicate acceptances and 90 unfinished runs, including 87 explicit holds. Manual direct lookup left 97 unfinished. Pinning left 59 while executing only the old obligations |
| [Probe outages](docs/outages.md) | Across 210,000 synthetic cases with redundant status sources, all three fallback policies preserved full transfer coverage. Balancing used 4.16% fewer total evidence units than reactive repair, with higher totals in 64 of 2,500 configurations |
| [Finite-state checks](docs/acceptance.md) | Eleven reference cases, 2,641 reachable states and 7,982 transitions. Five deliberately unsafe alternatives produce replayable violations |

The [evaluation](docs/evaluation.md) reports release timing, censored runs, fixed-set and manual controls, failures and the cost of preserving added obligations. The [research notes](docs/research.md) connect the design to durable execution, live updates and program synthesis.

## Embed the package

Add the [passage directory](passage/package.blood) to a Blood workspace or [pin the tagged Git dependency](docs/contracts.md#embedding-the-library). Provider and ledger operations are replaceable Blood services.

```blood
namespace consumer

pub fn migrate(request: passage.Request) -> passage.Session fails { passage.Invalid } {
    let checked = passage.compile(request)?
    passage.start(move checked)
}
```

For temporary deployment, `out/passage emit cases/gpu.json` produces a [typed Blood module](examples/gpu_image.blood). Its entry point rechecks the embedded program against a separately trusted request. Keep generated modules and journals under the same access controls as the input history.

## Guarantee boundaries

This is an experimental local package built on pre-alpha Blood. It accepts two finite, single-occurrence effect DAGs. It needs stable payload identities, authentic final provider statements, durable intent records, exclusive ownership and a generation fence that also excludes late old deliveries. The host supplies these guarantees. Passage cannot infer them from worker logs, authenticate provider receipts, transform arbitrary worker code or operate a GPU cluster.

A workflow can have 32 keys. Whole-tree mode supports six unresolved sends and twelve probes. Larger inputs use [bounded independent groups](docs/scale.md) and up to 48 probes, subject to explicit search limits. A safety hold can last indefinitely. Review the [hosting contract](docs/contracts.md), [failure model](docs/model.md#limits-and-trust) and [validation record](docs/acceptance.md) before integration.
