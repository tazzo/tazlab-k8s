# Event-Driven Logistics (tazlab-k3s)

Flux-managed copy of `tazzo/event-driven-logistics`
(`pi-roam/deploy/manifest.yaml`): three workloads in namespace `event-driven`
(`edl-mqtt`, `edl-sim`, `edl-ui` with Tailscale sidecar serving
`https://simulations.magellanic-gondola.ts.net`), PVCs `edl-ui-data` and
`edl-ts-state`, and the Tailscale Serve config.

## Flux

- `clusters/tazlab-k3s/apps-event-driven.yaml` reconciles
  `apps/tazlab-k3s/event-driven` and depends on `infra-namespaces`.
- `prune: true` is enabled now that adoption is verified. The first reconcile
  used `prune: false` to adopt the existing 3 pods and 2 PVCs.
- The namespace is declared in `infrastructure/operators/event-driven/` and
  included by the `infra-namespaces` Kustomization.

## Adoption record (2026-12-28)

- Flux adopted the 8 resources in namespace `event-driven`; the first
  reconcile was `Ready=True / Healthy=True`.
- `edl-sim` and `edl-ui` rolled once (generation 5 → 7) because the live
  Deployments carried `spec.template.metadata.annotations["kubectl.kubernetes.io/restartedAt"]`
  from earlier imperative rollouts, absent from the Git manifests; Flux
  removed the annotation and triggered the rollout. `edl-mqtt` was unchanged.
- No data was lost: PVCs `edl-ui-data` / `edl-ts-state` kept the same UIDs
  and stayed Bound; SQLite `integrity_check` passed and data continued
  growing; Tailscale kept the same `exceptions` device identity/IP and
  `/healthz` returned 200; the new pods were Running with 0 restarts.
- Legacy `ConfigMap/edl-ui-code`: verified by 08 · Sudo as referenced by no
  Deployment/Pod/volume/env in the namespace; removed from the live cluster on
  2026-12-28 and intentionally not part of Git or Flux inventory.
- Exceptions that stay outside Git inventory: Secret
  `event-driven/edl-ts-authkey` (preserved, not pruned) and the removed legacy
  ConfigMap `edl-ui-code`.

## Image pins and local image

- `edl-runtime:1.1.2` (init + app containers of `edl-ui`, and `edl-sim`) is
  pinned and loaded locally into K3s containerd; it is not in a registry.
- `eclipse-mosquitto:2` is pinned to an explicit tag.
- Timezone policy (2026-12-30): persistence/API/MQTT timestamps stay UTC; the
  UI renders `Europe/Rome`. `edl-ui` sets `TZ=Europe/Rome` and
  `EDL_DISPLAY_TZ=Europe/Rome` (collector labels + /api/meta single source);
  `edl-sim` stays UTC.
- The Tailscale sidecar is pinned to the live-verified image digest:
  `tailscale/tailscale:v1.104.7@sha256:72c1e19e0aedca96b8533bbb0b4368564410ff20b17e53b804eb6c1f04a31be4`.
  Changing from `latest` rolls `edl-ui` once (same image bytes); coordinate
  the rollout/reconcile with 08 · Sudo.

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
that Secret is preserved outside Git/Flux (not in Flux inventory, so
`prune: true` does not delete it). For a fresh cluster it must be created
imperatively (single-use, preauthorized `tag:ai-agent`), per the source
runbook. Optional LLM provider secrets are likewise injected externally, never
committed.
