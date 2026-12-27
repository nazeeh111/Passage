# What the compiler proves

## A lost reply

The worker shows a dataset receipt, an approval, a send of `train-a100-r17` and a timeout. Two providers can produce exactly that log.

| Provider history | Worker observation | Required action for a single-shot effect |
| --- | --- | --- |
| The request never reached the queue | Send, timeout | Submit after all applicable gates |
| The queue accepted it and the reply was lost | Send, timeout | Adopt the acceptance and wait for the output |

A deterministic function of the worker record must return the same action in both histories. Retrying duplicates one. Skipping strands the other. Randomization cannot make both error probabilities zero. Waiting or escalating is safe, but does not finish an automatic migration.

There are two different required actions. Any guaranteed resolution needs at least two distinguishable observations, hence at least one bit. The predicate “did the queue accept this run, provider, effect key and exact payload by the sealed cut?” attains the bound. A durable positive receipt establishes yes. No requires both authoritative absence and exclusion of all late old attempts. Silence, a current cache miss, an unfenced lookup, or the time since the last send cannot establish no. A usable attachment handle must be recoverable from the logical key. The bit is the **decision** requirement, not the number of bytes in a receipt.

A provider that atomically returns an existing result or creates it under the same stable identity can remove even that one-bit requirement. This is admissible only when its gates are live and every predecessor is confirmed at the handoff, including by a query on that path. A changed gate may require distinguishing the two histories again.

## Source semantics

The language is a finite, single-occurrence effect DAG. A workflow instance supplies two concrete versions, a run ID, one cut epoch, a totally ordered worker log, and explicit contracts. Every step in either version is an obligation. Jobs that can recur need different occurrence keys. The compiler accepts renames, reorders, additions and removals. It rejects an altered body under the same key. Termination of a job and acceptance of its submission are separate effects in [the GPU input](../cases/gpu.json).

Let D be the acknowledged effects, U the old sends with no final outcome, and K the union of both versions’ keys. Every possible provider acceptance set is D ∪ S for a subset S of U. This conservatively assumes independent outcomes. History validation requires an old send to follow acknowledged predecessors and live, scoped grants. An authoritative absence closes an attempt without completing its effect. A timeout leaves it open. A second simultaneous attempt or a send after an acknowledgement is malformed.

Every pending effect inherits the union of old and target predecessor edges and approval requirements. This preserves old-only cleanup and prevents a weaker target from waiving a promise. An approval is scoped to its effect and rule identity. A policy revision needs a new identity.

* **Prospective** applies the combined requirements to pending work. A completed effect stands, even when the target introduced a prerequisite later.
* **Strict** also requires evidence that the combined requirements were satisfied at the original send of each accepted effect. A later grant cannot repair an earlier violation. Incompatible histories require review.

For each world the compiler removes accepted work and topologically sorts the residual union. A cycle in that residual requires review. Each source version must itself be a DAG. A shared transfer carries the intersection of completions, a mask of uncertain but authorized keyed operations, and an order covering every other obligation once. The interpreter may select an independent ready action ahead of a blocked approval, always respecting the edges.

## Exact synthesis within the declared grammar

A question tests whether at least a declared number of its keys were accepted. Its integer cost is positive. All questions refer to one immutable snapshot. The program grammar is a finite binary tree whose leaves transfer one residual or require reconciliation. No effects run before transfer. No adaptive changes of the provider are permitted while learning.

1. Reject individually illegal worlds. Draw a conflict edge between a legal and an illegal world, and between two legal worlds if any differing acceptance lacks a keyed contract, an active grant or a predecessor confirmed in **both**. Two illegal worlds may share a hold.
2. Group worlds by their complete answer vectors. A group containing a conflict admits no common transfer. Hold that entire group and record a pair with the smallest Hamming distance within it. Rebuild the edges with these additional holds. The remaining choices transfer every world that any tree in this grammar could safely transfer, given truthful total answers.
3. For a belief B, set V(B) = 0 when it contains no edge. Otherwise minimize cost(q) + max(V(B₀), V(B₁)) over questions q with two nonempty children. Both children are smaller. Induction on belief size proves the minimax recurrence. Memoization and pruning by the best cost preserve the answer. Ties prefer fewer tests in the selected locally optimal subtrees, then source order.
4. For the fixed alternative, require at least one selected question that differs on each remaining edge. Enumerate all question subsets and minimize total price. This is the best fixed set after unavoidable quarantines.
5. For missing evidence, start from the original graph before grouping. For each incompatible pair that agrees on all declared questions, collect its differing keys. A hypothetical additional set of final singleton receipts must hit every such difference. Enumerating subsets of U gives all minimum-cardinality fixed additions. A greedy clique of mutually incompatible worlds inside one observation class certifies a lower bound of ceil(log₂(clique size)) additional binary observations. The bound can be loose. The direct-receipt minimum is exact. The advice never supplies an answer.

### Why pairwise checks suffice

