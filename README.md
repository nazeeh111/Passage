# Passage

**A workflow migration compiler written in Blood.** Give it two versions, an execution history and provider contracts. It emits a temporary program that asks for evidence, installs the remaining work or stops for reconciliation. A separate checker can verify both safety and the minimum worst-case evidence cost.

Research release · Blood 0.0.24 · [MIT](LICENSE) · [Protocol](docs/model.md) · [Benchmarks](docs/evaluation.md) · [Research notes](docs/research.md)

## The GPU job that might already exist

The worker recorded the same five events in both histories.

```text
send stage dataset-91
ack stage receipt-991
grant gpu owner-v1
send gpu train-a100-r17
timeout gpu ack-lost
```

| What happened outside the worker | Safe action after the upgrade |
| --- | --- |
| The request never arrived | Obtain the new budget approval, then submit |
| The queue accepted the job and the reply disappeared | Adopt the job and collect its output |

Retrying can pay for two jobs. Skipping can leave the training run waiting forever. No code that sees only this log can choose correctly in both histories.

**One authoritative bit suffices.** Did this provider accept this exact effect and payload before the old generation was sealed? A negative answer is usable only if the old request cannot arrive later. With no such evidence, [the blind program](cases/blind.json) holds both histories. A durable submit-or-return contract can [remove the need for that question](cases/keyed.json) when all prerequisites are already satisfied.

## Run it

If you have the macOS arm64 archive, start with `out/examples` from its root. Then run `out/passage explain cases/gpu.json` or open `out/gpu.html`. The included executables target Apple Silicon on macOS 15 or newer. They are locally linker-signed, without notarization.

