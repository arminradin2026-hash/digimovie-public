# DigiMovie — public project archive

**Snapshot date:** 2026-12-19  
**Repository:** [`arminradin2026-hash/digimovie-public`](https://github.com/arminradin2026-hash/digimovie-public)  
**Publication status:** documentation-only snapshot; application source is not published here yet.

This repository is intentionally separate from the private forensic workbench and starts with its own clean Git history. Its initial contents document the project's provenance, verified reconstruction milestones, business direction, current technical limits and publication safeguards.

## Verified technical milestone

The reconstructed workbench passed hosted GitHub Actions validation on Android and Windows. The separate asset-free candidate passed run #18 on both platforms. The current private main-branch validation subsequently passed run #19.

Toolchain used for the verified candidate: Flutter 3.50.3 / Dart 3.14.3. Run #18 verified package resolution, analyzer, all 83 unit/widget tests on each platform, Android debug APK build and Windows debug packaging/upload.

These are **debug validation results**, not proof of production readiness.

## What this repository contains

- A curated project history and decision log (not a verbatim ChatGPT transcript).
- Technical status and a report about the internal asset-free source candidate.
- A licence/rights status note.
- The current free-launch and later Freemium business hypothesis.
- A SHA-256 manifest for the documentation files in this snapshot.

This first public snapshot deliberately contains **documentation only**. It does not contain application source code, app binaries, original installers, original fonts/images, raw forensic extraction, DAE/JADX output, or unreviewed private documents.

## Product and launch direction

The intended initial launch is completely free for users: free app access and a free core service/feature set. Once a meaningful audience and retention have been demonstrated, the plan is to consider a Freemium model with optional paid advanced value while retaining a genuinely useful free tier. This is a product direction, not a claim that the service is currently live or production-ready.

## Why the source is not included yet

The reconstructed source is an evidence-led reimplementation, **not the original developer source**. Before publishing code, the original development agreement and IP/source assignment, third-party package and asset licences, and media catalogue/distribution rights need review. No open-source licence is applied to this snapshot.

The asset-free source candidate remains in the private workbench because its Git history descends from the private forensic repository. It must not be copied by mirroring that history or exposed directly. Any later source release must be transferred as a reviewed snapshot into this separate repository with a clean history.

## Current engineering limitations

Live API transport, authentication/session handling, device storage, MediaKit runtime playback, download pipeline, payment integration, production signing and retail-device end-to-end testing remain incomplete. Debug CI success does not establish these systems are ready.

See [PROJECT_HISTORY.md](PROJECT_HISTORY.md), [TECHNICAL_STATUS.md](TECHNICAL_STATUS.md), [LICENSE_STATUS.md](LICENSE_STATUS.md) and [BUSINESS_MODEL_OVERVIEW.md](BUSINESS_MODEL_OVERVIEW.md) for details.
