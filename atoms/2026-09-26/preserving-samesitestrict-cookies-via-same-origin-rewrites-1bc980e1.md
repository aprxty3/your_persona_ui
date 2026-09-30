---
type: atom
title: Preserving SameSite=Strict cookies via same-origin rewrites
lesson: >-
  Use frontend proxy rewrites to route backend API requests so strict session
  cookies maintain first-party origin guarantees across disparate subdomains.
concepts:
  - web-security
  - cookie-management
  - reverse-proxy
atom_type: strategy
visibility: private
ingested_at: '2026-09-26T23:13:21.995Z'
source_hash: 'pending:0dcb5ce53fed9fdf'
source_kind: put_page
source_slug: changelog
extracted_at: '2026-09-26T23:13:21.980Z'
extracted_by: extract_atoms-v0.41.2.1
ingested_via: put_page
source_quote: >-
  the browser always calls the same origin it's already on, in every
  environment, so `session_id`/`csrf_token` (`SameSite=Strict`) stay first-party
  even when FE and BE end up on different DuckDNS names
virality_score: 74
emotional_register: practical
managed_extraction: true
source_quote_offset:
  - 4142
  - 4341
source_quote_verified: true
---

When frontend and backend services reside on separate subdomains, strict session cookies are treated as third-party and blocked by modern browsers. Rewriting API routes internally at the frontend server layer ensures all browser requests remain first-party without altering authentication cookie strictness.