Use [Anomaly’s Blood 0.0.24](https://github.com/anomalyco/blood/releases/tag/v0.0.24) and the platform linker it requires. On Apple Silicon, install the Xcode Command Line Tools. Keep Blood’s compiler beside its matching `std-store`. From this repository’s root run the following commands.

```sh
blood pkg fetch
blood run examples.main
mkdir -p out
blood build passage_cli.main -o out/passage
out/passage histories cases/blind.json
out/passage advise cases/blind.json
out/passage explain cases/gpu.json
```

The first program holds both histories and identifies the missing GPU status. The second emits three instructions.

```text
0   ASK sealed-queue    no → 1    yes → 2
1   TRANSFER            keep stage       await budget-v2 before gpu
2   TRANSFER            keep stage,gpu   continue with collect
```

Both branches preserve the old reservation release and require the new quality approval before publishing. A transfer moves ownership of a residual program. A run can still have work left after the old worker is released.

```sh
out/passage simulate cases/gpu.json 1 ok ok ok ok ok lost
out/passage simulate cases/gpu.json 3
out/passage verify cases/gpu.json
out/passage replay replays/blind-retry.json
out/passage report cases/gpu.json > out/gpu.html
```

Mask 1 has only the staged data. Mask 3 also has a GPU job. The first simulation loses the reply again **after** the upgrade. Watch `inspect gpu` recover it. The replay intentionally reproduces a duplicate under a broken retry policy. The report is a self-contained HTML file with a decision diagram and every possible provider history.

For a real process restart with two durable files, follow [the queue rehearsal](docs/recovery.md). It runs locally and never submits to a cloud account.

## Ask fewer questions and prove it

[Two missing receipts](cases/adaptive.json) admit four histories. Three cheap instruments report A, either job, or both jobs. The compiler first asks about A. If A is absent, “either” reveals B. If A is present, “both” reveals B. Two questions always suffice. A fixed checklist needs three.

```sh
out/passage compile cases/adaptive.json > out/jobs.program
out/passage prove cases/adaptive.json > out/jobs.proof
out/passage check cases/adaptive.json out/jobs.program out/jobs.proof
```

You can also check the shipped [program](results/adaptive.program.json) and [proof](results/adaptive.proof.json) against the same input. The program shows how to achieve cost 2. The [adversarial certificate](docs/optimality.md) shows why every cheaper competitor fails. The checker derives each reply’s possible worlds independently of the optimizer. It also checks the fixed optimum of 3.

There is a subtlety behind this example. Two histories may legally share a keyed retry only after the program proves a prerequisite. Compatibility can overlap without being transitive. Passage uses pairwise conflicts, retains the best achievable coverage, then minimizes worst-case cost. [The collision fixture](cases/collision.json) exercises a case where grouping compatible pairs by transitive closure would be unsafe.

## Evidence

| Check | Reproduction |
| --- | --- |
| Lost acknowledgement, missing evidence, strict retrospective approval | [GPU](cases/gpu.json), [blind](cases/blind.json), [strict](cases/strict.json) |
| Partial information and conditionally safe keyed retries | [Partial](cases/partial.json), [overlap](cases/overlap.json) |
| All 64 possible states of six submissions | [Frontier](cases/frontier.json) |
| Shortest failure schedules for five unsafe variants | [Replay files](replays) |
| Eight inputs, 22 provider histories, eight schedules, six controls | [1,056 raw observations](results/matrix.csv) |
| Fenced tasks, safety and fair settlement | [Virtual time](checks/fence_tests.blood), [model checking](checks/model_tests.blood) |
| Independent terminal-action and query-price search | [Small oracle](examples/belief_tests.blood), [weighted inventories](examples/oracle_tests.blood) |

A [closed two-run example](examples/cohort.blood) checks the actual roster after each handoff. Both runs start together. At tick 3 the new generation owns both residuals. The old workloads would finish at ticks 12 and 17 under pinning. Run `blood run examples.main -- cohort` or inspect the [recorded decisions](results/cohort.json).

In the 100-tick stress matrix, Passage produced zero duplicate acceptances. It left 90 of 176 runs unfinished, including 87 explicit holds. Manual direct lookup left 97 unfinished. Pinning left 59 while executing only the original obligations. Ten of those 59 already had every provider effect but lacked worker confirmation. The last observed release among runs that released their old worker was at tick 4 for Passage, 12 for manual lookup and 33 for pinning. These matched simulations include censored runs. Fleet shutdown requires a separate roster check. The [evaluation](docs/evaluation.md) gives denominators, costs, failures and the stronger fixed-set control.

## Use it as a package

[The core](passage/package.blood) declares zero host capabilities. Add the `passage` directory to a Blood workspace. The CLI, disk example, workload definitions and verification suite live in separate members. Only the test suite fetches Blood’s official `verify` library.

```blood
namespace consumer

pub fn migrate(request: passage.Request) -> passage.Session fails { passage.Invalid } {
    let checked = passage.compile(request)?
    passage.start(move checked)
}
```

You can also compile the migration into a temporary Blood module. The [generated GPU module](examples/gpu_image.blood) is built and compared with the portable program in the test suite.

```sh
out/passage emit cases/gpu.json > out/gpu_image.blood
cmp out/gpu_image.blood examples/gpu_image.blood
```

Link that module in a host with the core dependency. Calling `passage_image.bind(trusted_request)` checks for drift and validates the embedded instructions without running the optimizer. The module contains the source history. Keep it under the same access controls as the journal.

The [input and hosting contract](docs/contracts.md) covers effect identity, old history, gate revisions, questions, `Port` and `Ledger`. [Recovery](docs/recovery.md) covers durable storage, externally validated findings, new epochs and the closed-roster retirement check. See the [validation record](docs/acceptance.md) and [contributor instructions](CONTRIBUTING.md) for the release checks.

## Boundaries

Passage models two finite, single-occurrence effect DAGs. It accepts up to 32 effects, six unresolved sends and 12 binary probes per run. It requires authentic provider statements, durable intent records, exclusive ownership, working generation fences and stable payload identities. A missing or inconsistent fact can prevent automation. The compiler does not transform arbitrary worker source, prove an external API truthful or operate a production GPU cluster. Blood itself is pre-alpha.
