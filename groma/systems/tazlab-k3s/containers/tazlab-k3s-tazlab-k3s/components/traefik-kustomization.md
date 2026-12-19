---
type: C4 Component
title: Traefik Ingress
status: stable
groma:
  id: traefik-kustomization
  parent: tazlab-k3s-tazlab-k3s
  code:
    - scanner: tazlab-infra
      file: infrastructure/tazlab-k3s/traefik/helmrelease-patch.yaml
    - scanner: tazlab-infra
      file: infrastructure/tazlab-k3s/traefik/kustomization.yaml
      symbol: infra-traefik
  technology: Traefik v3
  icon: gateway
description: HelmRelease traefik v34.0.0 listening on NodePort 30080 behind host Caddy TLS.
---

## Relationships

| Source | Target | Description | Technology |
| --- | --- | --- | --- |
| [infrastructure/tazlab-k3s/traefik/kustomization.yaml](../../../../../../infrastructure/tazlab-k3s/traefik/kustomization.yaml) | [apps/tazlab-k3s/hugo-blog/kustomization.yaml](../../../../../../apps/tazlab-k3s/hugo-blog/kustomization.yaml) | Routes blog.tazlab.net traffic | HTTP Ingress |
| [infrastructure/tazlab-k3s/traefik/kustomization.yaml](../../../../../../infrastructure/tazlab-k3s/traefik/kustomization.yaml) | [apps/tazlab-k3s/hugo-wiki/kustomization.yaml](../../../../../../apps/tazlab-k3s/hugo-wiki/kustomization.yaml) | Routes wiki.tazlab.net traffic | HTTP Ingress |
| [infrastructure/tazlab-k3s/traefik/kustomization.yaml](../../../../../../infrastructure/tazlab-k3s/traefik/kustomization.yaml) | [apps/tazlab-k3s/ambrogio-site/kustomization.yaml](../../../../../../apps/tazlab-k3s/ambrogio-site/kustomization.yaml) | Routes ambrogio.tazlab.net traffic | HTTP Ingress |
| [infrastructure/tazlab-k3s/traefik/kustomization.yaml](../../../../../../infrastructure/tazlab-k3s/traefik/kustomization.yaml) | [apps/tazlab-k3s/teaching/kustomization.yaml](../../../../../../apps/tazlab-k3s/teaching/kustomization.yaml) | Routes teaching.tazlab.net traffic | HTTP Ingress |
| [infrastructure/tazlab-k3s/traefik/kustomization.yaml](../../../../../../infrastructure/tazlab-k3s/traefik/kustomization.yaml) | [apps/tazlab-k3s/halloween/kustomization.yaml](../../../../../../apps/tazlab-k3s/halloween/kustomization.yaml) | Routes halloween.tazlab.net traffic | HTTP Ingress |
