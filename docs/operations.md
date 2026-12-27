# Move a running fleet

Use this guide for a batch of related workflows. The examples below run offline. The files in [the rehearsal](../cases/rollout) contain invented provider and installation receipts for those exact four runs. They cannot establish anything about another deployment.

Start with the [contract](contracts.md). A host must own the old-generation fence, provider evidence, target installation and admission barrier. Passage compiles and checks the migration, records acknowledgements and exposes an exit code for the retirement decision. It has no permission to change a queue, stop a process or route traffic.

## Four runs, one upgrade

From an extracted binary release or after building the CLI, use a fresh private directory.

```sh
umask 077
D=$(mktemp -d)
P=out/passage
F="$D/roster.json"
L="$D/ledger.json"
$P roster cases/rollout/template.json cases/rollout/runs.jsonl close-19 > "$F"
$P rollout plan "$F"
$P rollout init "$F" "$L"
$P rollout work "$F" "$L"
```

The roster has two lost acknowledgements, one training job that has yet to be sent, and one accepted job. `close-19` is the rehearsal's assertion of an exhaustive closed census. Omit it if admission is open. Preflight runs the planner on every request before creating the ledger. Initialization refuses to overwrite an existing ledger.

```sh
for i in 0 1 2 3
do
    B="cases/rollout/batch-$i.json"
    $P rollout preview "$F" "$L" "$B" || break
    $P rollout apply "$F" "$L" "$B" || break
    $P rollout report "$F" "$L" > "$D/step-$i.html"
done
$P rollout gate "$F" "$L" > "$D/retirement.json"
```

| Applied batch | Installed | Outstanding | Retirement gate |
| --- | ---: | --- | --- |
| Initial state | 0 | Four fences | Keep |
| [0](../cases/rollout/batch-0.json) | 0 | Two lookups, two installations | Keep |
| [1](../cases/rollout/batch-1.json) | 2 | GPU-37 can install. GPU-38 has an unavailable probe | Keep |
| [2](../cases/rollout/batch-2.json) | 3 | A final negative for GPU-38 permits a handoff | Keep |
| [3](../cases/rollout/batch-3.json) | 4 | Target work remains, including budget approval | Retire |

`gate` prints the checked dashboard as JSON. Exit 0 authorizes release of the old generation within the model. Exit 3 means keep it. Exit 1 is I/O failure and exit 2 is invalid input. Treat **every nonzero exit** as blocking. Read a fresh gate under deployment control. A copied report cannot authorize an operational change.

The target can own a pending obligation, a request for approval, or an explicit hold. To finish the four runs, feed the simulated host's replies to the [worker](worker.md). They are bound to the exact fixture installations above.

```sh
for i in 37 38 39 40
do
    $P rollout worker "$F" "$L" "GPU-$i" < "cases/rollout/worker-$i.jsonl" || break
done
$P rollout status "$F" "$L"
$P rollout report "$F" "$L" > "$D/completed.html"
```

Expect four completions. GPU-38 requires `budget-v2` and recovers another lost reply by inspection. GPU-39 needs the owner rule as well. GPU-37 and GPU-40 start with collection. Reopening a completed worker returns the terminal result without dispatch.

## Bring your own inputs

Supply a full [Fleet](../passage/fleet.blood) object with `barrier` and `runs`, or expand a [template](../cases/rollout/template.json) with one [JSON Lines record](../cases/rollout/runs.jsonl) per run. Each line contains `run`, `epoch`, `payloads` and `history`. A payload binding has `key` and `body`. It changes that occurrence in both definitions and the contract. Historical sends must already name that payload. Unbound keys keep the template's identity.

For a Temporal Activity export, [map an open execution first](temporal.md). A mapped request can be one member of `runs`. Use a unique run namespace and the same old and target version pair for the whole roster.

Keep the original roster immutable. The ledger stores a SHA-256 identity derived from compact typed JSON. Every batch has a roster digest, expected revision and nonempty entries. `rollout work` prints unfilled proposals. A host can submit any subset of the indicated jobs. The actual checks bind each entry to run, epoch, request digest and seal. A batch may combine independent jobs and may contain multiple distinct probe readings for a sealed run. For any one run keep fencing, readings, manual findings and installation in separate transactions.

| Entry action | What the host must establish | Fill in |
| --- | --- | --- |
| `seal` | No old sender, retry, buffered request or delayed network delivery can change the relevant facts. Validate the old log at this fence | `sealed` and a unique durable fence reference |
| `ask` | The named predicate at that exact seal. A nonfinal negative counts as unavailable | `yes`, `no` or `unknown` and a reference |
| `install` | The exact offered residual and ownership transfer committed durably and exclusively | `installed` and the target's commit reference |
| `finding` | A reviewed, definitive provider statement about the original open occurrence | `found` or `absent` and its evidence reference |
| `close` | The exact roster includes every old-version run and no new one can be admitted | `closed` and the admission barrier reference |

