# CertWatch releases

Signed, notarized `.dmg` releases of **CertWatch**, a macOS menu-bar app that monitors Apple Developer certificates and provisioning profiles.

## Download

Grab the latest DMG from the [Releases page](../../releases).

## Install

1. Download `CertWatch-<version>.dmg` from Releases.
2. Open the DMG, drag `CertWatch.app` to `/Applications`.
3. Launch it. macOS will prompt once ("downloaded from the Internet") — click Open.
4. The menu-bar icon appears. Click it to open the popover. No Dock icon, pure menu-bar agent.

## Features

- Reads certificates from your macOS Keychain and provisioning profiles from `~/Library/MobileDevice/Provisioning Profiles` and `~/Library/Developer/Xcode/UserData/Provisioning Profiles`.
- Groups everything by developer account.
- **Overview**: 90-day horizon histogram, at-a-glance stats, needs-attention and broken-profiles sections.
- **Certificates**: click any cert to see which provisioning profiles reference it.
- **Profiles**: grouped list with bundle ID, type, expiry, health bar.
- Local notifications at 30 days, 7 days, and 1 day before expiration.
- Read-only. No Apple login required. Nothing leaves your machine.

## Security

Every DMG here is:

- Signed with a **Developer ID Application** certificate (Team `QN66UQNDZR`, Achraf Trabelsi).
- Notarized by Apple, with the notarization ticket stapled into the `.app`.
- Verifiable locally:
  ```bash
  codesign -dv --verbose=4 /Applications/CertWatch.app
  spctl --assess --type execute -vv /Applications/CertWatch.app
  ```

SHA-256 checksums are listed in each release's notes.

## Source

The source repository is private. For bug reports or feature requests, open an issue on this repository.

## License

[MIT](LICENSE)
