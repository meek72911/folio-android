# Folio Android • private backup

This snapshot is for the owner of Folio. Keep this repository private. Signing credentials are excluded from this project snapshot. Never commit the recovery password or extracted files.

## Build files

* `preview/Folio-1.3-source.zip` contains source, dependencies, test reports and build scripts. Extract outside this repository before building.
* `preview/Folio-1.2.apk` supplies the verified unchanged native libraries required by preview.sh. It belongs to the older app.
* `preview/Folio-1.3-Preview.apk` is the signed preview for Android 11+ arm64.
* `SHA256SUMS` records the archived bytes. Run `sha256sum -c SHA256SUMS` before use.

## Signing continuity

For an in-place Preview update, keep application ID `app.folio.preview`, use a version code above 13 and sign with the restored key. The older `app.folio.files` 1.2 app uses a different certificate. Its signing key is unavailable. Keep it installed if it contains any private data.

The Preview certificate SHA-256 is 50f8d9fd0471c817dd8b4115b854bba3001a0817d285348f988f3705f9502b65.