Never auto-fill the blanks from simulator output. The `subject` of `install` is the SHA-256 of the canonical offered journal. Retrieve the proposed journal for the host to install before acknowledging it.

```sh
$P rollout offer "$F" "$L" GPU-38 > "$D/offer.json"
shasum -a 256 "$D/offer.json"
```

This command only works while the run is ready to install, for example immediately after batch 2. Check the digest against the work entry. Have the deployment authority persist that exact residual, commit the new owner and suppress the old one. Keep dispatch gated until the installation acknowledgement has been recorded and the authoritative worker journal is available. If the host crashes between its own commit and `apply`, inspect the installation by run, epoch and digest. Reuse the original receipt. Never initiate a second installation from silence.

**An installable run's evidence is frozen at the end of that transaction.** Include all desired observations together. A later, cheaper answer could otherwise change the retained support after the host committed an earlier offer. Passage rejects that update. If a new fact contradicts the frozen evidence, stop dispatch and investigate the provider or the fence. No receipt can repair a false premise.

If only other runs or the admission barrier advanced before you could record confirmed installations, keep just the externally confirmed installation entries from the stale batch. Verify those commits before using this read-only command.

```sh
$P rollout rebase "$F" "$L" "$D/confirmed.json" > "$D/rebased.json"
$P rollout preview "$F" "$L" "$D/rebased.json"
$P rollout apply "$F" "$L" "$D/rebased.json"
```

Only the batch revision changes. The command checks every intervening transaction, rejects a touched run and verifies the original receipts and journal digests against the current state. It never installs anything. Check the ledger first for an earlier successful commit. For a whole batch already recorded, reapply its exact original bytes.

Use `preview` to check a completed batch against the current ledger. The local transaction validates the entire batch or leaves it unapplied. Exact replay of a committed revision is a no-op even after target progress. A different batch at that revision fails. After a lost write acknowledgement, reopen the file and inspect the last committed operation before deciding to redeliver. The advisory lock serializes cooperative writers to the same path. The ledger cannot enforce atomicity in an external control plane.

The dashboard's `cost_spent` sums every recorded probe attempt, including outages and later restoration. An assessment's `cost_attempted` prices each distinct entry in its current snapshot once. `support_cost` prices the minimal retained evidence. `worst_additional_cost` assumes the currently available questions answer. [Contingency policies](evidence.md) price failed questions explicitly.

## Resolve a pre-install hold

If a probe was unavailable, `work` may request a backup or a restored reading. Replace an `unknown` only with a conclusive answer at the same seal. A duplicate outage or a change to a definitive answer fails. Authoritative readings from other declared probes may also arrive before the planner requests them.

For a blind single-shot attempt with a `final` recovery contract, obtain a seal, then use the review form.

```sh
$P rollout findings "$F" "$L" GPU-38 > "$D/review.json"
```

Use this only while the run is sealed, uninstalled and blocked on evidence. It is an alternative at the hold after batch 1. For each retained line, the host must verify the effect, provider, payload and old attempt against the referenced request. Remove redundant lines. A valid batch must leave at least one transferable history and imply **every earlier definitive reading**, including aggregate thresholds. A merely compatible subset of findings can forget a correlation, so it is refused.

Passage appends the findings to the effective history, increments that one epoch and requires a fresh seal. The original roster, receipt stream and other workers' progress remain intact. A restored ordinary probe requires no such generation change. Opaque attempts and historical policy failures cannot be waived. Post-install `resolve` has [separate, narrower rules](worker.md).

## Close admission and audit

If admission was open initially, use `rollout closure ROSTER STATE` to request a one-entry batch. The empty run and zero epoch denote the whole census. Apply it only after an external, auditable admission fence and an independent census confirm the roster still exhausts the old version. If any old runs are missing, keep the old version available. This ledger cannot add or silently forget runs.

`rollout effective ROSTER STATE` exports the checked versions of all requests and the effective barrier. `rollout request`, `snapshot` and `export` take a run ID as the last argument. They return its current definition, evidence and installed journal respectively. For a second retirement check, use `drain` on the effective roster with every installed journal. Never drive a detached copy in parallel with the authoritative ledger.

## Capacity

A rollout supports up to 4,096 distinct runs, subject to a 64 MiB limit on each roster, batch and state file. Single-request inputs and the JSON Lines intake are bounded at 8 MiB. A full readback and validation happen on writes. The CLI rewrites one ledger per checkpoint. Smaller independent cohorts reduce contention, but retirement across cohorts needs a complete cross-cohort census and every corresponding handoff. The host is responsible for consistent storage and coordination. Use the [library ports](contracts.md#implementing-the-ports) for a transactional deployment or high write rates.
