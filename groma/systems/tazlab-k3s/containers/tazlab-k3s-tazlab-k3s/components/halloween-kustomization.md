---
type: C4 Component
title: halloween.tazlab.net
status: stable
groma:
  id: halloween-kustomization
  parent: tazlab-k3s-tazlab-k3s
  code:
    - scanner: tazlab-infra
      file: apps/tazlab-k3s/halloween/ingress-patch.yaml
    - scanner: tazlab-infra
      file: apps/tazlab-k3s/halloween/kustomization.yaml
      symbol: app-halloween
  technology: Python uvicorn
  icon: play
description: Interactive web application running uvicorn inside K3s.
---
