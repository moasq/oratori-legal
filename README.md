# oratori-legal

Legal and support pages for the Oratori iOS app, served via GitHub Pages.

## Live URLs (after Pages is enabled)

- About: https://moasq.github.io/oratori-legal/about/
- Privacy: https://moasq.github.io/oratori-legal/privacy/
- Terms: https://moasq.github.io/oratori-legal/terms/
- Support: https://moasq.github.io/oratori-legal/support/

## Publishing

1. Push `main` to GitHub.
2. Repo → Settings → Pages → Source = `Deploy from a branch`, branch = `main`, folder = `/` (root).
3. Wait ~1–3 minutes for first deploy. Verify each URL returns HTTP 200.

Apple App Review cross-checks the Privacy Policy content against the App Privacy questionnaire in App Store Connect — keep the two in sync.

## Placeholders still to fill

Before publishing, grep for `{{` in every `.md` file and replace the placeholder tokens with real values:

| Placeholder | Where it appears | Value to supply |
|---|---|---|
| `{{LEGAL_ENTITY}}` | privacy, terms | Individual name or registered company |
| `{{CONTACT_EMAIL}}` | every page | Single support/privacy email |
| `{{BACKEND_DOMAIN}}` | privacy | e.g. `api.example.com` |
| `{{JURISDICTION}}` | terms | e.g. `State of Delaware, USA` |
| `{{RETENTION_POLICY}}` | privacy | e.g. `audio is deleted within 7 days; analysis scores are retained for the life of the subscription` |
| `{{DIAGNOSTICS_DESCRIPTION}}` | privacy | one line on crash / analytics SDKs, or `We do not collect diagnostics beyond what Apple supplies in aggregate crash reports.` |
| `{{EXTRA_SDKS_BLOCK}}` | privacy | extra third-party SDKs (Sentry, Mixpanel, etc.) or blank |
| `{{ADDITIONAL_SECURITY}}` | privacy | one line on any encryption-at-rest practices, or blank |
| `{{LAST_UPDATED_DATE}}` | privacy, terms | Today's date in ISO format |
| `{{APP_STORE_ID}}` | index | The numeric App Store ID, once the app record is created |
