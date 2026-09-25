# Development and verification

## Repository layout

```text
cmd/ember/                 process entrypoint and CLI integration
internal/ember/            shared operator contract and domain packages
internal/ember/auth/       principals, scopes, authorization
internal/ember/deployment/ document validation, planning, apply, recovery
internal/ember/events/     topics, subscriptions, delivery, metrics
internal/ember/models/     resource, workload, network, operation, audit models
internal/ember/persistence/SQLite and bounded file stores
internal/ember/queue/      receive, acknowledgement, retry, dead letters, redrive
internal/ember/upgrade/    upgrade, rollback, and evidence contracts
scripts/                   packaging, install, smoke, and release evidence
cmd/ember/main_test.go     end-to-end CLI journeys
```

## Build and test

Use Go 1.22 or newer:

```text
go test ./...
go test -race ./...
go vet ./...
make build
make smoke
```

For the full release gate:

```text
./scripts/ember-release-evidence.sh
```

The GitHub Actions workflow runs the same quality gates on pull requests and pushes to `main`.

## How to change a component safely

1. Read the relevant model, manager, persistence store, adapter, and tests together.
2. Define the behavior and its boundary: scope, tenant, limits, confirmation, identity, redaction, and restart behavior.
3. Add a focused contract/regression test before implementation when changing behavior.
4. Keep CLI, HTTP, and management-page behavior on the shared operator path.
5. Run the focused test, then the full gates above.
6. Check documentation links and examples with `scripts/ember-docs-check.sh`.

## Persistence rules

Stores must remain below the selected state directory, validate identifiers and bounds, avoid following arbitrary paths, and fail closed on malformed or unsupported state. Reset and cleanup must remove only Ember-owned paths. Backups require Ember to be stopped and SQLite handles closed.

## Security rules

- Never print secrets, raw payloads, credentials, private paths, or provider internals in an operator response.
- Require explicit confirmation for destructive actions.
- Enforce scope and tenant authorization before reading or mutating.
- Use bounded request bodies, documents, lists, retries, metrics, and evidence.
- Use request/correlation identity for replayable state changes.
- Keep local listeners on loopback unless an explicit authenticated boundary is added.

## Source of truth

The Wiki explains concepts and workflows. Versioned files in the repository define exact flags, response envelopes, limits, and implemented behavior:

- `README.md` — quickstart and product boundary
- `docs/cli-reference.md` — command contract
- `docs/architecture.md` — layers and persistence
- `docs/lifecycle-and-blobs.md` — scopes, locks, deletion, and object integrity
- `docs/deployment-and-recovery.md` — plan, apply, progress, and recovery
- `internal/ember/*_test.go` — executable behavior

If a Wiki summary conflicts with code or a versioned guide, the implementation and versioned guide win; update the Wiki in the same documentation change.
