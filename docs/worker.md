# Drive an installed worker

The host controls the network, receipts, approvals, leases and durable provider identity. The [Blood driver](../cmd/worker.blood) handles write-before-send, replay and correlation. It accepts **one installed journal** or **one installed run inside a rollout**. Use a single authoritative storage path. Treat worker streams and journals as confidential.

```sh
out/passage status request.json journal.json
out/passage worker request.json journal.json
out/passage rollout worker roster.json ledger.json GPU-38
```

Choose one worker invocation for a given installation. In a fleet, `rollout json` gives each target's current progress. In a standalone journal, `status` is read-only. An outstanding prepare is reported as `recover`. Neither exposes a new submission right.

## Reproduce a process interruption

Start from the four installed jobs in [the rollout walkthrough](operations.md#four-runs-one-upgrade), **before** feeding any worker scripts. Use the shell variables from that walkthrough.

```sh
$P rollout worker "$F" "$L" GPU-38 < cases/rollout/worker-38.jsonl
$P rollout status "$F" "$L"
```

The fixture supplies a new budget approval, a lost acceptance and a final inspection. Locate the two dispatches for `gpu`. Their IDs differ. Their attempt and stable key agree. Neither the old reservation release nor the new publication approval disappeared.

For an interrupted host, use a fresh, still installed GPU-37 in that same rehearsal.

```sh
$P rollout worker "$F" "$L" GPU-37 < /dev/null
$P rollout status "$F" "$L"
$P rollout worker "$F" "$L" GPU-37 < /dev/null
```

Both calls intentionally exit 4. The first publishes a submission for `collect`, whose intent has been persisted. It cannot know whether a live host performed it. The second persists recovery and asks to inspect that attempt. Inspect the real provider before answering. The original fixture will no longer be correlated after this interruption. See [the independent two-file queue](recovery.md#two-independent-durable-files) to lose an acknowledgement after a real local provider commit.

## JSON Lines protocol

Use UTF-8. Read exactly one complete JSON object from stdout at a time. When it contains `command`, authenticate and execute that one operation under the lease. Write one compact receipt followed by a newline on stdin. Do not pipeline replies, parse stderr as a protocol stream, or treat fixture evidence as authority. Replies are limited to 8,192 bytes per line. Input fields are exact. Decode integer revisions and epochs as unsigned 64-bit values.

| Dispatch field | Meaning |
| --- | --- |
| `protocol` | `passage-stdio/1` |
| `id` | Correlation ID for this whole envelope, including action and revision |
| `command` | `run`, `epoch`, `revision`, `action`, `key`, `provider`, `body`, `rule`, `probe` |
| `request` | SHA-256 of the compact typed request |
| `seal`, `installation` | References to the old fence and new committed ownership |
| `stable_key` | SHA-256 of a typed JSON array of run, provider, key and immutable body |
| `attempt` | Identity of this particular durable prepare, including its request, fence and installation. Empty for approval |
| `mode`, `recovery` | The effect contract the provider must actually enforce |

A receipt contains exactly `id`, `result` and `evidence`. Echo the dispatch ID verbatim. Use a 1–128 character evidence reference in the [token alphabet](contracts.md#workflow-versions) for a durable authenticated fact. A digest checks identity. It conveys no authority. Bind the provider to the correct tenant outside Passage. The stable key must select the same logical occurrence used by the original worker. If an existing system has another key scheme, map to its original key. Changing the deduplication namespace on upgrade can duplicate work.

| Action | Allowed response | Consequence |
| --- | --- | --- |
| `approve` | `grant`, `deny` | Confirms this rule on this effect or holds the run. A different version of a rule needs a fresh grant |
| `submit` | `accepted`, `lost` | Records a definitive acceptance or moves to inspection |
| `inspect` | `found`, `absent`, `unknown` | Final findings require `recovery=final`. A final absence must exclude every late acceptance of the interrupted attempt |
| Any above | `retry`, `crash` | Records the interruption. A submission becomes an inspection. Repeating an approval or inspection must be safe at the host |

An inconclusive inspection allows another attempt only for a keyed submit-or-return contract. A single-shot attempt holds. A grant is never inferred from a timeout. The host must suppress duplicate delivery of a single-shot dispatch, keep the original request and fence valid and stop if a grant is revoked.

| Last output | Exit | Action |
| --- | ---: | --- |
| `complete` | 0 | All modeled effects confirmed |
| `paused` | 4 | EOF or a bounded slice. Check progress and restart under the same lease |
| `reconcile` | 3 | Read the reason and possible review envelope |
| I/O error on stderr | 1 | Reopen authoritative storage and inspect the last external effect |
| Rejected input on stderr | 2 | Inspect status. A prior intent or another valid prefix may already have been committed |

A process handles at most 1,024 additional records per slice. A deliberate pause happens before prepare when there is insufficient room for the pair of records. An unexpected interruption between intent and the first byte of output is inherently ambiguous. The driver conservatively recovers by inspection even if the host never received a line.

## Late final inspection

An installed, uncertain single-shot attempt with a final recovery contract can receive an authoritative late inspection. Obtain the `review` envelope in `status`, or in the installed run's `target` object from `rollout json`. Verify the exact attempt, copy the **review ID** and supply `found` or `absent` plus its durable evidence reference in a receipt file.

```sh
out/passage resolve request.json journal.json final-receipt.json
out/passage rollout resolve roster.json ledger.json GPU-38 final-receipt.json
```

The original unknown record remains. The resolution is one additional record. A stale ID, replay after resolution, denial, opaque inspection or pre-install hold cannot be overridden this way. If a write may have succeeded, check status again. Pre-install findings use a [different operation](operations.md#resolve-a-pre-install-hold).

## Durability and ownership

A standalone worker holds its journal's advisory lock. Rollout workers hold a per-request lock and acquire the shared ledger lock only during compare-and-append. Each checkpoint validates the live predecessor, one new record, the original installation prefix and every other job. The writer uses stable atomic replacement and exact typed readback. Different local workers can progress independently while waiting on their hosts. Only cooperative writers on the same trustworthy filesystem are covered. A rollback to an older valid file, competing copies, untrusted directory, lease loss, or forged records are outside the guarantee.

The CLI reserves up to three 2,048-byte records for an interrupted intent, an inspection and a possible resolution. It charges all active reservations on every write to a fleet. This protects the recovery path at the file limit. It cannot guarantee free disk space, health of the filesystem or room for unbounded retries and future jobs.

For an embedded host, see [Session.dispatch, intent and receive](../passage/worker.blood) and [checkpoint](../passage/rollout.blood). Persist any recovery marker before output, persist intent before submit, and compare-and-append each reply before issuing the next command. Discard an in-memory session after ambiguous persistence. `Port` and `Ledger` provide the lower-level Blood service interface.
