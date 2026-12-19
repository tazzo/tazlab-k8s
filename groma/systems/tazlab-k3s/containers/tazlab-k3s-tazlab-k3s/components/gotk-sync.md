---
type: C4 Component
title: Flux GitOps Sync
status: stable
groma:
  id: gotk-sync
  parent: tazlab-k3s-tazlab-k3s
  code:
    - scanner: tazlab-infra
      file: clusters/tazlab-k3s/apps-ambrogio-site.yaml
    - scanner: tazlab-infra
      file: clusters/tazlab-k3s/apps-halloween.yaml
    - scanner: tazlab-infra
      file: clusters/tazlab-k3s/apps-static-wiki.yaml
    - scanner: tazlab-infra
      file: clusters/tazlab-k3s/apps-static.yaml
    - scanner: tazlab-infra
      file: clusters/tazlab-k3s/apps-teaching.yaml
    - scanner: tazlab-infra
      file: clusters/tazlab-k3s/flux-system/gotk-components.yaml
    - scanner: tazlab-infra
      file: clusters/tazlab-k3s/flux-system/gotk-sync.yaml
      symbol: flux-gitops
    - scanner: tazlab-infra
      file: clusters/tazlab-k3s/flux-system/kustomization.yaml
    - scanner: tazlab-infra
      file: clusters/tazlab-k3s/infra-automation.yaml
    - scanner: tazlab-infra
      file: clusters/tazlab-k3s/infra-coredns.yaml
    - scanner: tazlab-infra
      file: clusters/tazlab-k3s/infra-external-services.yaml
    - scanner: tazlab-infra
      file: clusters/tazlab-k3s/infra-namespaces.yaml
    - scanner: tazlab-infra
      file: clusters/tazlab-k3s/infra-portainer-agent.yaml
    - scanner: tazlab-infra
      file: clusters/tazlab-k3s/infra-reloader.yaml
    - scanner: tazlab-infra
      file: clusters/tazlab-k3s/infra-traefik.yaml
  technology: Flux v2
  icon: sync
description: Flux v2 GitRepository and Kustomizations reconciling clusters/tazlab-k3s every minute.
---
