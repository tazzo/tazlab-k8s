---
type: C4 Component
title: Portainer Agent
status: stable
groma:
  id: portainer-agent-kustomization
  parent: tazlab-k3s-tazlab-k3s
  code:
    - scanner: tazlab-infra
      file: infrastructure/tazlab-k3s/portainer-agent/kustomization.yaml
      symbol: infra-portainer-agent
    - scanner: tazlab-infra
      file: infrastructure/tazlab-k3s/portainer-agent/portainer-agent.yaml
  technology: Portainer Agent
  icon: eye
description: Portainer agent 2.45.6 on NodePort 30901 exposing K3s cluster management to Portainer CE.
---
