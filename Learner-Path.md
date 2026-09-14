# Learner path

This path moves from a working clean-machine run to Ember's conceptual model
and then to the detailed contracts. Read the linked repository documents in
order; they are versioned with the implementation and remain canonical.

## 1. Run the quickstart

Begin with the [golden clean-machine lifecycle](https://github.com/SujalChoudhari/Ember/blob/main/README.md#golden-clean-machine-lifecycle).
It shows the verified path through resource creation, Blob write/read, explicit
reset, and repeat creation in disposable state.

Before that walkthrough, review the [requirements and build/package/install
notes](https://github.com/SujalChoudhari/Ember/blob/main/README.md#requirements)
if you are working from source.

## 2. Build the mental model

Read [Architecture and conceptual model](https://github.com/SujalChoudhari/Ember/blob/main/docs/architecture.md)
to see how the CLI and HTTP adapters reach the operator boundary, managers,
domain models, and file persistence. It also describes state directories,
scopes, request identity, idempotency, and recovery boundaries.

## 3. Understand resource and Blob safety

Continue with [Lifecycle, scopes, locks, and safe
deletions](https://github.com/SujalChoudhari/Ember/blob/main/docs/lifecycle-and-blobs.md).
This guide covers the resource hierarchy, read-only inspection, locks, safe
deletion, Blob integrity, quotas, bounded cleanup, and reset behavior.

## 4. Inspect the interface

Use the [versioned CLI reference](https://github.com/SujalChoudhari/Ember/blob/main/docs/cli-reference.md)
for the complete command and flag contract. Then compare supported behavior and
explicit non-goals in the [Azure-shaped compatibility
matrix](https://github.com/SujalChoudhari/Ember/blob/main/docs/azure-shaped-compatibility.md).

## 5. Go deeper

The [documentation index](https://github.com/SujalChoudhari/Ember/blob/main/docs/index.md)
links to deployment, recovery, release evidence, queue/event behavior, and
additional contributor material. Use the repository's own test, smoke, and
evidence gates when validating changes.

The wiki is a navigation layer, not a second command contract. If a link or
summary becomes stale, the versioned `README.md` and `docs/` files take
precedence.
