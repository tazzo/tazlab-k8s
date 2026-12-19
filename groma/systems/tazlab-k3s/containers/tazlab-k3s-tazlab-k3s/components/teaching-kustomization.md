---
type: C4 Component
title: teaching.tazlab.net
status: stable
groma:
  id: teaching-kustomization
  parent: tazlab-k3s-tazlab-k3s
  code:
    - scanner: tazlab-infra
      file: apps/tazlab-k3s/teaching/ingress-patch.yaml
    - scanner: tazlab-infra
      file: apps/tazlab-k3s/teaching/kustomization.yaml
      symbol: app-teaching
  technology: Python + JS
  icon: test
description: Interactive math/physics/languages exercise platform with KaTeX and OpenCode API.
---
