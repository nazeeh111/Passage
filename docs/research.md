# Design lineage

Investigated 26–27 December 2026. These are points of comparison and sources of design constraints. The experiments in this repository run Passage’s own models. They make no performance claims about the systems below.

## Durable execution and deployment

[Temporal’s worker guidance](https://docs.temporal.io/best-practices/worker) describes pinned execution on the version that started it. [Restate’s deployment protocol](https://docs.restate.dev/services/versioning) keeps existing invocations on their original deployment as new requests move forward. [DBOS’s architecture](https://docs.dbos.dev/architecture) separates durable workflow execution from steps and describes versioning across deployments. These are sensible baselines. An old worker can continue to make progress without a state conversion, but the last long-lived run can delay retirement. Passage’s pin control even gets the same optimized evidence gathering as the upgrade.

[Camunda’s process migration documentation](https://docs.camunda.io/docs/components/concepts/process-instance-migration/) calls for an explicit mapping of active elements into a target definition. [Rinderle-Ma and Reichert](https://dbis.eprints.uni-ulm.de/id/eprint/675/) study what to do about running process instances that fail compliance with a new definition. Passage takes a deliberately narrow position. Engineers name the same logical effect across versions. The compiler derives what remains executable and can decline a transfer for one history while accepting another.

[Maraschi and Collina’s 2026 preprint](https://arxiv.org/abs/2607.13617) models upgrade risk using telemetry. That is useful for deployment decisions about a population. Passage asks a different, per-run question. Does **every** provider state consistent with the evidence justify this command? No frequency estimate over lost replies makes an unsafe branch acceptable.

[Durable Functions semantics](https://angelhof.github.io/files/papers/durable-functions-2021-oopsla.pdf) separates the programming model from executions that persist and replay orchestrations. Here the analogous separation is between a worker record and possible outcomes at a provider. A model of the worker alone would miss the acceptance race.

[Temporal's Worker Versioning announcement](https://temporal.io/changelog/worker-versioning-continue-as-new-worker-controller) also describes a migration boundary at Continue-As-New. [The upgrade guide](https://github.com/temporalio/documentation/blob/main/docs/production-deployment/worker-deployments/worker-versioning/upgrade-on-continue-as-new.mdx) describes input compatibility and the need for a workflow to reach a suitable step. Our pinning control holds a version until a run settles. It does not simulate every deployment mechanism provided by an engine. [Passage's importer](temporal.md) reads histories offline and never instructs Temporal to transfer ownership.

## External effects

The [AWS Durable Execution SDK guidance](https://docs.aws.amazon.com/durable-execution/patterns/best-practices/idempotency/) distinguishes repeated operations from the logical effect that survives recovery. [Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/) discusses client identifiers, changed intent and late requests. Passage requires a stable effect identity, a payload binding and a final answer at a fenced cut. The worker’s write-ahead intent alone proves none of those provider facts. In particular, a negative lookup made while an older send can still succeed is inadmissible.

[RIFL](https://web.stanford.edu/~ouster/cgi-bin/papers/rifl.pdf) illustrates why retried RPCs need stable identities and durable completion information at the point of execution. Passage requires that behavior from a keyed provider. Simply keeping an extra local table cannot make an unrelated queue implement it.

## Live updates and program synthesis

[Kitsune](https://www.cs.tufts.edu/~jfoster/papers/toplas-kitsune.pdf) uses explicit update points and state transformation. [Hayden’s dissertation](https://drum.lib.umd.edu/items/78841ca7-1403-4556-a4d2-467a7356edb3) motivates correctness conditions specific to the application. [Magill, Hicks, Subramanian and McKinley](https://suriya.github.io/papers/oopsla-2012.pdf) synthesize object transformations from executions of two versions. Passage turns the update point into a provider barrier and the transformed state into a checked residual schedule. It cannot infer a provider’s effect equivalence from matching names, timestamps or executions.

[Strong planning under partial observability](https://www.sciencedirect.com/science/article/pii/S0004370206000075) studies conditional plans that must succeed across multiple initial states. [Bertoli and colleagues](https://aima.eecs.berkeley.edu/~russell/classes/cs289/f04/readings/Bertoli%2Bal%3A2001.pdf) work over sets of possible states. [Golovin, Krause and Ray](https://proceedings.neurips.cc/paper/4073-near-optimal-bayesian-active-learning-with-noisy-observations.pdf) reduce adaptive testing to separating equivalence classes. Passage uses exact worst-case search over a small, noiseless menu. A missing answer has separate operational semantics. It cannot be treated as a noisy vote.

[Change Is the Only Constant](https://dsoko.de/publications/2022_Change-Is-the-Only-Constant-Dynamic-Updates-for-Workflows.pdf) studies when dynamic updates are safe in asynchronous workflows and exploits semantically nonessential changes. Passage requires explicit effect identities across versions and treats the uncertainty of a provider commitment as separate from the compatibility of code versions.

## Testing costs and contingencies

[Cicalese, Laber and Saettler](https://proceedings.mlr.press/v32/cicalese14.html) study decision trees optimizing worst and expected diagnosis cost together. [Trading off Worst and Expected Cost in Decision Tree Problems](https://arxiv.org/abs/1406.3655) explores how much one criterion can be relaxed to bound the other. This work motivates exposing a frontier. Passage uses a finite exact calculation with priced failed tests, potentially overlapping safe residual actions and a coverage constraint specific to each surviving instrument set. A balanced policy minimizes the unweighted sum over the fully specified scenario pairs. There is no empirical distribution of failures.

A central implementation choice is to verify every affordable competitor, including decisions absent from an emitted path. The allocation checker counts the possible unobserved outage sets separately from the optimizer. [The two-job oracle](../examples/balance_tests.blood) independently enumerates concrete histories and outages, while [the sweep](outages.md) looks for actionable differences on larger menus.

## What this project contributes

The original binary program joins four decisions in one executable object.

1. Compute the residual obligations forced by the old and new definitions, including old-only cleanup, a changed gate and a completed effect with a new name.
2. Identify which different provider histories can legally share a residual program. A durable keyed operation can erase an information requirement. An unmet approval can put it back. Different sets of worlds may share overlapping safe actions, so compatibility is represented as a conflict graph.
3. Reject exactly the unresolvable observation classes in this action language, then minimize worst-case evidence cost on the rest. Return witness pairs, an optimal fixed comparison set, and a minimum **additional** set of direct statuses for the instrument designer.
4. Check the generated decisions against the source, run them through a recoverable interpreter and audit the last handoff separately from the last completed run.

The contingency extension separates being unable to distinguish histories from an instrument being unavailable. It computes a coverage-preserving observation policy, refines it within a cost budget and verifies the evidence again when producing an executable. Large independent groups can instead supply one checked guarded handoff. These mechanisms and their validation constitute the design claim. It does not establish priority over all research on workflow migration, active learning or synthesis.

## Why Blood

The [Blood release](https://github.com/anomalyco/blood/releases/tag/v0.0.24) is pinned because this pre-alpha language changes quickly. The core asks for zero host capabilities. Services put provider calls and compare-and-append outside the compiler. Deterministic VM tasks test the order of acceptance and sealing. The [official verifier](https://raw.githubusercontent.com/anomalyco/blood/v0.0.24/pkg/verify/README.md) checks graph safety and temporal progress under stated fairness assumptions. The CLI also ships a standalone breadth-first explorer so replays need no testing dependency.
