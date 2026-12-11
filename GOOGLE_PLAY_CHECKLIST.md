# Google Play release preparation — PUSH Car's Beta

## Project configuration updated
- Android application ID: `com.push.pushcarsbeta` (keep this unchanged after first publication).
- Version: `1.1.0`, versionCode `2`.
- Target/compile SDK: Android 16 / API 36.
- Release AAB workflow: `.github/workflows/build-play-aab.yml`.
- Release bundle is signed using an upload key supplied through GitHub Actions secrets.

## Required before building the signed AAB
A responsible adult should create and securely store the upload key, then open the GitHub repository's Settings → Secrets and variables → Actions and add these repository secrets:
- `PLAY_STORE_UPLOAD_KEYSTORE_BASE64` — Base64 text of the upload keystore file.
- `PLAY_STORE_UPLOAD_STORE_PASSWORD`
- `PLAY_STORE_UPLOAD_KEY_ALIAS`
- `PLAY_STORE_UPLOAD_KEY_PASSWORD`

Keep the keystore and passwords private. Do not commit them to the repository or send them in chat.

Then open Actions → Build PUSH Car's Beta Google Play AAB → Run workflow. Download the `PUSH-Cars-Beta-Google-Play-AAB` artifact only after the run succeeds.

## Still needs human / Play Console completion
- Complete and publish `PRIVACY_POLICY_DRAFT.md` at a public HTTPS webpage; replace the placeholders with the responsible developer's public name and privacy contact, and verify every disclosure against the final build. Add the policy link in the app and Play Console listing.
- Prepare store listing: short description, full description, app icon, feature graphic, phone/tablet screenshots, and localized listing text.
- Complete Data safety, Ads, App access, Target audience and content, Content rating, and other declarations shown in Play Console. Answer from the actual shipped build and all included SDKs.
- Confirm map/resource provider terms and attribution requirements; verify the exact external services and network behavior.
- Test the release build on supported phones and tablets, including offline behavior, orientation, menu visibility, local level saving, and app restart.
- Confirm all music/assets are licensed for distribution. Do not claim rights to third-party Geometry Dash music unless permission/license is held.
- Check Play Console's current testing requirements for the developer account and complete any required closed test before production.
- Create the app in Play Console under the responsible adult's developer account and submit it for review.

## Important
This repository preparation does not guarantee Google Play approval. The developer must supply truthful policy declarations, contact information, rights/permissions, signing key, and any account verification required by Google Play.
