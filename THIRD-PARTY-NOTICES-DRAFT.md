# SYNQ third-party provenance checkpoint (private; not final)

Checked 25 December 2026. This is a working inventory, not a grant of rights or legal clearance. The public release must use only rights-cleared material and include actual applicable license notices. No app binary has been published.

| Component | Evidence checked | Treatment before publication |
|---|---|---|
| Overused Grotesk | Three font files and packaged OFL.txt (copyright 2023–2024 Bao Nguyen/RandomMaerks); upstream https://github.com/RandomMaerks/Overused-Grotesk/blob/main/LICENSE.txt identifies SIL OFL 1.1. | Retain exact bundled OFL.txt and verify font revision/unchanged names. |
| WHOOP 4 protocol | `Whoop4Frames.swift` identifies independently written Swift and links to public protocol facts in NOOP documentation; upstream NOOP LICENSE distinguishes protocol facts from its own code and documentation. | Preserve reference attribution. Review the exact provenance of implementation and any copied expressive code; do not redistribute a work with unconfirmed rights. |
| NOOP source/documentation | https://github.com/ryanbr/noop/blob/main/LICENSE and https://github.com/ryanbr/noop/blob/main/ATTRIBUTION.md. Current upstream uses PolyForm Noncommercial 1.0.0 for its original code and docs; third-party works have separate terms. | If any portion is incorporated, determine exact revision and license coverage, include required notices and license terms/URL, confirm noncommercial use, or independently replace. Do not rely on current main's license for an unspecified past revision. |
| NOOP upstream WHOOP 4 community work | NOOP attribution points to johnmiddleton12/my-whoop, now redirected to wearable. | Exact referenced revision and rights not verified. Do not assume permission for copied code. |
| Wearable model | Bundled WHOOP_4_band_and_battery.usdz has unresolved rights. | Excluded from isolated test IPA; built-in generic symbol is fallback. Keep excluded from public builds unless verified, or create an original generic asset. |
| Sleep soundscapes | Local deterministic generator and matching named WAV files exist; no third-party recording established. | Establish file provenance and rights, or replace/omit uncertain sound files. No audio regeneration performed. |
| Apple SDK/system components | Xcode project imports native SDK frameworks, no external Swift packages declared in project file. | Review final linked binary/resources; no independent third-party library licenses found in project configuration. |
| SYNQ brand/icon | Local original SVG and icon generator exist. | Owner confirms brand/source rights; perform name clearance where necessary. |

## Conditional NOOP notice

The following is the notice identified in the current upstream NOOP license. Include it and the license link if applicable to actually distributed material after exact-version review. This does not assign NOOP's license to SYNQ's own original code.

Required Notice: Copyright 2026 NoopApp

PolyForm Noncommercial License 1.0.0: https://polyformproject.org/licenses/noncommercial/1.0.0

## Independence

SYNQ is an independent wellness project. References to other products identify interoperability or research; they do not imply endorsement or license to their artwork, executable code, or branding.
