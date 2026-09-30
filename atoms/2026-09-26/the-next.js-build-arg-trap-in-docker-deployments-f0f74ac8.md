---
type: atom
title: The Next.js build-arg trap in Docker deployments
lesson: >-
  Understand that Next.js client environment variables are compiled directly
  into static assets, requiring full rebuilds rather than runtime container
  restarts.
concepts:
  - nextjs
  - docker
  - frontend-architecture
atom_type: insight
visibility: private
ingested_at: '2026-09-26T23:13:21.995Z'
source_hash: 'pending:0dcb5ce53fed9fdf'
source_kind: put_page
source_slug: changelog
extracted_at: '2026-09-26T23:13:21.968Z'
extracted_by: extract_atoms-v0.41.2.1
ingested_via: put_page
virality_score: 68
quote_unverified: model paraphrased; not present in source
emotional_register: practical
managed_extraction: true
---

Client-facing public environment variables in Next.js are baked into static JavaScript bundles at compile time rather than read at container runtime. Consequently, Docker images for different deployment environments are not interchangeable and require full rebuilds rather than simple environment variable overrides.
