# Learner path

## 1. Run a clean local lifecycle

Start with [Home](Home), then run `make test`, `make build`, and `make smoke`. The smoke path creates a group and bucket, writes and reads a Blob, resets the state, and repeats the lifecycle in disposable storage.

## 2. Learn the mental model

Read [Concepts and architecture](Concepts-and-Architecture). Pay attention to the platform/tenant/scope hierarchy, the shared operator boundary, SQLite versus file stores, and request identity.

## 3. Learn each component

Read [Components](Components) in order. For hands-on practice, create a tenant, group, bucket, workload, volume, and network; then inspect operations, audit, and metrics.

## 4. Operate safely

Use [CLI guide](CLI-Guide) for exact command shapes. Use [Operations and recovery](Operations-and-Recovery) to plan a deployment, inspect progress, choose an explicit recovery action, and understand queue/event failure handling.

## 5. Extend and verify

Read [Development and verification](Development-and-Verification), add a focused test, and run the full local gates. Do not describe planned components as implemented.

## Suggested exercises

1. Create two tenants and prove that a scoped listing cannot read the other tenant’s resources.
2. Create a group and bucket, write a Blob, verify it, read a range, and recover it using its SHA-256.
3. Create a workload with a volume, inspect it, restart it, then perform confirmation-gated cleanup.
4. Create a deployment document, run plan, apply it with request identity, inspect progress, and run an explicit recovery action.
5. Run the release evidence script and read the generated bounded report.