If B contains two worlds with opposite answers for key k, **every** world in B has a partner with the opposite answer for k. In an edge-free B, each pair proves that k is keyed, already authorized and has all predecessors confirmed on both sides. Every predecessor is therefore in the intersection of acceptances for B. Moving k into the residual as an ensure cannot create a new cycle because it has no pending predecessors. The order for that intersection is a safe shared transfer. Conversely, an edge prevents any such transfer. A group of holds may terminate without dispatching work.

Compatibility is not transitive. Suppose A and B are keyed and the target adds A as a predecessor of B. The worlds {} and {A} can share an ensure for A followed by B. The worlds {A} and {A,B} can share an ensure for B after adopting A. The two extreme worlds cannot share a leaf because A is not confirmed in their intersection. Merging compatible worlds by transitive closure would silently erase a necessary observation. The [overlap test](../examples/overlap_tests.blood) checks this distinction. In [the corresponding case](../cases/overlap.json) only B is keyed. A positive status for A justifies the ensure. A negative status leaves B ambiguous and requires reconciliation. In [the collision fixture](../cases/collision.json), both effects are keyed and the only question is whether either was accepted. A yes leaves A alone, B alone and both in the same class. Even though the last world is compatible with each of the first two, the first two conflict. The whole class must be held.

The [two-job case](../cases/adaptive.json) has three cheap tests and a costly backup. Ask about A. If it failed, the disjunction of A and B reveals B. If it succeeded, the conjunction reveals B. Two unit questions suffice in the worst case. With a fixed set, omitting the disjunction conflates 00 with 01, omitting the conjunction conflates 10 with 11, and omitting A conflates 01 with 10. Buying the backup costs nine. The cheapest fixed set costs three.

## Checker and runtime

[Translation validation](../passage/checker.blood) replays a separately trusted request, computes residual feasibility by eliminating sinks, checks pair compatibility, and walks every bytecode path. It rejects unreachable code, non-splitting tests, malformed jumps, under- or over-quarantine, altered inputs, receipt invention, illegal ensures, broken orders, incomplete coverage, bad witnesses and misstated path costs. It checks that the reported fixed set separates all required pairs. Safety validation accepts a different sound order. It does not certify global optimality of externally supplied programs. Supply the [optional price proof](optimality.md) to establish optimality. The optimizer is also tested separately against [a brute-force oracle](../examples/oracle_tests.blood).

The small-step interpreter accepts a correlated response only for the exact requested command. Before a submission, the host must durably record its intent. A recovered open intent enters inspection. A final positive closes the effect, a final negative authorizes another prepared attempt, and an inconclusive result permits only a keyed retry. A hold after transfer keeps the residual under the target’s ownership. A hold before transfer does not count toward retirement.

The safety induction uses four facts. Adoption is a subset of every consistent acceptance set. Each dispatch has all grants and predecessors. A single-shot effect reaches another dispatch only through final absence, while keyed submission is atomic at the provider. Every completion record advances a single remaining effect. At terminal success every key is accepted. A failed store append poisons the in-memory service session, forcing recovery from authoritative storage.

## Limits and trust

* At most 32 effect keys, 63 scoped approval rules and 4,096 history events. Whole-tree synthesis supports six unresolved sends, 12 binary probes and 100,000 memoized beliefs. [Factored handoffs](scale.md) support up to 48 total probes with six unresolved sends and 12 informative probes per connected component. [Contingency policies](evidence.md) have separate state caps. Each query costs 1 through 1,000,000.
* Single inputs and individual journals are bounded at 8 MiB. The rollout CLI accepts up to 4,096 runs subject to 64 MiB per roster, batch and ledger file. Policy files can also use up to 64 MiB. Interactive replies are limited to 8,192 bytes. Active intents reserve recovery space. Resource failures are errors. The explorer's limit is a separate 100,000 states.
* Atomic generation fencing, durable write-before-send, exclusive dispatch, a complete stable input log, authentic evidence, exact payload binding and provider finality are host obligations. Evidence strings are references. Passage does not authenticate them, enforce a remote lock or verify a cloud provider. A faulty provider, a forged journal, key expiry, or a stale negative breaks the assumptions.
* A submission result must be recoverable by logical key. Effects with opaque result data, non-monotone compensation, unrestricted loops, arbitrary application code, concurrent active writers and revocation during a sealed epoch need richer contracts. A new revocation or changed request requires stopping dispatch and taking a fresh cut.
* The grammar is conservative. It will not obtain new approvals merely to normalize an uncertain past acceptance. It will not issue speculative effects to discover the world. A missing answer stops the current binary program. Before transfer, the host can retain that sealed evidence and replan over other declared probes. Only the active owner may install a residual. A held single-shot inspection can accept a later, correlated final finding under the original contract. A denied approval remains held.
* Scheduling and tests cover the finite protocol, including repeated failures. No proof establishes the compiler, filesystem, external API, or eventual approval. Progress means reaching success **or explicit reconciliation** with the stated fairness. Indefinite outages can prevent either.
