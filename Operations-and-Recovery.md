# Operations and recovery

## Plan before apply

A deployment document describes desired resources and parameters. `deployment plan` parses and validates the document, resolves supplied parameters, compares it with observed resources, and returns actions without mutation.

```text
ember --state-dir /tmp/e deployment plan --file deployment.json --parameter tier=test
```

Use planning to review creates, updates, and deletes before approval.

## Apply with identity and approval

```text
ember --state-dir /tmp/e deployment apply \
  --file deployment.json \
  --parameter tier=test \
  --request-id deploy-1 \
  --correlation-id deploy-c1 \
  --confirm
```

Apply records progress and links resource actions to operations. Reusing the same request ID returns the original bounded result instead of repeating the effect. Sensitive parameter values and provider error details are redacted from inspection output.

## Inspect progress

```text
ember --state-dir /tmp/e deployment apply-progress list --limit 50
ember --state-dir /tmp/e deployment apply-progress get --id <progress-id>
ember --state-dir /tmp/e deployment apply-progress operation --id <operation-id>
```

Progress is evidence of what Ember accepted and observed. It is not a claim that a remote system completed work.

## Recover explicitly

```text
ember --state-dir /tmp/e deployment recovery list --limit 50
ember --state-dir /tmp/e deployment recovery get --id <recovery-id>
ember --state-dir /tmp/e deployment recovery run \
  --request-id recovery-1 \
  --apply-progress-id <progress-id> \
  --action rollback
```

The supported actions are `rollback` and `forward`. Inspection never performs recovery automatically. Recovery is bounded and idempotent by request ID.

## Queue and event operations

Topics and subscriptions define event routing. Scope, owner, name, event-type, and correlation filters limit delivery and inspection. The queue path receives messages, acknowledges them, retries failures, writes terminal dead letters, and can redrive a dead letter.

Use the repository’s event and queue evidence tests as the executable contract. The important behavior is:

- a message is not silently lost when processing fails;
- retry count and terminal state are bounded;
- acknowledgement is explicit;
- redrive has request identity and concurrent-recovery exclusion;
- dead-letter inspection is owner- and scope-filtered; and
- metrics have constant cardinality and do not expose payloads.

## Metrics and diagnosis

Start diagnosis with:

```text
ember --state-dir /tmp/e observability metrics
ember --state-dir /tmp/e operation list --limit 50
ember --state-dir /tmp/e audit list --limit 50
```

For a workload, add `workload inspect --limit N`. For a failed deployment, inspect progress and recovery records before choosing rollback or forward. For a Blob, run `blob verify` before attempting `blob recover`.

## Reset and clean-room verification

Reset is a deliberate boundary, not a hidden cleanup operation:

```text
ember --state-dir /tmp/e reset --confirm
```

It clears Ember-owned runtime state and leaves unrelated files alone. The smoke test repeats creation in the same disposable directory to prove stale state is not reused.

The full local evidence path is:

```text
./scripts/ember-release-evidence.sh
```

It covers tests, race checks, static analysis, build, package checksum verification, upgrade/rollback evidence, and clean-machine smoke.
