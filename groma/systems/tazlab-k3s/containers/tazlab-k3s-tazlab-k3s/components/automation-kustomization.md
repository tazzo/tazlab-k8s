---
type: C4 Component
title: Image Automation
status: stable
groma:
  id: automation-kustomization
  parent: tazlab-k3s-tazlab-k3s
  code:
    - scanner: tazlab-infra
      file: infrastructure/tazlab-k3s/automation/kustomization.yaml
      symbol: infra-automation
  technology: Flux Image Automation
  icon: pipeline
description: Flux ImageRepository, ImagePolicy, and ImageUpdateAutomation auto-bumping all 5 site images.
---
