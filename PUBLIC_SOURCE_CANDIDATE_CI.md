# Asset-free public-source candidate — CI report (run #18)

## Purpose

This report documents an internal candidate branch that removes original app assets, fonts, documents, fixed API host and detailed forensic evidence before a possible public source release.

## Sanitization changes

- Removed \`assets/\`, \`analysis/\`, \`evidence/\`, \`tool/\` directories from the candidate tree.
- Removed private source checksums and private forensic upload/security notes.
- Replaced four direct original logo/image calls with generic Flutter Material icons and placeholder containers.
- Removed \`IRANYekanX\` font registration and original font declarations.
- Replaced the fixed API base URL with compile-time \`DIGIMOVIE_API_BASE_URL\` defaulting to \`https://example.invalid/api/app/v1\`.
- Retained 48 Dart source files and 17 Dart test/support files.

## Hosted CI result

Run #18 passed on Android and Windows using Flutter 3.50.3 / Dart 3.14.3:
- Package resolution passed.
- Analyzer passed.
- All 83 unit/widget tests passed on each platform.
- Android debug APK build and upload passed.
- Windows debug build, ZIP packaging and upload passed.

## Artifact integrity

| Output | Size | SHA-256 |
|---|---:|---|
| Android APK | 148,521,249 bytes | \`3a16bee08c8a6b9eeb62938a3269fad74a8cf94064dcc07d44b212815024e679\` |
| Windows debug ZIP | 34,043,069 bytes | \`31d9706f0cfb8600873b12e4500c14391eb318c2c2547ffacf00725d5125ff7a\` |
| Android outer Actions ZIP | 69,917,282 bytes | \`a683e106413b46d27154a591b4c05b1e7cb33af61ffeb787b07f083d876055fc\` |
| Windows outer Actions ZIP | 33,885,774 bytes | \`502ebb2b504ce29fb11bcc155bb0b975743047c47937fa752aa295f0b3a8a7b8\` |

Both extracted candidate packages passed ZIP integrity checks. Inspection found no original app asset paths, IRANYekanX font or unreviewed PDF markers.

## Publication restriction

The candidate is still private and in Draft PR #3. Its branch descends from the full private forensic repository Git history. Do not make it public directly or merge it into the forensic main branch. The final public repository must be separate, have a clean root commit and contain only rights-cleared material.

The candidate remains an evidence-led reimplementation, not the original developer source. Rights review, real-device QA, production signing and runtime integrations remain outstanding.
