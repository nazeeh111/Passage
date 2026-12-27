# Import an open Temporal execution

The adapter translates a narrow subset of [Temporal History JSON](https://github.com/temporalio/api/blob/master/temporal/api/history/v1/message.proto) into a checked Passage request. It runs offline. It cannot pause, fence, update or resume a Temporal worker. Export authentication, complete pagination, identity checks, payload equivalence and exclusive ownership remain host responsibilities.

## Try the bundled export

The [14-event history](../cases/temporal/history.json) is authored for this package. It contains a completed staging Activity, an owner approval Signal and a GPU Activity that timed out after scheduling. The [base](../cases/temporal/base.json) supplies both versions and the provider contracts. The [mapping](../cases/temporal/bindings.json) states which specific events are allowed to represent those effects and grants.

```sh
P=out/passage
D=$(mktemp -d)
T=cases/temporal
$P temporal scan "$T/history.json"
$P temporal draft "$T/history.json" > "$D/draft.json"
$P temporal import "$T/base.json" "$T/bindings.json" "$T/history.json" > "$D/request.json"
$P histories "$D/request.json"
$P diff "$D/request.json"
```

The result has five worker events. Staging is complete. The owner rule has been granted. GPU admission is still unknown. A final sealed-queue answer can justify adoption or a new budget-approved attempt. Both possible histories survive the timeout.

## Supply an export

1. Capture a full open **execution** by namespace, Workflow ID and exact Run ID. A possible starting point is the [Temporal CLI](https://docs.temporal.io/cli/command-reference/workflow) command below. Keep the original bytes private. Use a consistent cut and check that its tail still matches when fencing. A contiguous prefix can look like a complete open history.
2. Run `temporal scan`. It reports structural information, the digest, Activity and Signal identities and any blockers. It does not print payload bodies or decode their contents. Names and IDs may themselves be sensitive. A successful scan with blockers is still ineligible for import.
3. Use `temporal draft` to start an untrusted map. Fill every Activity's key and immutable body, and choose `inspect` or `attests`. Keep the schedule event, Activity ID and type in the original order. For each Signal supply an authenticated `grant` or `revoke`, key and exact old approval rule. Review Signal identity, provenance and payload outside Passage.
4. Set `base.run` to the exact original Run ID for the supported single-execution case. Confirm that it is the current Run ID, in the intended tenant. Set the proposed epoch and provider authorities. Leave `base.history` empty. Verify that the base represents the exported Workflow type and actual semantics.
5. Use `temporal import` on the unchanged bytes and approved map. Check the translated request before handing it to the planner. Any re-export, even a whitespace-only change, needs fresh binding and review.

```sh
temporal workflow show --namespace "$NAMESPACE" --workflow-id "$WORKFLOW_ID" --run-id "$RUN_ID" --output json > history.json
```

Only an object containing `events` and optionally an empty `nextPageToken` is accepted. If your client returns another wrapper, retrieve the complete History object through your trusted exporter. Never strip a continuation token or truncate a closed execution to make an input pass.

## Mapping semantics

| Temporal observation | Passage interpretation |
| --- | --- |
| Activity scheduled | Open send. A missing start cannot prove a missing provider effect |
| Activity started | Validate schedule and attempt references. Do not infer acceptance |
| Completed with `attests` | Acknowledgement referencing the completion event. Requires an explicit guarantee that successful completion establishes the exact provider fact |
| Completed with `inspect` | The send stays open pending external evidence |
| Timed out | Explicit timeout. Possible acceptance remains |
| Failed | The send stays open. A reported application failure may follow provider commitment |
| Workflow execution signaled | Only the exact mapped and authenticated old-rule transition |
| Workflow Task bookkeeping | No provider effect inferred. A reset or unsupported event blocks import |

The import requires one logical occurrence per mapped key. A single-shot Activity needs an explicit maximum attempt count of one and no contradictory attempt evidence. The operator must also establish that the implementation, its transport, redelivery behavior and lower-level clients did not duplicate the effect. The retry policy alone cannot prove that. A keyed Activity may retry only if every attempt uses the same durable submit-or-return identity. A workflow timeout alone never grants a negative result.

Both protobuf enum strings and the older PascalCase event spellings in the fixtures are accepted. JSON fields use lower camel case. The importer checks contiguous event numbers starting at one, a single start, recognized attribute objects, reference consistency for Activity starts and terminals, closed workflows, duplicate fields, exact mapping cardinality and SHA-256 of the export. It caps files at 8 MiB, histories at 50,000 events and JSON nesting at 64. The translated run must also fit [Passage's model](model.md#limits-and-trust).

There is no general replay of arbitrary Workflow code. Runs with resets, cron or retry chains, child workflows, timers, independent markers, cancellation, updates or other unmodeled semantics need a separate adapter. Some such cases are detectable only from deployment context. A digest binds bytes to the supplied map. It cannot authenticate the export, identify a missing suffix or validate the assertions made by a mapping author.

## Compatibility evidence

The release checks used public SDK test data outside the distributed package.

| Source | Local observation |
| --- | --- |
| [Python replay example](https://github.com/temporalio/sdk-python/blob/93fc7628e7dffbc14f5e97157a7af50a7bada570/tests/worker/test_replayer_complete_history.json) and [nondeterminism example](https://github.com/temporalio/sdk-python/blob/93fc7628e7dffbc14f5e97157a7af50a7bada570/tests/worker/test_replayer_nondeterministic_history.json) | Both 11-event exports were recognized as closed |
| [Go sample](https://github.com/temporalio/sdk-go/blob/291fbda94e3a1c34f4f2850bc9efb490f783ce6a/internal/testdata/sampleHistory.json) | Missing original identity and a closed execution blocked import |
| [Go timer history](https://github.com/temporalio/sdk-go/blob/291fbda94e3a1c34f4f2850bc9efb490f783ce6a/test/replaytests/cancel-timer-after-activity.json) | Events 5 and 7 were flagged as unsupported and the execution was closed |
| [Go hello-world example](https://github.com/temporalio/samples-go/blob/dac9d7d5dd82683f60c2f8870d057ad25713f786/helloworld/helloworld.json) | The 11-event execution was closed |
| [Java start-only fixture](https://github.com/temporalio/sdk-java/blob/616053477d0ed62eda640b539e78d827521dadf6/temporal-sdk/src/test/resources/simpleHistory_withWorkflowId.json) | One event, no Activities or structural blockers |

For offline testing only, the Python replay example was also stopped at synthetic cuts 5 and 7. A mock keyed contract left the scheduled Activity unresolved at cut 5. With an explicitly attesting completion it became confirmed at cut 7. The full 11-event input was refused for migration. Those prefixes exercise the translator and provide no evidence of a live deployment. The [Blood regression tests](../checks/temporal_tests.blood) use the authored GPU fixture, including malformed variants.
