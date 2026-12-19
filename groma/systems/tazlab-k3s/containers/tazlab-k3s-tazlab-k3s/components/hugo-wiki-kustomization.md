---
type: C4 Component
title: wiki.tazlab.net
status: stable
groma:
  id: hugo-wiki-kustomization
  parent: tazlab-k3s-tazlab-k3s
  code:
    - scanner: tazlab-infra
      file: apps/tazlab-k3s/hugo-wiki/ingress-patch.yaml
    - scanner: tazlab-infra
      file: apps/tazlab-k3s/hugo-wiki/kustomization.yaml
      symbol: app-hugo-wiki
  technology: Hugo + Nginx
  icon: document
description: Hugo homelab documentation site (auto-deployed via Flux Image Automation).
---
