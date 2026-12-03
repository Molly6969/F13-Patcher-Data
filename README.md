# F13-Patcher-Data

The Android patcher reads `config.json` at its existing URL. That file provides
the Archive.org and Google Drive downloads, the release version, and a link to
`manifest.json` in this repository. Mega is not used.

Stable manifest URL:
https://raw.githubusercontent.com/Molly6969/F13-Patcher-Data/refs/heads/main/manifest.json

Android patcher 0.2.6 or later verifies the manifest and the matching PAK/ZIP
SHA-256 hashes before applying the release. Original package/save metadata is
preserved and the GP4 is regenerated from the final files.

The release 1.4 ZIP has a `nesroms/` folder. Its folder rule installs every child
under `summercamp/content/nesroms/`, creating missing directories. Adding more
files beneath that folder needs no new route. A different top-level ZIP folder
needs an explicit destination matching the feature's game code. Unmapped files
are rejected instead of being placed at the package root.

The manifest routes loose PKG files; it does not insert files into the PAK.
The separately downloaded PAK and executable must already support the feature.

For each release:

1. Build the matching PAK and ZIP. Reuse folder rules where the layout is unchanged.
2. Run `tools/Manifest/make_manifest.py` from the Android patcher source project
   to validate the ZIP and generate the new hashes, manifest and config fields.
3. Upload the exact same PAK/ZIP bytes to the chosen download hosts.
4. Update `config.json` and `manifest.json` together in one commit. Keep the stable
   URLs and increment `latest_version` for the next release.

The app stops on a missing file, stale mirror, hash mismatch or unknown routing
rule. Use a complete game PKG as input. New APK versions still need phone and
console testing; file integrity checks do not establish gameplay compatibility.
