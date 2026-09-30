---
type: atom
title: Preserving First-Party Cookies Across Split Domains via Reverse Proxying
lesson: >-
  Reverse-proxying API calls through your frontend application ensures
  authentication cookies remain first-party even when backend services reside on
  distinct domains.
concepts:
  - cookie-security
  - reverse-proxy
  - web-architecture
atom_type: strategy
visibility: private
ingested_at: '2026-09-26T23:13:29.209Z'
source_hash: 'pending:f5f788141eb076e8'
source_kind: put_page
source_slug: docs/deploy_runbook
extracted_at: '2026-09-26T23:13:29.202Z'
extracted_by: extract_atoms-v0.41.2.1
ingested_via: put_page
virality_score: 62
quote_unverified: model paraphrased; not present in source
emotional_register: practical
managed_extraction: true
---

Deploying frontend and backend services across separate flat domain names triggers cross-site restrictions that break SameSite=Strict session and CSRF cookies. Routing backend API calls through a frontend proxy (like `/api/be/*`) ensures the browser treats requests as same-site. This architectural pattern keeps session management strictly first-party without requiring complex cross-domain cookie configurations.
