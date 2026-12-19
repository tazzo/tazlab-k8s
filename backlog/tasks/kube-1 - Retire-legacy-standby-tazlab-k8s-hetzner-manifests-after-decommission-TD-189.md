---
id: KUBE-1
title: Retire legacy standby tazlab-k8s-hetzner manifests after decommission (TD-189)
status: To Do
assignee:
  - '@TazPod'
created_date: '2026-12-19T09:57:44Z'
labels:
  - k8s
  - cleanup
dependencies: []
references:
  - gotk-sync
  - external-services-kustomization
priority: medium
type: chore
ordinal: 1000
workflow_history:
  - at: '2026-12-19T09:57:44Z'
    status: To Do
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Once Hetzner standby nodes (k8s-cp-01, k8s-wk-01) and lb11 are deleted, archive obsolete clusters/hetzner manifests.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Confirm tazlab-k8s-hetzner decommissioned (TAZ-2)
- [ ] #2 Remove or archive unused hetzner manifests without affecting clusters/tazlab-k3s
<!-- AC:END -->
