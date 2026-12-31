# Pineyear public pages

Serve this directory at the HTTPS root of pineyear.app. The pages require no JavaScript, analytics, remote fonts, cookies or build step. Preserve directory indexes and apply the rules in `_headers` on every response. Keep this README outside the published files.

## Publication checklist

These are release drafts. Replace every marker and the reserved mail destination in all three languages before publishing.

| Value | Owner supplies |
| --- | --- |
| `[OWNER_OPERATOR_PLACEHOLDER]` | Public legal name of the service operator and data controller |
| `[OWNER_ADDRESS_PLACEHOLDER]` | Public service or correspondence address |
| `[OWNER_PRIVACY_EMAIL_PLACEHOLDER]` | Monitored contact for privacy and child data rights |
| `[OWNER_DELETION_EMAIL_PLACEHOLDER]` | Monitored account deletion mailbox, printed for people without an email client |
| `deletion@example.invalid` | Replace in each mailto link with the validated deletion mailbox |
| `[OWNER_EFFECTIVE_DATE_PLACEHOLDER]` | Approved effective date of the policies |

Review docs/21 sections 2–4 with the operator. Confirm processing locations, subprocessors, legal bases, international transfers, retention and complaint handling for the actual launch markets. Verify production purge jobs, backup expiry and replay of erasures. Verify clinical register versions, dates and rights before release.

- [ ] Verify the external S3 deletion worker and lifecycle rules, including tag objects, late uploads, older versions and restore replay. Retain evidence before publishing any retention timeline.
- [ ] Reconcile the signed release's `PrivacyInfo.xcprivacy`, Android `INTERNET` permission, actual network traffic and store disclosures. Resolve discrepancies before publication.
- [ ] Wire a live `EmailCodeSender` and verify code delivery before enabling or advertising email sign-in.

Check that https://allennkp.github.io/pineyear-legal/privacy/, https://allennkp.github.io/pineyear-legal/terms/, and https://allennkp.github.io/pineyear-legal/delete-account/ work without login, redirects to an app, or a subscription. Test each mail link with a synthetic request, ownership verification and the sole-admin procedure. Use the [Google Play account deletion requirements](https://support.google.com/googleplay/android-developer/answer/13327111?hl=en) and [Apple account deletion guidance](https://developer.apple.com/support/offering-account-deletion-in-your-app/) for the final store review. Confirm the deployed headers, 200% zoom, keyboard focus and dark mode.

## Synthetic demo

From the project root run `python3 scripts/generate_demo_seed.py --output /private/tmp/pineyear-demo.json`. Import into an empty synthetic profile through the archive restore flow. The reference date is 24 December 2026. Use the Hong Kong and mainland China packs for comparison. The archive contains raw growth observations, and the app applies its normal age correction and LMS calculations. The demo creates no login, purchase or cloud entitlement. Keep reviewer credentials outside this directory and Git.
