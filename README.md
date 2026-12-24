<div align="center">
<h1>SYNQ</h1>
<p><strong>Read your body. Find your rhythm.</strong></p>
<p>A native, local-first wellness companion for iPhone and compatible wearable hardware.</p>
<p><a href="https://github.com/ank32123/synq-ios/releases/tag/v0.73.4"><strong>Download public beta · v0.73.4</strong></a> · <a href="INSTALL.md">Installation guide</a> · <a href="https://github.com/ank32123/synq-ios/issues">Feedback</a></p>
<p>iOS 17+ · Free personal testing · Experimental beta</p>
</div>

<p align="center"><img src="synq-today.png" width="46%" alt="SYNQ Today dashboard design mockup"> <img src="synq-sleep.png" width="46%" alt="SYNQ Sleep design mockup"></p>

## Your wellness, in one place

SYNQ explores a more considered way to understand daily activity, training, sleep and recovery. Designed around a calm, data-rich interface, it brings compatible sensor readings and optional Apple Health history together locally on your iPhone.

| Experience | What it offers |
|---|---|
| Today | Live heart rate, recovery estimates, daily effort and sleep summaries |
| Sleep | Estimated sleep timing and available stage evidence; uncertain or missing data remains visible |
| Train | Workout sessions, heart rate zones and effort trends |
| Journal & trends | Personal logs, history and longer-term patterns |
| Data sources | Compatible WHOOP 4 Bluetooth readings and optional Apple Health or supported history imports |

<p align="center"><img src="synq-train.png" width="64%" alt="Active workout design mockup"> <img src="synq-trends.png" width="30%" alt="Trends design mockup"></p>

*Design mockups show illustrative values and may differ from the current beta; they are not clinical validation or evidence of individual health outcomes.*

## Get the beta

1. Download [SYNQ v0.73.4 build 87 (IPA)](https://github.com/ank32123/synq-ios/releases/download/v0.73.4/SYNQ-v0.73.4-build87.ipa) from the official release.
2. Check the SHA-256 checksum alongside the IPA and use [Sideloadly](https://sideloadly.io/) with your own Apple Account to sign and install it. This file is **not installable by tapping it in Safari**. SideStore and AltStore are possible alternatives, not yet verified for SYNQ.
3. Open SYNQ, connect a compatible wearable and grant Apple Health permission only if you want to use those data. Read the [full installation guide](INSTALL.md), including free signing renewal and backup precautions.

**Beta validation:** A separately signed build 87 was installed and launched on an iPhone 15; the owner confirmed Bluetooth pairing, live HR and Apple Health import. Offline regression tests passed for sleep, recovery and sensor parsing. Overnight capture, broader device coverage, seven-day renewal and update preservation remain under evaluation. The exact public package has not been separately installed. HealthKit depends on signing entitlements.

## Privacy & feedback

SYNQ is designed to process and store wellness data locally. Read the [privacy notes](PRIVACY.md). Please report reproducible issues without sharing health exports, personal records, credentials, pairing files or identifying logs.

SYNQ is a design and engineering passion project by **Ankit Kortikar**. It is free for personal noncommercial evaluation under the [beta testing terms](LICENSE.md). [Third-party notices](THIRD-PARTY-NOTICES.md) apply separately. This repository hosts releases and documentation, not the Xcode source project.

Not a medical device or diagnostic service. Independent project; not affiliated with or endorsed by WHOOP, NOOP or Apple.
