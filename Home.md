# Ember

Welcome to the attached Ember wiki.

Ember is a local-first, single-node Azure-like platform. This wiki provides a
small learner-oriented map into the project. The repository remains the source
of truth for commands, flags, response shapes, implemented behavior, planned
work, and non-goals.

## Start here

Follow the [learner path](Learner-Path) in order:

1. Run the [golden clean-machine quickstart](https://github.com/SujalChoudhari/Ember/blob/main/README.md#golden-clean-machine-lifecycle).
2. Read the [documentation index](https://github.com/SujalChoudhari/Ember/blob/main/docs/index.md)
   to orient yourself to implemented behavior and project boundaries.
3. Learn the runtime model in the
   [architecture guide](https://github.com/SujalChoudhari/Ember/blob/main/docs/architecture.md).
4. Continue with the [lifecycle and Blob guide](https://github.com/SujalChoudhari/Ember/blob/main/docs/lifecycle-and-blobs.md),
   then use the contributor references when you are ready to inspect the full
   interface.

## Canonical repository documentation

- [README and build/package/install notes](https://github.com/SujalChoudhari/Ember/blob/main/README.md)
- [Documentation index](https://github.com/SujalChoudhari/Ember/blob/main/docs/index.md)
- [Architecture and conceptual model](https://github.com/SujalChoudhari/Ember/blob/main/docs/architecture.md)
- [Lifecycle, scopes, locks, and Blob behavior](https://github.com/SujalChoudhari/Ember/blob/main/docs/lifecycle-and-blobs.md)
- [Versioned CLI reference](https://github.com/SujalChoudhari/Ember/blob/main/docs/cli-reference.md)
- [Azure-shaped compatibility matrix](https://github.com/SujalChoudhari/Ember/blob/main/docs/azure-shaped-compatibility.md)
- [Deployment and recovery guide](https://github.com/SujalChoudhari/Ember/blob/main/docs/deployment-and-recovery.md)

If wiki navigation and repository documentation ever disagree, follow the
versioned files in `README.md` and `docs/`.

## Project boundary

Ember documents a bounded, local-first, single-node implementation. It is not
a hosted Azure service, cloud account, multi-node control plane, or deployment
surface. The wiki is navigation layered over the repository; it does not create
a second command contract or a separate `Ember.wiki` project.
