---
type: C4 Component
title: CoreDNS MagicDNS
status: stable
groma:
  id: coredns-kustomization
  parent: tazlab-k3s-tazlab-k3s
  code:
    - scanner: tazlab-infra
      file: infrastructure/tazlab-k3s/coredns/configmap-coredns-custom.yaml
    - scanner: tazlab-infra
      file: infrastructure/tazlab-k3s/coredns/kustomization.yaml
      symbol: infra-coredns
  technology: CoreDNS
  icon: dns
description: Forwards *.magellanic-gondola.ts.net queries to Tailscale MagicDNS (100.100.100.100).
---

## Relationships

| Source | Target | Description | Technology |
| --- | --- | --- | --- |
| [infrastructure/tazlab-k3s/coredns/kustomization.yaml](../../../../../../infrastructure/tazlab-k3s/coredns/kustomization.yaml) | [infrastructure/tazlab-k3s/external-services/kustomization.yaml](../../../../../../infrastructure/tazlab-k3s/external-services/kustomization.yaml) | Resolves postgres.magellanic-gondola.ts.net for cluster pods | DNS |
