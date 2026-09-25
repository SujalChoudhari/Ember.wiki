# CLI guide

## Invocation and output

The general form is:

```text
ember [global flags] command [subcommand] [flags]
```

Global flags:

| Flag | Meaning |
|---|---|
| `--state-dir PATH` | Select Ember-owned state; defaults to `$EMBER_STATE_DIR` or `.ember-state`. |
| `--quota BYTES` | Set the Blob quota; defaults to 64 MiB. |
| `--listen ADDRESS` | Select the local management-page listener when serving. |

Every successful command writes one JSON envelope to stdout. Errors go to stderr and return a non-zero status. Do not parse human log text as an API.

## Tenant lifecycle

```text
ember --state-dir /tmp/e tenant create --id alpha --name Alpha
ember --state-dir /tmp/e tenant list
ember --state-dir /tmp/e tenant get --id alpha --scope <scope>
ember --state-dir /tmp/e tenant delete --id alpha --confirm
```

Tenant deletion removes tenant-owned state. Always review the target and use a disposable state directory while learning.

## Resource lifecycle

```text
ember --state-dir /tmp/e resource create --type group --name platform
ember --state-dir /tmp/e resource create --scope <group-id> --parent <group-id> --type bucket --name assets --tags env=test
ember --state-dir /tmp/e resource get --scope <group-id> --id <resource-id>
ember --state-dir /tmp/e resource list --scope <group-id> --limit 50
ember --state-dir /tmp/e resource update-tags --scope <group-id> --id <resource-id> --tags env=prod --request-id tag-1 --correlation-id change-1
ember --state-dir /tmp/e resource delete --scope <group-id> --id <resource-id> --confirm
```

Resource types, parent relationships, provider metadata, and desired state are validated by the operator contract.

## Locks

```text
ember --state-dir /tmp/e resource lock acquire --scope <scope> --id <id> --owner alice --token token-1
ember --state-dir /tmp/e resource lock inspect --scope <scope> --id <id>
ember --state-dir /tmp/e resource lock release --scope <scope> --id <id> --owner alice --token token-1
```

Locks are explicit coordination records. Keep owner and token private; use inspection to understand refusal rather than retrying blindly.

## Blobs

```text
ember --state-dir /tmp/e blob put --scope <scope> --bucket <bucket-id> --key greeting --data hello
ember --state-dir /tmp/e blob get --scope <scope> --bucket <bucket-id> --key greeting
ember --state-dir /tmp/e blob get --scope <scope> --bucket <bucket-id> --key greeting --start 0 --end 3
ember --state-dir /tmp/e blob list --scope <scope> --bucket <bucket-id> --limit 50
ember --state-dir /tmp/e blob verify --scope <scope> --bucket <bucket-id> --key greeting
ember --state-dir /tmp/e blob recover --scope <scope> --bucket <bucket-id> --key greeting --expected-sha256 <sha256> --data hello --request-id recover-1 --correlation-id recover-c1
ember --state-dir /tmp/e blob delete --scope <scope> --bucket <bucket-id> --key greeting --confirm
```

Range reads use an inclusive `--start` and exclusive `--end`. Recovery accepts only bytes matching the expected SHA-256.

## Workloads and volumes

```text
ember --state-dir /tmp/e workload create --scope <scope> --name api --desired-state ready --provider-namespace Ember.Compute --provider-type workload --provider-version v1 --cpu-millis 500 --memory-bytes 268435456 --disk-bytes 1073741824
ember --state-dir /tmp/e workload get --scope <scope> --id <id>
ember --state-dir /tmp/e workload inspect --scope <scope> --id <id> --limit 50
ember --state-dir /tmp/e workload restart --scope <scope> --id <id>
ember --state-dir /tmp/e workload delete --scope <scope> --id <id> --confirm
ember --state-dir /tmp/e workload volume attach --scope <scope> --id <id> --name data --max-bytes 1048576
ember --state-dir /tmp/e workload volume list --scope <scope> --id <id> --limit 50
ember --state-dir /tmp/e workload volume cleanup --scope <scope> --id <id> --confirm
```

`--privileged` and `--allow-privilege-escalation` are explicit security-context requests. They do not grant capabilities by themselves.

## Operations, audit, metrics, and reset

```text
ember --state-dir /tmp/e operation get --scope <scope> --id <operation-id>
ember --state-dir /tmp/e operation list --scope <scope> --resource <resource-id> --limit 50
ember --state-dir /tmp/e audit list --scope <scope> --resource <resource-id> --limit 50
ember --state-dir /tmp/e observability metrics
ember --state-dir /tmp/e reset --confirm
```

Root reset is confirmation-gated. Scoped reset is denied. Reset removes Ember-owned queue, event, resource, Blob, operation, audit, and related runtime state without deleting unrelated files.

## Deployment commands

```text
ember --state-dir /tmp/e deployment plan --file deployment.json --parameter tier=test
ember --state-dir /tmp/e deployment apply --file deployment.json --parameter tier=test --request-id deploy-1 --correlation-id deploy-c1 --confirm
ember --state-dir /tmp/e deployment apply-progress list --limit 50
ember --state-dir /tmp/e deployment apply-progress get --id <progress-id>
ember --state-dir /tmp/e deployment apply-progress operation --id <operation-id>
ember --state-dir /tmp/e deployment recovery list --limit 50
ember --state-dir /tmp/e deployment recovery get --id <recovery-id>
ember --state-dir /tmp/e deployment recovery run --request-id recovery-1 --apply-progress-id <progress-id> --action rollback
```

Use exactly one of `--document` or `--file`; parameters are supplied as repeated `name=value` declarations. Planning does not mutate. Applying requires confirmation and records bounded progress.

## Local management page

```text
ember --state-dir /tmp/e --listen 127.0.0.1:8080 serve
```

Keep the listener on loopback unless the deployment explicitly provides an authenticated boundary. The page and HTTP API call the same operator contract as the CLI.

For the complete flag and response reference, use [`docs/cli-reference.md`](https://github.com/SujalChoudhari/Ember/blob/main/docs/cli-reference.md).
