# Install SYNQ public beta

Requires iPhone with iOS 17 or later, a Mac or Windows computer for the verified Sideloadly route, and your own Apple Account. The app is experimental; please read [beta terms](LICENSE.md).

## Verified route: Sideloadly

1. Download the IPA and checksum from [GitHub Releases](https://github.com/ank32123/synq-ios/releases/tag/v0.73.4).
2. Verify the file with `shasum -a 256 SYNQ-v0.73.4-build87.ipa` on macOS, or `Get-FileHash SYNQ-v0.73.4-build87.ipa -Algorithm SHA256` in Windows PowerShell. Compare with the release's SHA-256 value.
3. Download Sideloadly only from https://sideloadly.io/. Plug in and unlock the iPhone, select it and the IPA, and sign with your own Apple Account. Refer to the [official FAQ](https://sideloadly.io/faq) for prompts or issues. Developer Mode/trusting your own developer account may be required by iOS.
4. Launch SYNQ and follow onboarding. Connect the compatible band and optionally grant Apple Health read permissions.
5. Free personal provisioning expires after seven days; refresh before expiration. Apple limits Personal Team provisioning. See https://developer.apple.com/help/account/basics/about-your-developer-account/.

## Other installation options (not yet verified for SYNQ)

[SideStore](https://docs.sidestore.io/docs/installation/prerequisites) and [AltStore Classic](https://faq.altstore.io/altstore-classic/your-altstore) can import IPAs with their own signing setup. A SYNQ app source for automatic discovery is not yet validated. Avoid third-party signing resellers; never share passwords, pairing files or private signing keys with SYNQ.

## If updating or changing signing method

Keep an existing installation intact until a backup and migration are verified. A signing or bundle-ID change can produce a separate app container. Data retention and automated renewal have not yet been verified in the beta. Apple Health capabilities depend on entitlements; if unavailable, use supported historical imports and compatible band readings where available. Do not assume missing readings are measurements.
