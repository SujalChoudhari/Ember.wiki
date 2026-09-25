# Components

This page explains each implemented subsystem and how it fits into a local operation.

## CLI and process entrypoint

The `ember` binary is the primary operator interface. Global flags select the state directory and Blob quota; command families return one JSON response. Use the CLI for scripts, tests, repeatable tutorials, and automation.

## Local HTTP and management page

The standard-library HTTP adapter exposes the same operator boundary used by the CLI. The local management page is optional and should bind to loopback:

```text
ember --state-dir /tmp/ember-state --listen 127.0.0.1:8080 serve
```

HTTP requests are bounded to one JSON body, reject unknown fields, and identify scope with headers. The page is a local operator surface, not a public service.

## Tenants

Tenant registration lives in `platform.db`; each tenant owns an isolated SQLite database. Use tenants when two resource sets must not be read or changed through one another’s scope.

```text
ember --state-dir /tmp/ember-state tenant create --id alpha --name Alpha
ember --state-dir /tmp/ember-state tenant list
ember --state-dir /tmp/ember-state tenant get --id alpha --scope <scope-id>
ember --state-dir /tmp/ember-state tenant delete --id alpha --confirm
```

Deletion is destructive and confirmation-gated.

## Resources and scopes

Resources are the common lifecycle object. Groups create hierarchy; buckets hold objects; workloads represent compute-like units; networks contain connectivity objects. Use `resource create`, `get`, `list`, `update-tags`, and `delete` for generic lifecycle work.

Resource locks provide explicit coordination for an owner/token pair:

```text
ember --state-dir /tmp/ember-state resource lock acquire --id <id> --scope <scope> --owner operator --token t1
ember --state-dir /tmp/ember-state resource lock inspect --id <id> --scope <scope>
ember --state-dir /tmp/ember-state resource lock release --id <id> --scope <scope> --owner operator --token t1
```

## Blob object storage

Blobs are bounded objects inside a bucket. `blob put` writes bytes, `get` reads them, `list` enumerates bounded metadata, `verify` checks integrity, `delete` removes an object, and `recover` restores trusted content after corruption.

Blob quotas are selected with `--quota BYTES`. Range reads use inclusive start and exclusive end. Recovery requires `--expected-sha256`, records an auditable operation, and is idempotent when a request ID is supplied.

## Workloads and volumes

Workloads are resource records with desired state, provider namespace/type/version, CPU millicores, memory, disk, and security context. Ember records local lifecycle intent and inspection evidence; it does not claim that an external runtime exists.

```text
ember --state-dir /tmp/ember-state workload create --scope <group-id> --name api --desired-state ready --cpu-millis 500 --memory-bytes 268435456 --disk-bytes 1073741824
ember --state-dir /tmp/ember-state workload get --scope <group-id> --id <workload-id>
ember --state-dir /tmp/ember-state workload inspect --scope <group-id> --id <workload-id> --limit 50
ember --state-dir /tmp/ember-state workload restart --scope <group-id> --id <workload-id>
ember --state-dir /tmp/ember-state workload volume attach --scope <group-id> --id <workload-id> --name data --max-bytes 1048576
```

Volume cleanup and workload deletion require confirmation.

## Networks, ports, and endpoints

Networks model local connectivity relationships. A network can own ports; a port associates a workload and protocol/number; an endpoint gives a port a named address in the model. The HTTP surface exposes create/list and subresource operations. Inspect the current CLI/HTTP contract before scripting network calls because this surface is intentionally bounded.

## Operations and audit

Operations describe state-changing work; audit entries describe the request identity, action, scope, and outcome. Query them with:

```text
ember --state-dir /tmp/ember-state operation list --scope <scope> --limit 50
ember --state-dir /tmp/ember-state operation get --scope <scope> --id <operation-id>
ember --state-dir /tmp/ember-state audit list --scope <scope> --limit 50
```

Use the operation ID to connect a user action to deployment progress, recovery, or an idempotent replay.

## Deployments

Deployments accept a bounded JSON document. Ember validates it, resolves parameters, compares desired resources with observed state, and produces a plan. Apply is explicit and can record progress and operations. See [Operations and recovery](Operations-and-Recovery).

## Queues and events

The event subsystem provides topics, subscriptions, filters, delivery outcomes, correlation IDs, and bounded metrics. The queue subsystem provides receive/acknowledge, retry, terminal dead letters, and redrive. Ownership is carried through delivery so inspection cannot expose another tenant or scope.

Failure evidence is intentionally redacted: metadata and payload digests remain, while payloads and consumer error details do not.

## Observability

`observability metrics` returns constant-cardinality counters for operations and event/queue behavior. Workload inspection returns bounded logs and state. Metrics are evidence for local operation, not a promise of hosted telemetry.

```text
ember --state-dir /tmp/ember-state observability metrics
```

## Authentication and authorization

The auth package evaluates operator principals, tenant identity, and resource scope. The local HTTP adapter derives these from `X-Ember-Tenant` and `X-Ember-Scope`; the CLI derives them from flags. Authorization happens at the operator boundary before a manager mutates state.

## Persistence, reset, and upgrade evidence

Persistence stores are separated by responsibility and bounded by the state directory. `reset --confirm` clears Ember-owned runtime state and is used by the clean-machine smoke path. The upgrade package proves clean install, upgrade, rollback, reset, boundedness, redaction, and artifact provenance in disposable state.
