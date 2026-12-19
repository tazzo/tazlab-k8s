---
type: C4 Component
title: Stakater Reloader
status: stable
groma:
  id: reloader-kustomization
  parent: tazlab-k3s-tazlab-k3s
  code:
    - scanner: tazlab-infra
      file: infrastructure/tazlab-k3s/reloader/kustomization.yaml
      symbol: infra-reloader
  technology: Reloader
  icon: trigger
description: Automatically rolls workloads when referenced ConfigMaps or Secrets change.
---
