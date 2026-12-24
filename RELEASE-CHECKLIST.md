# Maintainer publication gate

Candidate in the local project: SYNQ 0.73.4, build 87; iOS 17 minimum. Existing private debug IPA has been packaged and a separate private ad-hoc capability-template IPA verified locally. **Neither is a public production release.** No companion app has been installed through SideStore as part of this checkpoint.

## 1. Rights and provenance (blocking)

- [ ] Identify each third-party code portion and pin the exact upstream revision/license. Remove or independently replace any unlicensed portion, or obtain permission. Avoid distributing both source and compiled binaries until cleared.
- [ ] NOOP's published repository currently uses PolyForm Noncommercial 1.0.0. Review the exact version referenced, whether SYNQ is derived from it, noncommercial scope, required notices, and upstream dependency licenses. See https://github.com/ryanbr/noop/blob/main/LICENSE and https://github.com/ryanbr/noop/blob/main/ATTRIBUTION.md. Free distribution alone does not establish compliance.
- [ ] Confirm the right to distribute the included 3D wearable model; otherwise use an original generic model. Confirm typeface license and preserve OFL notice; verify sound and image provenance. Verify SYNQ brand ownership and name clearance.
- [ ] Prepare accurate acknowledgments and license notices for the actual contents. Do not assign a blanket open-source license to material you do not own. A public release-only GitHub repository does not require sharing the application source.
- [ ] Confirm legal rights for the free hobby distribution and avoid misleading compatibility or medical claims. Obtain advice if needed.

## 2. Build and validation (blocking)

- [ ] Resolve Xcode Release asset-catalog compilation error and rebuild from rights-cleared sources. Use Release (not Debug), consistent app/extension bundle IDs and increment build number. Keep the existing personal build unchanged.
- [ ] Prepare replaceable ad-hoc capability metadata for the main app and extension, without a personal provisioning profile or private signing identity. Verify archive structure, version, architecture, nested signature template, permissions and SHA-256. An ad-hoc signature is not an installable Apple developer signature.
- [ ] Test fresh SideStore install on iOS 17+ with user's personal Apple Account. Confirm launch, restart, HealthKit consent and genuine imported readings, BLE pair and background operation, overnight collection, Live Activity, and refresh/upgrade preserving data. Test AltStore Classic and Sideloadly separately; list only verified methods. If HealthKit cannot be provisioned, make the fallback transparent and test offline behavior.
- [ ] Test 7-day renewal; do not rely solely on background refresh. Back up all personal data first and do not delete existing SYNQ installation before verifying migration.
- [ ] Check build for accidentally embedded personal records, developer provisioning, credentials, debug tooling and third-party assets lacking clearance. Keep source project, logs and private archives out of the releases-only repo.
- [ ] Finalize privacy/support contact and permission notices; verify no telemetry or data export without user action. Verify wellness claims, limitations and consent.

## 3. GitHub and app source (after all gates pass)

- [ ] Create a new release-only repo under the owner's GitHub account (suggested name `synq-ios`). Begin private; publish documentation and approved binaries only when ready. Do not upload the entire working directory or old development ZIPs.
- [ ] Add cleared README, install docs and notices; add a real icon with confirmed rights. Create a tagged GitHub release matching the approved version. Attach IPA and SHA-256, compatibility, limitations, release notes and license notices.
- [ ] Verify the download from Releases on an iPhone. Fill the AltStore/SideStore source from `altstore-source.template.json`: replace all placeholders, match the actual Info.plist and entitlements, size in bytes and confirmed HTTPS URLs. Use the current schema at https://faq.altstore.io/developers/make-a-source. No marketplaceID (this is not a notarized marketplace release).
- [ ] Verify source JSON on both SideStore and AltStore Classic. Only then rename the completed JSON `altstore-source.json`, publish it and share the actual raw GitHub URL. Test install and update against the published source. Each new release gets a distinct version/build and new digest.
- [ ] Keep a rollback copy, no silently replacing existing published binaries. Use issues for sanitized bug reports, not personal health data.
