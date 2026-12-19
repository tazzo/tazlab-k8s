---
type: C4 Component
title: ambrogio.tazlab.net
status: stable
groma:
  id: ambrogio-site-kustomization
  parent: tazlab-k3s-tazlab-k3s
  code:
    - scanner: tazlab-infra
      file: apps/tazlab-k3s/ambrogio-site/ingress-patch.yaml
    - scanner: tazlab-infra
      file: apps/tazlab-k3s/ambrogio-site/kustomization.yaml
      symbol: app-ambrogio-site
  technology: Static Web
  icon: globe
description: Ambrogio engine website and technical documentation.
---
