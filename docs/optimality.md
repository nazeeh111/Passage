# Check an evidence price without trusting the search

Given a request and a program, the ordinary checker proves which histories can transfer, checks each residual and recomputes worst-case path cost. A tree with price five could pass those checks even if another correct tree cost one. The optional cost proof closes that gap.

```sh
out/passage compile cases/adaptive.json > out/dual.program
out/passage prove cases/adaptive.json > out/dual.proof
out/passage check cases/adaptive.json out/dual.program out/dual.proof
```

The expected result is an adaptive optimum of 2 and a fixed optimum of 3. The [checked program](../results/adaptive.program.json) and [proof](../results/adaptive.proof.json) are included for offline replay. The proof travels separately so a deployment can keep just the executable and the event log.

## The upper bound

The checked tree itself supplies an upper bound C. Its root belief B contains all provider worlds consistent with the old log. The [safety checker](../passage/checker.blood) verifies that every transfer is legal for every world reaching it. It rejects a needless hold when a permitted tree could have routed that history to a transfer. It also verifies that the fixed evidence set separates all pairs of decisions that cannot be shared.

The optimization question holds coverage fixed. Without that condition, a single instruction that refuses every migration would trivially cost zero.

## The lower bound

A challenge claims that every correct tree for B costs at least L. It supplies two members of B that cannot share an action, plus an adversarial answer to each splitting question costing less than L. The answer selects a smaller belief with an already proved lower bound at least L minus the question’s price.

| Proof field | Meaning |
| --- | --- |
| `belief` | Bit i selects the i-th world in `Cut.worlds()` |
| `lower` | Positive lower bound for the chosen belief |
| `left`, `right` | Two conflicting **acceptance masks** in that belief |
| `choose_yes` | Bit q selects yes for the cheaper, splitting query q. Unset selects no |

Belief bits and effect bits use different index spaces. The GPU proof has belief mask 3, covering both worlds, whose acceptance masks are 1 and 3. A decoder must preserve unsigned 64-bit integers exactly, including the all-worlds mask 18446744073709551615 in the six-shard case.

Induct over the proof in file order. A leaf cannot solve B because of the conflicting pair. A constant question can be deleted and cannot improve a minimum since prices are positive. An informative first question priced at least L suffices for the lower bound. For every cheaper informative first question, the indicated answer is feasible and forces at least the remaining cost by the induction hypothesis. Thus the claim holds regardless of which first question the competing compiler chooses.

The checker derives each child directly from the request and recorded answer bit. It verifies membership, incompatible actions, strictly smaller beliefs, complete coverage of cheaper questions, child prices, unique claims, reachability and equality of the root bound to C. A zero-price program needs an empty proof. For the fixed alternative it independently tests every cheaper subset against the audited world pairs. Neither check calls the dynamic-programming optimizer.

## What is shared

The emitter relies on the compiler memo table. The checker uses the separately constructed compatibility audit, the same parsed source, the same meaning of a threshold query, and the same assumptions about stable identity, fencing and approval scope. It does not establish that the source describes the external system. It also cannot prove optimality in a language with new probes, speculative effects, outcome probabilities or a different cost objective.

The [tiny-program oracle](../examples/belief_tests.blood) independently enumerates the nine possible pairs of terminal actions for two effects, plus a hold. It tests which terminal programs can handle the same observations and computes the minimum adaptive cost by brute force. The [mutation tests](../examples/price_tests.blood) raise the claimed bound, change a member, add a spurious answer bit and substitute a more expensive but safe program. These are all reject cases.
