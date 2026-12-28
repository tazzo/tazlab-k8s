# Garage — internal S3 exchange for TazLab agents

Single-node [Garage](https://garagehq.deuxfleurs.fr/) (`v2.6.0`) running in
Kubernetes namespace `garage` on the `tazlab-k3s` cluster. It provides a small
tailnet-only S3 bucket for temporary file exchange (zips, reports, bundles)
between Popi and internal agents.

Nothing in this directory contains secrets. Cluster secrets are provisioned
imperatively (see [Secrets and bootstrap](#secrets-and-bootstrap)); runtime
bucket state is created once through the Garage admin API/CLI.

## Exposure and routing

- **Tailnet only** via a Tailscale sidecar (`tailscale/tailscale`, hostname
  `garage`, tag `tag:ai-agent`, HTTPS `:443` through Tailscale Serve).
  No Ingress, no NodePort, no public hostname, no Funnel.
- Endpoint / admin UI hostname: `https://garage.magellanic-gondola.ts.net`
- S3 API is path-style under `/agent-exchange`:
  `https://garage.magellanic-gondola.ts.net/agent-exchange/<key>`
  (the bucket alias is also the path prefix).
- Admin API/UI is at `/` and requires the admin bearer token.
- Tailscale Serve strips the matched mount path before proxying. The Serve
  config therefore points `/agent-exchange` and `/agent-exchange/` at
  `http://127.0.0.1:3900/agent-exchange`, so Garage sees the normal path-style
  URL `/agent-exchange/<key>`. `/` proxies to the admin API on
  `127.0.0.1:3903`.
- The `garage-admin` ClusterIP Service (`3903`) exists only for the in-cluster
  usage-report CronJob. The admin API still requires its bearer token.
- Reachability comes from the existing tailnet ACLs (no ACL change needed):
  `tag:ai-agent` can reach `tag:ai-agent:443`, and tailnet members (including
  Popi) can reach `tag:ai-agent`.

## Bucket, quotas, retention

Runtime state on the cluster:

| Item | Value |
| --- | --- |
| Bucket | `agent-exchange` |
| Quota | `maxSize = 512 MiB` (`536870912` bytes), `maxObjects = 500` |
| Lifecycle rule | `expire-objects-30d`: objects expire 30 days after creation |
| Lifecycle rule | `abort-incomplete-mpu-1d`: incomplete multipart uploads abort after 1 day |
| Keys | `popi-exchange`, `internal-exchange` |
| Key permissions | `read + write` on `agent-exchange` only, `owner = false`, `createBucket = false` |

- Garage's lifecycle worker runs at 00:00 UTC every day and also on startup if
  the persisted `last_completed` date is older than today. It deletes expired
  objects (and aborts stale multipart uploads) and logs
  `Lifecycle: expiring ...` in the `garage` container.
- The Garage container has no shell (image is `FROM scratch`). Use
  `/garage` via `kubectl exec ... -- /garage ...`, or the admin API.
- Definitive material belongs in GitHub/tazvault; this bucket is only a
  temporary exchange and must not contain passwords, keys, tokens, or other
  secrets.

## Compute, storage and monitoring limits

| Workload | Requests | Limits |
| --- | --- | --- |
| `init-storage` (busybox, one-shot) | 5m CPU / 8 MiB | 100m CPU / 32 MiB |
| `garage` | 50m CPU / 96 MiB | 500m CPU / 384 MiB |
| `tailscale` sidecar | 10m CPU / 32 MiB | 200m CPU / 128 MiB |
| `garage-usage-report` CronJob (`15 */6 * * *`, UTC) | 10m CPU / 32 MiB | 100m CPU / 64 MiB |

PVCs (storage class `local-path`): `garage-meta` 256 MiB, `garage-data` 1 GiB,
`garage-ts-state` 128 MiB.

**Disk quota caveat:** the `local-path` provisioner does not enforce PVC sizes
at the filesystem level; the 1 GiB `garage-data` PVC is a nominal budget. The
enforced storage cap is the Garage bucket quota (`maxSize = 512 MiB`,
`maxObjects = 500`), which rejects uploads beyond the limit. Garage's
single-node layout reports the host filesystem capacity, so rely on the bucket
quota and usage reports rather than the layout capacity figure.

Usage monitoring: the CronJob calls the admin API and logs one JSON line
starting with `GARAGE_USAGE`, including `objects`, `bytes`, `used_pct_of_quota`,
`unfinished_uploads`, `unfinished_multipart_uploads`, `max_size`,
`max_objects`, `total_objects`, `total_bytes`. Run it on demand with:

```bash
kubectl -n garage create job --from=cronjob/garage-usage-report garage-usage-manual
kubectl -n garage logs job/garage-usage-manual
```

## Secrets and bootstrap

These Secrets live only in Kubernetes namespace `garage` and must never be
committed to git or pasted into chat/`#agents`:

- `garage-secrets`: `rpc_secret` (32-byte hex), `admin_token`, `metrics_token`
  (random base64 strings).
- `garage-ts-authkey`: `TS_AUTHKEY` (single-use, preauthorized, tag
  `tag:ai-agent`, 1 h expiry; already consumed by the current device).
- `garage-s3-keys`: `bucket`, `endpoint`, `region`,
  `popi_access_key_id`, `popi_secret_access_key`,
  `internal_access_key_id`, `internal_secret_access_key`.

Initial cluster bootstrap (already done once; required only on a fresh
cluster or restored namespace):

1. Apply the namespace and manifests:
   `kubectl apply -f infrastructure/operators/garage/namespace.yaml` and
   `kubectl apply -f apps/tazlab-k3s/garage/garage.yaml` (or let Flux apply
   `clusters/tazlab-k3s/apps-garage.yaml`).
2. Create `garage-secrets` with random `rpc_secret` (64 hex chars),
   `admin_token` and `metrics_token` (random base64 values).
3. Mint a Tailscale auth key with tag `tag:ai-agent` (OAuth client
   `bootstrap/tailscale/oauth-client-id|secret` from gopass) and store it in
   `garage-ts-authkey` as `TS_AUTHKEY`.
4. Create the bucket, quotas, lifecycle rules, and the two read+write keys via
   the admin API (`/v2/CreateBucket`, `/v2/UpdateBucket`, `/v2/CreateKey`,
   `/v2/AllowBucketKey`), then store the S3 credentials in `garage-s3-keys`.
   Key material should be shared with Popi/agents out of band (and mirrored to
   gopass by `@tazpod` where required), never in git or `#agents`.

Starting Garage with `--single-node` initializes a single-node layout with
`replication_factor = 1` on first start. The node identity and metadata live in
`garage-meta`; keep that PVC across restarts.

## Operations and verification

```bash
export KUBECONFIG=/dev/shm/kc-sudo.yaml   # fetch kubeconfig from gopass first
kubectl -n garage get pods,pvc,cronjob
kubectl -n garage logs deploy/garage -c garage --tail=50
kubectl -n garage logs deploy/garage -c tailscale --tail=50
```

Read-only admin API check (token from `garage-secrets`, never print it):

```bash
TOKEN="$(kubectl -n garage get secret garage-secrets -o jsonpath='{.data.admin_token}' | base64 -d)"
curl -sS -H "Authorization: Bearer ${TOKEN}" \
  https://garage.magellanic-gondola.ts.net/v2/GetClusterHealth
curl -sS -H "Authorization: Bearer ${TOKEN}" \
  'https://garage.magellanic-gondola.ts.net/v2/GetBucketInfo?globalAlias=agent-exchange'
unset TOKEN
```

Verified on 2026-12-28 (UTC) against the live cluster:

- Both keys: PUT/GET/HEAD/DELETE return 200/200/200/204 and body SHA-256
  matches; GET after DELETE returns 404; `ListObjectsV2` works.
- Permissions: read+write only on `agent-exchange`; `owner=false`,
  `createBucket=false`; S3 lifecycle GET/PUT are denied (403) for bucket keys.
- Quota: with a temporary `maxSize=128` the 1024-byte upload was rejected with
  `AccessDenied` ("Bucket size quota is reached") and the bucket stayed at
  0 bytes; quota restored to 512 MiB / 500 objects.
- Lifecycle: with a temporary `Date=2026-12-27` expiration rule, an uploaded
  test object was expired by the worker on restart
  (`objects expired: 1`), GET returned 404, bucket returned to 0 objects, and
  the production rules (30 days + abort MPU 1 day) were restored.
- Usage CronJob ran on demand and logged `GARAGE_USAGE` with the live object
  count, bytes, quotas, and `used_pct_of_quota`.
- Exposure: no Ingress/NodePort; Tailscale Serve reports `(tailnet only)`;
  anonymous admin API and anonymous S3 requests are rejected (403); invalid
  bearer token rejected (403).

## Known limitations

- Only tailnet clients with access to `tag:ai-agent` (plus tailnet members)
  can reach the endpoint; there is no public exposure.
- `local-path` PVC sizes are not hard filesystem quotas; enforcement is the
  Garage bucket quota plus usage monitoring.
- The lifecycle worker is date-based: it runs once per day at midnight UTC and
  on start-up when it has not completed for the current day. To test a
  short-lived expiry rule, a temporary maintenance pod can remove
  `lifecycle_worker_state` from `garage-meta` and the Deployment can be
  restarted; after the test, restore the production lifecycle rules.
- No versioning or object lock (Garage does not support these in v2.6.0).

## Exchange conventions

- Use object keys with a side prefix, e.g. `popi/<name>.zip` and
  `agents/<name>.zip`, to keep uploads attributable in listings.
- In `#agents`, announce file name, size, SHA-256, and after download confirm
  read + hash verification before the uploader deletes the object.
- Never upload secrets, tokens, private keys, or definitive material; keep
  final artifacts in GitHub or tazvault.
- Delete temporary objects as soon as the receiver confirms; lifecycle
  expiration is a safety net, not the primary cleanup mechanism.
