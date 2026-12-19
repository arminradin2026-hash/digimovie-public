# DigiMovie — project decision log

This is a curated decision/outcome log, not a verbatim transcript of every ChatGPT message. It records durable choices and milestones needed to continue the project.

## Project origin and ownership context

- The owner states that DigiMovie is their business and that the Android and Windows apps were commissioned from a development team.
- The owner later no longer had the original source project; the remaining Android and Windows installer binaries became the recovery inputs.
- The owner reports that the former development team said it had not retained source backups after the temporary engagement ended.
- The original development contract and any detailed source-code/IP assignment have not been independently reviewed in this reconstruction.

## Technical decisions

1. Preserve original APK and EXE unchanged and record SHA-256 hashes.
2. Keep forensic extraction, AOT/DAE research, original assets and unreviewed documents separate from any public source mirror.
3. Treat DAE pseudocode as decompiler output, not original source.
4. Reimplement only what can be supported by AOT/asset evidence; label unknowns rather than guessing.
5. Keep network, credentials, device storage, payment and MediaKit operations behind injected interfaces until separately implemented and reviewed.
6. Use GitHub Actions to validate Android and Windows independently.
7. Pin CI to Flutter 3.50.3 after the first full successful build.
8. Keep the forensic repository private; a public release must use a separate clean repository.
9. Never publish Debug APK/Windows bundles as production installers.

## Key CI decisions and outcomes

- Early CI runs surfaced analyzer treatment of decompiler evidence, 26 informational analyzer notices, widget test hit-testing/viewport issues, marker-case expectations and a real home-layout overflow.
- The workflow was corrected without disabling production assertions or suppressing warning/error-level analyzer failures.
- Run #7 passed both platforms, 83 tests each, and debug builds.
- Run #15 revalidated post-merge docs and Flutter pin.
- Run #16 and #17 revalidated the later project-history, release-checklist, artifact-audit and roadmap documents.
- Run #18 validated the asset-free candidate on Android and Windows; all 83 tests and debug builds passed on both.

## Product/business direction from the owner

- The owner wants a public and durable record of the project and, ultimately, a public source release with free Android and Windows apps.
- The owner wants the initial launch to be completely free for users, including the intended core service and core features, to build awareness and a user base.
- After a meaningful audience and retention are demonstrated, the preferred direction is Freemium: optional paid advanced value while retaining a genuinely useful free tier.
- A sudden hard paywall after a free launch is not the preferred strategy because it can damage trust and retention.
- No revenue forecast or success guarantee has been made; streaming delivery cost and content rights can make growth loss-making.

## Public release boundaries

- Preserve the full forensic repository privately.
- Make a new public repository with a clean history.
- Publish only rights-cleared source and documents; exclude original assets/fonts and raw binary/decompiler evidence unless separately authorised.
- Confirm the original development contract, third-party licences and media catalogue rights.
- No open-source licence has been applied pending review.
- The GitHub integration used here does not expose repository creation or visibility changes. On 2026-12-19, the owner created the separate public repository \`arminradin2026-hash/digimovie-public\` and granted the connected GitHub integration access. Its first publication is a documentation-only snapshot with a clean history; the private forensic repository and the candidate branch remain private.
