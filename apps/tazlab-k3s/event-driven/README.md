# Event-Driven Logistics (tazlab-k3s)

Flux-managed copy of `tazzo/event-driven-logistics@ab59784`
(`pi-roam/deploy/manifest.yaml`): three workloads in namespace `event-driven`
(`edl-mqtt`, `edl-sim`, `edl-ui` with Tailscale sidecar serving
`https://exceptions.magellanic-gondola.ts.net`), PVCs `edl-ui-data` and
`edl-ts-state`, and the Tailscale Serve config.

## Flux

- `clusters/tazlab-k3s/apps-event-driven.yaml` reconciles
  `apps/tazlab-k3s/event-driven` and depends on `infra-namespaces`.
- `prune: false` is intentional for initial adoption of the existing 3 pods
  and PVCs; switch to `prune: true` only after adoption is verified.
- The namespace is declared in `infrastructure/operators/event-driven/` and
  included by the `infra-namespaces` Kustomization.

## Image pins and local image

- `edl-runtime:1.0.1` (init + app containers of `edl-ui`, and `edl-sim`) is
  pinned and loaded locally into K3s containerd; it is not in a registry.
- `eclipse-mosquitto:2` is pinned to an explicit tag.
- The Tailscale sidecar remains `tailscale/tailscale:latest` as in the live
  manifest so initial Flux adoption does not roll/recreate `edl-ui`; pinning it
  requires a planned pod recreation after adoption.

## AppArmor note (required for edl-mqtt)

On the TazLab K3s node, AppArmor denies `/usr/sbin/mosquitto` opening
`/mosquitto/config/mosquitto.conf` (EACCES). `edl-mqtt` must keep:

```yaml
command: ["/bin/sh", "-c"]
args: ["cp /usr/sbin/mosquitto /tmp/mosquitto && exec /tmp/mosquitto -c /mosquitto/config/mosquitto.conf"]
```

Do not remove this workaround: the Deployment would CrashLoop.

## Secrets

No Secret material is committed. `Deployment/edl-ui` references the existing
Secret `event-driven/edl-ts-authkey` key `TS_AUTHKEY` via `secretKeyRef`;
that Secret is preserved outside Git/Flux and is not pruned. For a fresh
cluster it must be created imperatively (single-use, preauthorized
`tag:ai-agent`), per the source runbook. Optional LLM provider secrets are
likewise injected externally, never committed.
