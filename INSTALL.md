# Install SYNQ (draft instructions for a future approved release)

There is no public download at present. Do not download an IPA claiming to be SYNQ from an unofficial site. The following describes the intended supported routes once a release passes validation.

## Recommended — SideStore

1. Follow the [official SideStore prerequisite guide](https://docs.sidestore.io/docs/installation/prerequisites) and [installation guide](https://docs.sidestore.io/docs/installation/install). Initially you need a computer, USB connection, Wi-Fi, your own Apple Account and LocalDevVPN. Developer Mode and trusting your own developer account may be required by iOS.
2. Once SideStore is working, open the SYNQ GitHub Releases page on iPhone and download the approved IPA to Files. In SideStore, open My Apps and use the plus/import action to select the IPA. Keep SYNQ's Live Activity extension if supported; verify the permission details before signing.
3. When the SYNQ source is published, add its raw JSON URL using Browse/Sources, Add Source. New release entries will appear in SideStore. See [SideStore's app source guide](https://docs.sidestore.io/docs/advanced/app-sources).
4. Free Apple Account signatures expire after seven days. Refresh in SideStore before expiry while connected to Wi-Fi with LocalDevVPN active. Automated refresh is not guaranteed; monitor the days remaining. Re-pairing can require a computer if a device update invalidates its pairing file.

## Alternative — AltStore Classic

Follow [AltStore Classic](https://faq.altstore.io/altstore-classic/your-altstore). Install AltServer on a computer and set up AltStore on iPhone. Use the IPA import action or add the approved app source. AltServer must be available on the same network or via USB for signing and refresh. The same free-signing expiry applies.

## Fallback — Sideloadly

Use [Sideloadly's official site](https://sideloadly.io/). Connect the iPhone to the computer, select the approved IPA, sign with your own Apple Account and follow the official prompts. Enable Wi-Fi refresh only if it suits your setup. Free signing requires renewal every seven days. See the [official FAQ](https://sideloadly.io/faq).

## Important

- Use only an approved, owner-published IPA; compare the SHA-256 digest printed in the release notes.
- Do not share an Apple Account password, device pairing file, signing certificate or private key with SYNQ or a third-party signing reseller. SideStore, AltStore and Sideloadly have their own official account-signing workflows. Review those workflows and permissions.
- Apple limits free provisioning (including to three apps per device); the sideloader itself may consume a slot. See [Apple's developer account overview](https://developer.apple.com/help/account/basics/about-your-developer-account/).
- Back up your local data before moving from Xcode to a sideloader, changing signing method or bundle identifier, or reinstalling. Re-signing can create a separate app container; don't delete the previous installation until data is verified.
- HealthKit read and background delivery require appropriate entitlements. If your signing method cannot provision them, do not assume direct Apple Health sync works. Use supported manual imports or band readings where available. Verify actual sensor sync; the app must never invent missing readings.
- Refresh before the app expires so background collection is not interrupted. We have not yet verified fresh install, seven-day renewal, upgrade or HealthKit on an independently signed SYNQ release.
