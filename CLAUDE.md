# Atticmind support

This public GitHub repository provides the support README and the iOS and Android privacy policies. See the [workspace guide](../CLAUDE.md) when working in the full workspace.

- Preserve the support repository name and the published policy paths `privacy-policy.md` and `privacy-policy-android.md`. The apps and store listings point to these URLs.
- Check help text against the relevant app's Settings labels, current release behavior, and parity notes. Cover shared flows once and call out platform-specific account, purchase restoration, and backup steps.
- iPhone and iPad use iCloud sync. Android v1 uses manual ZIP export and import, with automatic Google Drive backup disabled. Use the store account that originally bought Unlimited to restore it.
- Before editing privacy disclosures, verify data handling, SDK behavior, permissions, and release flags for the affected platform. For Android, run `android-skills:play-policy-insights` from the Android repo and cross-check its [Play policy audit](../android/docs/play-policy-audit.md) and [listing disclosures](../android/docs/play-listing.md). For iOS, check the [release checklist](../ios/docs/release-checklist.md) and shipped app behavior. Confirm the Android policy's Drive wording against the build before Play publication.
- Check Markdown links and review the public diff locally. Get the user's approval for each GitHub push or PR creation or update.
