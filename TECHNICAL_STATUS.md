# DigiMovie — verified technical status

## Hosted CI results

The asset-bundled reconstruction passed runs #7, #15, #16 and #17. The asset-free source candidate passed run #18. All were executed using Flutter 3.50.3 / Dart 3.14.3.

Run #18 candidate validation:
- Android and Windows analyzer passed.
- All 83 unit/widget tests passed on both platforms.
- Android debug APK build and upload succeeded.
- Windows debug build, packaging and upload succeeded.

## Asset-free candidate output integrity

- Android debug APK: 148,521,249 bytes; SHA-256 \`3a16bee08c8a6b9eeb62938a3269fad74a8cf94064dcc07d44b212815024e679\`; archive integrity passed.
- Windows debug ZIP: 34,043,069 bytes; SHA-256 \`31d9706f0cfb8600873b12e4500c14391eb318c2c2547ffacf00725d5125ff7a\`; archive integrity passed.
- Both candidate packages were checked for original asset path/font/document markers; none were found.

## Implementation boundary

Not yet production-integrated:

- Concrete API transport and complete request/response semantics.
- Sign-in, registration, session refresh and secure token storage.
- Actual SharedPreferences/device storage adapter.
- MediaKit runtime, real stream/source selection, playback lifecycle and platform plugins.
- Real download manager and filesystem handling.
- Payment provider integration and live subscription entitlements.
- Release identifiers, signing and store packaging.
- End-to-end tests on retail Android phones and clean Windows computers.

The outputs are debug builds of a reconstructed workbench, not production release installers.
