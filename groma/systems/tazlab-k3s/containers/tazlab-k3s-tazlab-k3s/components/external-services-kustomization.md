---
type: C4 Component
title: External Services
status: stable
groma:
  id: external-services-kustomization
  parent: tazlab-k3s-tazlab-k3s
  code:
    - scanner: tazlab-infra
      file: infrastructure/tazlab-k3s/external-services/kustomization.yaml
      symbol: infra-external-services
    - scanner: tazlab-infra
      file: infrastructure/tazlab-k3s/external-services/postgres-external.yaml
  technology: K8s Service
  icon: network
description: Cluster ExternalName bridge to standalone PostgreSQL 17 on Tailscale (100.109.59.87:5432).
---
