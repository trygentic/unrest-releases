# Unrest releases

Downloads for the Unrest Launcher and GameGen.

Get the latest build from the [Releases](https://github.com/trygentic/unrest-releases/releases) page.
Each release lists a `SHA256SUMS` file; check a download against it before running it.

These are beta builds:

- **macOS (Apple Silicon):** check the release notes for Apple signing and notarization status. Signed and notarized releases open with a double-click.
- **Windows (x64):** SmartScreen may warn about an unrecognized app; choose **More info**, then **Run anyway**.
- **Linux (x64 and ARM64):** the launcher is an AppImage, in releases that include it: `amd64` for x64, `aarch64` for ARM64. Make it executable (`chmod +x Unrest_*.AppImage`), then run it. GameGen is not available on Linux.

This repository holds release packages and the workflow that builds them. The source lives elsewhere.

## Checking Apple signing settings

After changing Apple signing credentials or accepting a new developer agreement,
run **Check Apple signing** before starting a full release:

```sh
gh workflow run apple-preflight.yml --repo trygentic/unrest-releases
```

It uses the release's existing signing script to import the Developer ID
certificate and ask Apple whether notarization access works. It does not build,
sign, upload, or publish an app. Its temporary keychain and key file are removed
even if a check fails.

## The product catalog (DamnationX)

Launchers built with the `UNREST_PRODUCT_TUF_ROOT` and `UNREST_PRODUCT_TUF_URL`
variables also read a signed, chunked product catalog in a DigitalOcean Spaces
bucket. **Publishing to it is live at once**; there is no draft.

```sh
# Publish a DamnationX release (each SHA-256 from DamnationX's own release record):
gh workflow run damnationx-catalog.yml --repo trygentic/unrest-releases \
  -f release=v1.6.0-beta.13 \
  -f archives='damnationx-game-and-launcher-1.6.0-beta.13-macos26.2-arm64.tar.gz=<sha256> damnationx-game-and-launcher-1.6.0-beta.13-windows-x64.zip=<sha256>'

# Renew targets and snapshot when "catalog timestamp" says they expire soon:
gh workflow run catalog-timestamp.yml --repo trygentic/unrest-releases -f resign=true
```

`catalog timestamp` also runs every three days on its own. GitHub turns that
schedule off after 60 days without a commit here; re-enable it under Actions
if that happens, or launchers stop accepting the catalog a week later.
