# Ember

Ember is a **local-first, single-node cloud computing platform**. It models the parts of cloud operations that are useful on one machine: tenants, resource scopes, workloads, networks, object storage, deployments, operations, audit records, queues, events, recovery, and verification.

Ember is designed to be understandable and reproducible. It stores bounded state under one selected state directory, exposes one operator contract through the CLI and local HTTP interfaces, and makes destructive or recoverable actions explicit.

## What Ember contains

- **Platform and tenants:** a root platform plus isolated tenant databases.
- **Resources:** hierarchical groups, buckets, workloads, and networks.
- **Object storage:** bounded Blob data with quotas, ranges, checksums, and recovery.
- **Workloads:** desired state, provider metadata, resource limits, security context, and volumes.
- **Networks:** networks, ports, endpoints, and attachment relationships.
- **Operations and audit:** bounded records for state-changing requests.
- **Deployments:** validate, plan, apply, inspect progress, and recover with rollback or forward actions.
- **Queues and events:** topics, subscriptions, delivery, acknowledgement, retry, dead-letter, redrive, and metrics.
- **Safety boundary:** authorization, scopes, confirmation gates, idempotency, redaction, limits, and reset.
- **Verification:** tests, race checks, static analysis, packaging, smoke tests, and release evidence.

## Start in five minutes

From a clean checkout with Go 1.22 or newer:

```text
make test
make build
make smoke
```

Or build a disposable state directory manually:

```text
ember --state-dir /tmp/ember-state resource create --type group --name platform
ember --state-dir /tmp/ember-state resource create --scope resource-00000001 --parent resource-00000001 --type bucket --name assets
ember --state-dir /tmp/ember-state blob put --scope resource-00000001 --bucket resource-00000002 --key greeting --data hello-ember
ember --state-dir /tmp/ember-state blob get --scope resource-00000001 --bucket resource-00000002 --key greeting
ember --state-dir /tmp/ember-state reset --confirm
```

Every command writes one bounded JSON response to stdout. Errors go to stderr and return a non-zero exit status.

## Learning path

1. [Concepts and architecture](Concepts-and-Architecture) — understand the platform, state, scopes, identity, and persistence.
2. [Components](Components) — learn what each implemented subsystem does and when to use it.
3. [CLI guide](CLI-Guide) — use every command family with examples.
4. [Operations and recovery](Operations-and-Recovery) — run deployments, inspect progress, recover failures, and operate queues/events.
5. [Development and verification](Development-and-Verification) — build, test, extend, and prove changes.

## Source-linked references

- [Repository README](https://github.com/SujalChoudhari/Ember/blob/main/README.md)
- [Versioned CLI reference](https://github.com/SujalChoudhari/Ember/blob/main/docs/cli-reference.md)
- [Architecture guide](https://github.com/SujalChoudhari/Ember/blob/main/docs/architecture.md)
- [Lifecycle and Blob guide](https://github.com/SujalChoudhari/Ember/blob/main/docs/lifecycle-and-blobs.md)
- [Deployment and recovery guide](https://github.com/SujalChoudhari/Ember/blob/main/docs/deployment-and-recovery.md)
- [Open issues](https://github.com/SujalChoudhari/Ember/issues)

## Important boundary

Ember is a single-node platform. It does not provide multi-node coordination, distributed locks, distributed exactly-once delivery, public hosting, or external account provisioning. Planned work must be read as planned, not as an implemented feature.
