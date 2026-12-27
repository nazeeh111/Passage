# Input and hosting contract

The input is one concrete run at a proposed upgrade cut. Start with [the typed Blood constructors](../examples/cases.blood) or [the exact GPU JSON](../cases/gpu.json). The library’s constructors and the JSON representation have the same fields. Wire records require every field, including empty arrays. Unknown fields, duplicated fields, malformed UTF-8 and trailing data are rejected. The parser accepts different field orders.

## Workflow versions

| Field | Meaning |
| --- | --- |
| `run` | Immutable identity within the tenant and provider namespace |
| `epoch` | Positive generation proposed for the exclusive migration lease |
| `policy` | `prospective` or `strict` as defined in [the model](model.md) |
| `old`, `next` | Distinct version strings and lists of steps |
| `contracts` | Exactly one provider contract per key in the union |
| `history` | Ordered and complete old-worker events for this run |
| `probes` | Capabilities available at the sealed cut |

A step has a display `name`, a stable `key`, a `body` identity, an `after` array of prerequisite keys and a `gates` array of approval IDs. Each list of dependencies references the same version. Names are unique inside a version. All identifiers are 1 to 128 ASCII letters, digits or characters from `-_.:/`. Put a reference to immutable content in `body`. Do not put credentials or job payloads in the record. A run and key identify one occurrence, even when later versions rename it. Never recycle an occurrence after an effect has been accepted.

An effect is complete when the provider’s stated terminal fact is true. For `gpu` that is admission to the queue. For `collect` that is the existence of the completed artifact. Production adapters need to return or recover the corresponding result from stable identity. A downstream job cannot assume that submission implies completed training.

## Effect contracts

| Field | Host obligation |
| --- | --- |
| `key` | Unique logical effect inside the run |
| `provider` | Authority that controls acceptance for this identity |
| `body` | Exactly matches this effect in both versions |
| `mode = single` | Repeated acceptance may create extra work. Never retry from silence |
| `mode = keyed` | An atomic submit-or-return operation deduplicates across crashes, generations and the entire retry window |
| `recovery = final` | The adapter can authoritatively close an individual prepared attempt or produce an independently verified historical finding |
| `recovery = opaque` | A new inspection has no final answer. Single-shot uncertainty stays held |

A stable provider key binds tenant, run, provider, effect and exact payload. Keep it unchanged across worker generations, journal revisions and network attempts. Persist the result or a recoverable reference with the provider’s acceptance. If a provider forgets keys after 24 hours, a 48-hour migration cannot declare that provider keyed unless another enforced guarantee covers the gap.

The automatic questions for **old attempts** are listed explicitly in `probes`. Recovery after a **new prepared attempt** can have a richer transaction handle. The flag `final` alone does not declare an automatic old-log lookup. A human can also obtain a final provider finding during reconciliation.

A probe contains `name`, one or more distinct old `keys`, a `threshold` from 1 through the number of keys, and a positive integer `cost`. Its answer is yes iff at least that many of the named effects were accepted at the sealed cut. A singleton is a status query, threshold one is a disjunction, and threshold equal to the set size is a conjunction. Multiple providers require one consistent snapshot. Omit unavailable instruments. A stale, partial or eventually consistent negative is **unknown**. It must never be encoded as no.

## History

Each event has `kind`, `key` and `value`. The source adapter validates provider evidence and approval identity before import. The parser validates structure and replay consistency.

| Kind | Value | Transition |
| --- | --- | --- |
| `grant` | Old rule ID | Activate a scoped approval |
| `revoke` | Live old rule ID | Withdraw that approval from future sends |
| `send` | Exact body identity | Open an attempt after prerequisites and gates |
| `timeout` | Diagnostic reference | Leave that attempt open |
| `ack` | Unique durable receipt reference | Record completion and close the attempt |
| `absent` | Final negative evidence reference | Close without acceptance, allowing another attempt |

A contract can appear in each version at most once. The log accepts repeated sends only after a definitive absence. It cannot represent arbitrary concurrent sends of the same logical key. Importers must normalize duplicate delivery of the same log entry, preserve order and reject histories with gaps. The one-bit argument assumes that there was no unrecorded send before the first recorded intent.

## Embedding the library

The reusable package is the [passage directory](../passage/package.blood) with zero host capabilities and no dependencies. Add that folder as a member of your Blood workspace and declare a dependency in the consuming member.

```blood
Package {
    name: "consumer"
    deps: [Dep { name: "passage", caps: [] }]
}
```

Use a pinned copy of the library source. Blood can also consume a tagged Git repository with `path: "passage"`. The workspace’s other members are for the CLI, examples and tests. The official `verify` dependency is test-only. A consumer can also put the following entry in its `deps` array and use `blood pkg lock` to record the resolved commit and package hash.

```blood
Dep {
    name: "passage"
    source: .Git {
        url: "https://github.com/nazeeh111/Passage.git"
        tag: "v0.2.0"
        path: "passage"
    }
    caps: []
}
```

Keep the resolved lockfile under version control. Use `blood pkg fetch` to retrieve it and `blood --frozen check` to check a locked consumer.

