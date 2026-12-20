# Build and verification

The unpacked extension in `MiuGeek/` runs as written. Node.js 24 (the CI version) and npm are needed only for tests and the standalone bundler:

```sh
cd Tools
npm ci
npm test
npm run build
```

The build creates `MiuGeek-<version>-Mobile.html` in the project root. Use `node mobile.mjs /path/to/MiuGeek-Mobile.html` from `Tools/` to choose another output path. The build uses dependencies pinned in `package-lock.json`, needs no network after installing them, and bundles the UI locally. Edit the modules, not the generated HTML. `mobile.py` is a compatibility wrapper for the same builder. The Java tools only regenerate geometry; they are not required for the app or the normal build.

## Before publishing

- Check that `MiuGeek/manifest.json`, `Tools/package.json`, `Tools/package-lock.json` have the same release version. The Widget API contract has its own version.
- Run the tests and rebuild HTML from the final source. Load the extension via `chrome://extensions` in a clean profile. Open a new tab in desktop and narrow layouts. Check a saved note, a custom widget, provider selection, and keyboard focus. Verify an update in the same directory keeps local data.
- Review the permissions and allowed network origins. Check that recipes cannot initiate requests in preview and no private notes, URLs, credentials, signing keys, or personal data appear in screenshot assets or release archives.
- Use SemVer. During 0.x, advance the patch for fixes and the minor for new features or breaking changes (document migration). Do not replace published files with different contents under the same version.

## GitHub releases

A branch push or pull request runs tests and builds both artifacts reproducibly. Pushing an exact version tag (matching the manifest) triggers publication only after those checks pass. The tag must match the manifest, and publication checks that the remote tag still points at the tested commit. The release includes `MiuGeek-<version>-Extension.zip`, `MiuGeek-<version>-Mobile.html`, and `SHA256SUMS`. The ZIP contains an unpackable extension with `manifest.json` at its root, not a Web Store CRX. GitHub adds source snapshots separately. No Chrome Web Store upload is configured.

For signed releases, configure these **environment secrets** in the `github-release` environment before pushing the tag:

- `MIUGEEK_RELEASE_ED25519_PRIVATE_KEY`: dedicated, unencrypted PKCS#8 Ed25519 private PEM (keep offline backups private; never commit it).
- `MIUGEEK_RELEASE_ED25519_PUBLIC_KEY`: the matching public PEM. Distribute a trusted copy or its fingerprint through an independent channel.

Generate a dedicated pair locally with OpenSSL:

```sh
umask 077
openssl genpkey -algorithm ED25519 -out miugeek-private.pem
openssl pkey -in miugeek-private.pem -pubout -out miugeek-public.pem
```

If both secrets are absent, the release contains checksums but no signature. If only one is configured or the keys do not match, publication stops. Protect release tags and restrict or approve deployments in the GitHub environment before enabling signing. Immutable releases are enabled on this repository, so published assets and tags cannot be altered after publication.

Download the two artifacts and checksum list. If the release is signed, first compare the attached `MiuGeek-Release-Public-Key.pem` to your independently trusted key, then verify the detached signature before the hashes:

```sh
openssl pkeyutl -verify -rawin -pubin -inkey MiuGeek-Release-Public-Key.pem \
  -in SHA256SUMS -sigfile SHA256SUMS.sig
sha256sum --strict -c SHA256SUMS
```

## Update the README previews

Run **MiuGeek screenshots** in the repository’s **Actions** tab. It captures desktop dark, desktop light (with a custom widget), settings (Appearance), edit layout mode, and mobile Chromium views using deterministic demo data and writes compressed WebP previews. Review the artifact first. Set `open_pr` to true to open a PR replacing the five tracked previews under `docs/media/`; the default does not write to the repository. GitHub must allow Actions to create pull requests for the PR mode.

[Back to Wiki](Home)
