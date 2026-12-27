# Working on Passage

Use the compiler pinned in [workspace.blood](workspace.blood). Keep implementation, fixtures that generate examples, and tests in Blood. Generated JSON, CSV and HTML are data artifacts.

## Local checks

```sh
blood pkg fetch
blood --frozen check
blood --frozen test
blood --frozen lint
mkdir -p out
blood --frozen build passage_cli.main -o out/passage
blood --frozen build queue_demo.main -o out/queue
```

Let Blood choose the engine for the complete suite. VM fibers use deterministic virtual time. Forcing them through the native engine is refused. The separate native checks exercise files, services and the model checker.

```sh
blood test checks/concurrency_tests.blood --engine vm --seeds 0:16
blood test checks/fence_tests.blood --engine vm
blood test checks/model_tests.blood
blood test examples/belief_tests.blood
blood test queue/disk_tests.blood
```

To change a workload, edit the typed constructor and regenerate its JSON from the root.

```sh
blood run examples.main -- gpu > out/candidate.json
out/passage explain out/candidate.json
out/passage verify out/candidate.json
```

Check the candidate before replacing any existing record. For the GPU case, also regenerate the typed module with `out/passage emit out/candidate.json` and compare it to `examples/gpu_image.blood`. Keep input indexes stable in the [comparison data](docs/evaluation.md). If a change affects the benchmark or replay semantics, intentionally regenerate the corresponding files and explain the changed observations.

## Review discipline

A change to the optimizer must pass the tiny exhaustive oracle and the lower-bound verifier. Extend both when extending the grammar. A checker must never depend on the optimizer’s conclusion for safety. A new service adapter should survive an ambiguous append, a stale response, an old generation attempting dispatch, and loss after provider commit. Include the smallest replay that discriminates a fix from the previous implementation.

When reporting a bug include the Blood version, a sanitized request, command line, expected result and shortest reproducible trace. Remove private identifiers, payloads, live evidence references and credentials. Treat run journals as sensitive operational data. Do not post a private production log.

Contributions are under the [MIT license](LICENSE). This is an experimental local package. There is no hosted control plane or automatic release process.
