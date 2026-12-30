# Wakil iOS Builder

Standalone GitHub Actions builder that compiles unsigned iOS `.ipa` releases from `laliguras101/WakilAI` on `macos-latest` **without** adding any CI files, commits, or iOS Firebase config files to the main project repository.

## Required Secret
- `GOOGLE_SERVICE_INFO_PLIST_B64`: Base64-encoded `GoogleService-Info.plist` for the iOS Firebase app (`np.gov.wakil.wakil-ai`).

## Usage
Trigger **Build & Release iOS IPA (External)** from the **Actions** tab or via CLI:

```sh
gh workflow run build-ios.yml -R 13hugol/wakil-ios-builder
```

Outputs are uploaded as workflow artifacts and published as GitHub Releases on this repository (tagged `ios-v<version>`).
