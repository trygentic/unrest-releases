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

## Awaken

The release workflow builds Awaken only when its `awaken_release` input names a
tag, which must be `v` followed by the Awaken version in the source:

```sh
gh workflow run release.yml --repo trygentic/unrest-releases \
  -f tag=v0.1.6 -f awaken_release=v0.1.0-beta.1
```

Awaken is then built for the platforms of the run and, in a tagged run, signed
and added to the product list compiled into the launcher. Its archives are not
part of the draft release here. The launcher downloads them from the release
with that tag in `trygentic/awaken`, which the workflow cannot write to. It
leaves the files in the run's `awaken-release` artifact, kept for 14 days, and
the summary of the `awaken-bundle` job prints the commands to upload them:

```sh
gh run download <run id> --repo trygentic/unrest-releases --name awaken-release --dir awaken-release
cd awaken-release
shasum -a 256 -c SHA256SUMS.txt
gh release create v0.1.0-beta.1 --repo trygentic/awaken --draft --prerelease \
  --title "Awaken 0.1.0-beta.1" --notes "Beta build of Awaken 0.1.0-beta.1." \
  Awaken-*.tar.gz Awaken-*.tar.gz.sig SHA256SUMS.txt
```

Upload the files unchanged and under the same names: the launcher checks each
download against the size, hash and signature recorded when it was built.
Publish the Awaken release before the launcher release. Until it is public, the
launcher's Awaken downloads answer 404.

Without `awaken_release` no Awaken job runs and the release is as before.

To list an Awaken release that is already published, without building it
again, use `awaken_published` instead. Its archives are downloaded, checked
against its `SHA256SUMS.txt` and their signatures, and listed as they are:

```sh
gh workflow run release.yml --repo trygentic/unrest-releases \
  -f tag=v0.1.7 -f awaken_published=v0.1.0-beta.2
```

## The product catalog (DamnationX, GameGen, Awaken)

Launchers built with the `UNREST_PRODUCT_TUF_ROOT` and `UNREST_PRODUCT_TUF_URL`
variables also read a signed, chunked product catalog in a DigitalOcean Spaces
bucket. **Publishing to it is live at once**; there is no draft.

```sh
# Publish a DamnationX release (each SHA-256 from DamnationX's own release record):
gh workflow run damnationx-catalog.yml --repo trygentic/unrest-releases \
  -f release=v1.6.0-beta.13 \
  -f archives='damnationx-game-and-launcher-1.6.0-beta.13-macos26.2-arm64.tar.gz=<sha256> damnationx-game-and-launcher-1.6.0-beta.13-windows-x64.zip=<sha256>'

# Publish a published GameGen or Awaken release as it is (launchers 0.1.5 and
# later then offer it without a new launcher; each SHA-256 from the release
# run's SHA256SUMS or SHA256SUMS.txt):
gh workflow run product-catalog.yml --repo trygentic/unrest-releases \
  -f product=awaken -f release=v0.1.0-beta.2 -f min_launcher=0.1.5 \
  -f archives='Awaken-0.1.0-beta.2-macos-aarch64.tar.gz=<sha256> Awaken-0.1.0-beta.2-windows-x86_64.tar.gz=<sha256>'

# Renew targets and snapshot when "catalog timestamp" says they expire soon:
gh workflow run catalog-timestamp.yml --repo trygentic/unrest-releases -f resign=true
```

`catalog timestamp` also runs every three days on its own. GitHub turns that
schedule off after 60 days without a commit here; re-enable it under Actions
if that happens, or launchers stop accepting the catalog a week later.
