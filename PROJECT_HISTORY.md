# DigiMovie reconstruction — public project history

Last updated: 2026-12-19.

## Background and goal

DigiMovie is an existing Android and Windows application. Its owner reports that the original apps were commissioned from a development team. When the source project was later unavailable, the remaining installers became the basis for an evidence-led reconstruction.

The project goal is to preserve provenance, reconstruct a maintainable Flutter/Dart workbench from available evidence, validate Android and Windows builds, and ultimately prepare a rights-cleared public source release and free-distribution apps.

This is not the original developer source and does not claim byte-for-byte recovery.

## Input provenance

- Android APK SHA-256: \`69d1a0aaf21a99d737d09e768c379a02d1aea70bf3cdae666b4d3374e3168231\`
- Windows installer SHA-256: \`f14052a43816eb091984e4c597db29bd02451639b739ee822f1c4dc23f0a2e4b\`

The original installer binaries are intentionally not included in this public documentation snapshot.

## Evidence and extraction

- Android APK extraction: 646 entries.
- Windows Inno Setup 6.5.2 payload: 203 files extracted and integrity-tested.
- JADX fallback output: partial only; the run reported 63 processing errors and is not described as a clean decompile.
- DAE pseudocode inventory: 831 Android and 993 Windows files. These are decompiler outputs, not original source-file counts.
- Android AOT payload: ARM64 \`libapp.so\`.
- Windows AOT payload: x86-64 ELF \`app/data/app.so\`.
- Shared library paths: 149; 110 of 115 shared-path assets compared byte-identical.

## Reconstruction milestones

| Phase | Result |
|---|---|
| 04 | Core reconstruction plan and evidence-led work breakdown. |
| 06 | Dart model/service foundation; auth/session contracts; endpoint evidence. |
| 07 | Flutter navigation and conservative Android/Windows UI shells. |
| 08 | Player configuration catalogue and evidence-backed player options. |
| 09 | Windows desktop account routes and account-screen variant. |
| 10 | Offline API contract tests and in-memory recording transport. |
| 11 | Confirmed player preference persistence mappings. |
| 12 | Reconstructed player controls behind injected boundaries. |
| 13 | Season/episode selector and JSON adapters. |
| 14 | Next-episode suggestion card/policy with explicit callbacks. |
| 15 | Playback-quality and subtitle/codec evidence helpers. |
| 16 | Android startup preferences and observed font-size migration. |
| 17 | Resolution-label evidence parser. |
| 18 | Combined playback-variant inspector. |
| 19 | Windows viewed-progress policy using confirmed numeric gates. |
| 20 | Hosted CI workflow for Android and Windows. |
| 21 | Successful hosted CI verification, merge of CI fixes, publication-safety review, and an asset-free source candidate. |

## CI investigation history

The hosted validation required multiple evidence-led iterations:

1. Initial main-branch run: dependency resolution and runner generation worked; analysis then surfaced decompiler pseudocode/forensic material that should not be treated as application Dart source.
2. Run #2: analyzer found 26 informational deprecation notices on both platforms. CI was changed to \`flutter analyze --no-fatal-infos\`; warnings and errors remain blocking.
3. Run #3: tests exposed offscreen controls, a contradictory unchanged-position case, marker-case expectations and a real 34-pixel poster-shelf overflow. The shelf overflow was fixed in app UI; test assumptions were corrected to match observed case-sensitive behaviour.
4. Run #4: cancelled because a newer commit triggered the workflow's cancel-in-progress policy.
5. Run #5: remaining test failures included subtitle-size control hit-testing, a case-sensitive codec/container marker expectation, account navigation selection and episode callback selection.
6. Run #6: the remaining failure was the episode-selection callback test. Its synthetic viewport clipped a 16:9 card; it was changed to a phone-width viewport rather than weakening the production callback or disabling the assertion.
7. Run #7: first full success. Both Android and Windows passed analyzer, all 83 tests, debug builds and artifact uploads.
8. Runs #8–#14: intermediate main-branch documentation commits triggered overlapping runs; superseded executions were cancelled by the workflow concurrency policy. They were not code-test failures.
9. Run #15: re-verification after toolchain pin and project-document updates. Both jobs passed package resolution, analyzer, all 83 tests, debug builds, packaging and uploads.
10. Run #16: verified project history, roadmap and release-checklist updates on main.
11. Run #17: verified the later private history and file-audit updates on main.
12. Run #18: verified the asset-free source candidate on Android and Windows. Both platforms passed analyzer, all 83 tests, debug builds and artifact uploads.

## Asset-free candidate milestone

A separate candidate branch was prepared with:
- Original app assets/fonts/documents removed.
- Generic Flutter icons/containers replacing original app logo and image placeholders.
- System font fallback replacing original IRANYekanX font registration.
- Fixed API host replaced by a compile-time \`DIGIMOVIE_API_BASE_URL\` setting with a non-production default.
- Raw forensic evidence directories and private repository notes excluded.
- Reconstructed Dart source and all tests retained.

This candidate passed hosted run #18. It remains an internal candidate: its Git history descends from the private forensic repository and it must not be made public directly. On 2026-12-19, a separate public repository (\`arminradin2026-hash/digimovie-public\`) was created and connected. Its initial publication is documentation-only, with an independent clean history; the candidate source has not been copied into it.

## Current implementation boundary

The tracked reconstruction contained 48 Dart source files and 17 Dart test/support files. Network/API, authentication, payment, device storage, downloads and MediaKit runtime adapters remain incomplete. Debug build success does not establish production readiness.

## Owner direction and business hypothesis

The owner wants a public and durable record of the project and, ultimately, a rights-cleared public source release with free Android and Windows apps. The intended initial launch is completely free for users, including the intended core service and core features, to build awareness and a user base.

After a meaningful audience and retention have been demonstrated, the preferred direction is Freemium: optional paid advanced value while retaining a genuinely useful free tier. This is a testable business hypothesis, not a guarantee of success.

## Public-release boundary

This initial public snapshot intentionally excludes source code and all proprietary/original application payloads. A complete public source release requires confirmation of the original development contract, code ownership/assignment, third-party licences and media distribution rights. The full forensic workbench and the candidate branch with inherited private history must remain private. Any later source release must be transferred as a rights-reviewed snapshot into the separate public repository, without importing private Git history.
