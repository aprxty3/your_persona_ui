---
type: atom
title: Speeding up Docker CI with native ARM runners
lesson: >-
  Use native architecture runners in CI to eliminate QEMU emulation overhead
  when deploying to single-architecture targets like ARM.
concepts:
  - ci-cd
  - docker-optimization
  - arm-architecture
atom_type: insight
visibility: private
ingested_at: '2026-09-26T23:13:21.995Z'
source_hash: 'pending:0dcb5ce53fed9fdf'
source_kind: put_page
source_slug: changelog
extracted_at: '2026-09-26T23:13:21.952Z'
extracted_by: extract_atoms-v0.41.2.1
ingested_via: put_page
source_quote: >-
  Switched to GitHub's native `ubuntu-24.04-arm` runner, dropped `linux/amd64` +
  the QEMU setup step, target `linux/arm64` only. Observed `docker` job time
  dropped from ~15min31s to ~1-2min.
virality_score: 72
emotional_register: practical
managed_extraction: true
source_quote_offset:
  - 2501
  - 2689
source_quote_verified: true
---

Emulating ARM architectures on standard x86 CI runners introduces severe performance overhead via QEMU. When deploying exclusively to ARM-based servers, eliminating cross-compilation and switching to native ARM runners can cut build times from fifteen minutes down to under two minutes.
