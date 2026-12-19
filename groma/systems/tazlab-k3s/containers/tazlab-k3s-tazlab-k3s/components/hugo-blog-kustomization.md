---
type: C4 Component
title: blog.tazlab.net
status: stable
groma:
  id: hugo-blog-kustomization
  parent: tazlab-k3s-tazlab-k3s
  code:
    - scanner: tazlab-infra
      file: apps/tazlab-k3s/hugo-blog/ingress-patch.yaml
    - scanner: tazlab-infra
      file: apps/tazlab-k3s/hugo-blog/kustomization.yaml
      symbol: app-hugo-blog
  technology: Hugo + Nginx
  icon: book
description: Hugo bilingual blog (Blowfish dark theme, auto-deployed by GitHub Actions + Flux).
---
