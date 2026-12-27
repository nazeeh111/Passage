# Reproduce the acknowledgement gap

Run from the workspace root with Blood 0.0.24. If you have the prebuilt macOS archive, skip the build commands. These commands operate on local sample files. Use a new directory so another rehearsal cannot be overwritten.

For the host-driven JSON Lines loop, see [the worker protocol](worker.md). For multiple runs, see [the rollout walkthrough](operations.md). This page shows the lower-level queue, journal and one-off reconciliation paths.

## Two independent durable files

```sh
mkdir -p out
blood build queue_demo.main -o out/queue
out/queue seed cases/gpu.json out/run-a 1
out/queue seed cases/gpu.json out/run-b 3
cmp out/run-a/worker.json out/run-b/worker.json
out/queue interrupt cases/gpu.json out/run-a cases/grants.json
```

The last command deliberately exits with status 75 after the provider commits and before the worker receives its reply. Run the next commands separately if your shell stops on errors.

```sh
out/queue finish cases/gpu.json out/run-a cases/grants.json
out/queue finish cases/gpu.json out/run-a cases/grants.json
```

The first restart must inspect GPU, recover its existing receipt and submit the three remaining effects. The second is a terminal replay with zero additional submissions. In both cases the final queue has four new calls and five receipts including the original stage. The queue file and worker journal use separate stable replacements. The example queue refers to immutable receipt rows by a bounded identifier, reserving every imported receipt before it allocates a new reference. The driver holds the run lock for the session. This tests process loss between commits, with no remote provider or paid compute.

Now finish the other history, seeded with mask 3.

```sh
out/queue finish cases/gpu.json out/run-b cases/grants.json
```

The worker’s initial bytes are identical in both runs. The second provider already has the GPU receipt. It should see three new calls, five total receipts and no new GPU submission. The simulated grants file is scoped to this run and epoch. Removing a required grant denies the matching command in a new rehearsal.

## Driving a journal directly

```sh
blood build passage_cli.main -o out/passage
out/passage compile cases/gpu.json > out/gpu.program
out/passage check cases/gpu.json out/gpu.program
out/passage open cases/gpu.json out/gpu.program out/manual.journal
```

The CLI emits the next command in a status record. A trusted adapter returns a JSON object with the exact `command`, a `result` from the table and a nonempty `evidence` reference. Save each response separately. Only supply real, authorized observations when working outside these examples.

```json
{
  "command": {
    "run": "GPU-37", "epoch": 19, "revision": 0,
    "action": "seal", "key": "", "provider": "",
    "body": "", "rule": "", "probe": ""
  },
  "result": "sealed",
  "evidence": "barrier-19"
}
```

```sh
out/passage record cases/gpu.json out/manual.journal cases/seal.json
out/passage resume cases/gpu.json out/manual.journal
```

| Command | Response | Meaning |
| --- | --- | --- |
| seal | sealed, unknown | Earlier writers are excluded or the cut must be held |
| ask | yes, no, unknown | A final predicate answer selects one branch. Missing evidence holds |
| transfer | installed | Atomically commit the residual and its new owner |
| approve | grant, deny | Confirm this exact rule or stop |
| prepare | prepared | Persist an intent before publishing a submission command |
| submit | accepted, lost | Acknowledged or uncertain provider outcome |
| inspect | found, absent, unknown | Recover a receipt, establish final absence, or follow the retry contract |
| complete, reconcile | none | Normal dispatch stops. Only a final unresolved inspection can receive a separate late resolution |

Use `status` for read-only inspection. Use [`resolve`](worker.md#late-final-inspection) with the exact review envelope for a later definitive inspection of a held target attempt. For a sealed program that has yet to transfer, [`observations` and `assess`](evidence.md) can recover from an unavailable question while retaining the original log.

A crash or a retry is also accepted at any nonterminal phase. From submit, either leads to inspection. On restart, `resume` consumes an exposed submit by persisting a crash marker. It will never print the same prepared submit again. A late reply for the earlier revision is rejected. A preexisting journal is never overwritten by `open`. The CLI uses bounded regular-file reads, a sibling advisory lock and stable atomic replacement with readback. Use a private directory on a filesystem with reliable local locking and durable rename. On an I/O error, read the authoritative log before retrying. Do not fork copies of that log as competing dispatchers.

## Reconciliation and a new cut

A pre-transfer evidence hold is a request for an external fact. `advise` shows minimum sets of direct receipts. For [the blind case](../cases/blind.json), the following sequence opens a separate journal and records the same seal reply, producing a hold. A queue operator might then retrieve the following fixture.

```json
[
  {
    "run": "GPU-37", "epoch": 19, "seal": "barrier-19",
    "key": "gpu", "body": "train-a100-r17", "provider": "queue",
    "result": "found", "evidence": "queue-receipt-341"
  }
]
```

```sh
out/passage compile cases/blind.json > out/blind.program
out/passage open cases/blind.json out/blind.program out/blind.journal
out/passage record cases/blind.json out/blind.journal cases/seal.json
out/passage reconcile cases/blind.json out/blind.journal cases/findings.json > out/revised.json
out/passage explain out/revised.json
```

The command validates bindings and joint consistency with earlier probe answers. It produces a revised **candidate** request with a higher epoch. It never mutates the original journal, reopens a transferred run or asserts authority to change the lease. Require provider authentication and exclusive adoption of the new request. No old receipt means no `found`. A missing receipt does not justify `absent` unless the provider proves final exclusion. Contradictory facts, wrong payloads, reused evidence in one batch and opaque contracts fail closed.

Historical policy violations, revoked approvals and post-transfer opaque uncertainty require an external decision under the current owner. Never clear a hold by editing a completed journal in place.

## Retire a worker generation

A roster is an object with `barrier` and an array `runs` of trusted requests for one version pair. The host provides a reference to the admission barrier only after no more work can enter the old generation. An empty barrier keeps admission open.

```sh
out/passage fleet cases/roster.json > out/programs.json
out/passage drain cases/roster.json out/run-a/worker.json
```

The result separates outstanding ownership, transferred runs, unresolved holds and unfinished obligations. Missing journals count as outstanding. Wrong versions, stale epochs, duplicate journals and foreign runs are rejected. `may_retire` is true only for a nonempty, closed, fully transferred roster. Its value is conditional on host-provided completeness and authentic records. Mutually exclusive simulated histories of a single run never form a real roster.
