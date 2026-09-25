# Concepts and architecture

## The runtime layers

1. **Process entrypoint** — `cmd/ember` parses global flags such as `--state-dir`, `--quota`, and the local management-page options.
2. **Adapters** — the CLI and local HTTP handler decode input and serialize one shared response/error contract.
3. **Operator boundary** — `internal/ember.Operator` owns authorization, scope checks, confirmation gates, request identity, idempotency, audit, metrics, and orchestration.
4. **Domain managers** — resource, workload, network, deployment, queue, event, operation, and upgrade code implement bounded behavior.
5. **Persistence** — SQLite and file-backed stores hold only Ember-owned state below the selected state directory.

The rule for contributors is important: do not implement separate behavior in the CLI, HTTP handler, or management page. All adapters should call the same operator contract.

## State directories

The default state directory is `.ember-state`. Set another one with `--state-dir PATH` or `EMBER_STATE_DIR`.

A typical state directory contains:

```text
<state-dir>/
  platform.db                         # platform resources and tenant registry
  tenants/<tenant-id>/tenant.db       # isolated tenant resource state
  blobs/metadata.json                  # Blob metadata
  blobs/objects/...                    # Blob payloads
  operations.json                      # bounded operation records
  audit.json                           # bounded audit records
  workload.json / network.json        # local workload and network state
  apply-progress.json                 # deployment progress
  recovery.json                       # deployment recovery records
  queue/ and events/                   # queue/event stores and metrics
```

Exact filenames can evolve with the implementation; the ownership rule does not: reset and cleanup touch Ember-owned paths only, never unrelated files.

## Platform, tenant, scope, and resource

- **Platform** is the root Ember process and its root resources.
- **Tenant** is an isolated registration and database boundary.
- **Scope** is the hierarchical authorization boundary, normally a group resource.
- **Resource** is a managed object such as a group, bucket, workload, or network.

A common hierarchy is:

```text
platform
└── group
    ├── bucket
    ├── workload
    │   └── volume
    └── network
        ├── port
        └── endpoint
```

A scoped principal can inspect or mutate only resources below its scope. CLI requests use `--scope`; HTTP requests use `X-Ember-Scope` and, where applicable, `X-Ember-Tenant`.

## Desired and observed state

Resource specifications contain names, type, tags, parent, provider metadata, and desired state. A workload also contains CPU, memory, disk, and security-context fields. Operations and inspection reports describe what Ember accepted and observed; they do not pretend that an external provider performed work when none is configured.

## Requests, operations, and audit

A state-changing request may carry a request ID and correlation ID. The operation coordinator:

- accepts the first request;
- records a bounded operation and audit result;
- returns the original bounded result when the same request ID is replayed; and
- prevents duplicate effects where the contract supports idempotency.

Inspection commands are read-only and require explicit list limits. Payloads, credentials, private paths, and provider internals are redacted from evidence.

## Persistence and restart

Platform resources and tenant registration use SQLite through the pure-Go `modernc.org/sqlite` driver. Other bounded stores use files. On restart Ember reopens the same state directory, validates schema/snapshots, and restores resources, operations, audit, deployment progress, recovery records, and Blob metadata.

Back up only after stopping Ember and closing SQLite handles. Unsupported schema versions fail closed rather than being silently migrated.

## Safety model

- Destructive commands require `--confirm` or an equivalent deployment approval.
- Resource locks are explicit and inspectable.
- List sizes, request bodies, documents, metrics, retries, and evidence reports are bounded.
- Blob verification uses SHA-256; recovery requires trusted bytes and the expected digest.
- Queue/event failure evidence keeps metadata and payload digests, not raw payloads or consumer error details.
- Reset is confirmation-gated and removes only Ember-owned state.