```blood
namespace consumer

pub fn plan(text: str) -> str fails { passage.Invalid } {
    let r = passage.decode<passage.Request>(text)?
    let b = passage.compile(r)?
    passage.json(b.program())
}

pub fn validate(trusted: passage.Request, wire: str) -> passage.Bridge fails { passage.Invalid } {
    let p = passage.decode<passage.Program>(wire)?
    passage.load(trusted, p)?
}
```

A program embeds a copy of its source to make offline inspection easy. Compare it with a separately trusted request. Accepting a program’s own input as authority defeats drift detection. Contract-order bits identify effects from least significant upward. In the GPU case 1 means stage and 3 means stage plus GPU. A transfer’s `order` contains zero-based contract indexes. The `ensure` mask identifies mixed keyed acceptances. A reconciliation’s reason bits are 1 for insufficient evidence, 2 for historical policy, 4 for cyclic residual obligations and 8 for deviation from a guarded path. Preserve 64-bit unsigned integers through every JSON transport. A double-precision JavaScript number can lose bits from a belief mask.

## Compiling a one-use module

`passage.emit(checked_bridge)` emits typed Blood constructors and a single entry point, `passage_image.bind`. It contains the request, predicates, residual schedules and conflict witnesses. It calls the same translation validator as `passage.load` with a separately supplied request. It does not contain a JSON string to interpret or a call to the optimizer. Keep one generated module in a package under that namespace, or choose separate namespaces for multiple deployments. For a run with a very long history, the portable JSON representation is more compact.

Validate the cost certificate at build time when price matters. Treat a module as sensitive and temporary. Once the full journal is persisted and the target can restore it, the host can remove the generated module. Archive trusted evidence according to the workload’s retention policy.

## Implementing the ports

[The two services](../passage/services.blood) separate the adapter from the compiler. [The disk example](../queue/provider.blood) shows the provider and [checkpoint store](../queue/store.blood) using separate files.

1. Acquire an exclusive lease and bind it to the trusted request and authoritative journal. Serialize drivers across all dispatchers for that run. A local file lock protects the example only.
2. `Port.perform` must fence all older writers, including in-flight requests, before returning `sealed`. Either they committed into the sealed snapshot or they can never commit. Preserve the snapshot across retries. Close intake to the generation separately before testing fleet retirement.
3. Verify each returned observation against the command, rule, probe, lease and provider. Never issue side effects in the transfer acknowledgement. The durable installation happens in `Ledger.append`. The host may release the old worker for the run only after that record commits.
4. `Ledger.append` must compare the expected revision, validate source binding and commit the reply and ownership change atomically. A successful prepare must be durable before submit. If a write or its response fails, discard the session. Reload authoritative bytes and call `passage.recover`. The next service tick flushes a synthetic crash marker when needed. If you already persisted that marker yourself, reload the persisted prefix before handing it to the service driver.
5. A host driving `Session.record` directly must persist the entire prefix, including any synthetic restart marker, before exposing or acting on a new command. Correlate responses to already-issued commands with `passage.answer`. A copied or stale interpreter is never a lease.
6. Run under an immutable approval snapshot. If revocation can race dispatch, the provider must check the policy fence on every acceptance. Otherwise stop on revocation and commission a new cut.

No credential handling, cloud calls, authorization service, cryptographic evidence verification or external worker shutdown is bundled. Deployment correctness depends on implementing these obligations in the host.

## Choose a library entry point

| Task | Blood API |
| --- | --- |
| Compile and validate a complete adaptive program | `compile`, `load`, `prove_price`, `check_price` |
| Characterize changes and missing evidence | `impact`, `advise`, `fanout` |
| Translate a Temporal History object | `temporal_scan`, `temporal_draft`, `temporal_import` |
| Price permanent probe outages and check a policy | `harden`, `balance`, `budget`, `tradeoffs`, `route` |
| Process observed evidence | `snapshot`, `assess`, `stage`, `observations` |
| Run and recover | `start`, `recover`, `progress`, `Session.intent`, `Session.dispatch`, `Session.receive`, `resolve` |
| Manage a cohort | `ingest`, `begin_rollout`, `work`, `advance`, `offer`, `rebase_installations`, `dashboard`, `handoff`, `checkpoint`, `drain` |

Use `Cut.enumerated()` to distinguish an exhaustive small cut from a factored guard. A guarded session intentionally exposes an empty world vector and `advise` reports `available=false`. Use `assess` for guidance and keep the entire journal for recovery. `emit` only generates a deployable module for a whole tree.

Program format `passage/1` retains the original small-program layout. The new `passage-guarded/1`, `passage-rollout/1`, `passage-contingency/1` and `passage-stdio/1` formats have separate roles. A priced contingency table and a dashboard are advisory. Neither is executable transfer authority. Persist the trusted request independently of the journal and pin the release that produced your deployment. A new compiler that changes tie-breaking, canonical encoding or stage construction can change the installation digest. Verify compatibility against stored evidence before upgrading a driver.
