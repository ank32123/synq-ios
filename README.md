# SYNQ

A native, local-first wellness companion for compatible wearables. SYNQ brings together activity, training, sleep, recovery estimates and your personal trends in a single iPhone experience.

**Status: private development candidate. Public downloads are not available yet.** This repository kit is documentation-only until distribution rights and a real-device installation test have been completed.

## Planned installation

SYNQ is intended to be available free of charge through GitHub Releases. Users will sign the native iOS app using their own Apple Account, rather than purchasing a developer membership or using the App Store to distribute SYNQ.

- **Recommended:** SideStore (one-time computer setup; subsequent installation and refresh on the iPhone).
- **Alternative:** AltStore Classic (requires AltServer nearby for installation and refresh).
- **Fallback:** Sideloadly (Mac or Windows).

See [Install guide](INSTALL.md). The eventual public release will have its own SHA-256 digest and an AltStore-compatible app source for convenient updates.

## Compatibility

- Native iPhone app, iOS 17.0 or later.
- Direct Bluetooth support is being developed and tested for compatible WHOOP 4.0 hardware; other devices are not guaranteed.
- Apple Health is optional and requires valid entitlement provisioning and user permission. Installation method can affect its availability.
- Wellness metrics are estimates; SYNQ is not a medical device or a source of medical diagnosis.

SYNQ is an independent project and is not affiliated with or endorsed by WHOOP, NOOP, or Apple. Their names identify compatibility or referenced services only.

Please do not post health exports, band logs, credentials or personally identifying diagnostics to public issue reports.

See [release preparation](RELEASE-CHECKLIST.md). No app code, user health data, third-party artwork or IPA is included in this documentation kit.
