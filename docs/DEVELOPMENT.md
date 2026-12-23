# Build, verify and test Folio

The repository stores a versioned source archive. GitHub's automatic source download wraps this repository. Extract the inner archive for Java, Blood, JNI, resources, scripts and test reports.

## Verify the snapshot

From the repository root on Linux with Android build tools available, run

```sh
sha256sum -c SHA256SUMS
apksigner verify --verbose --print-certs preview/Folio-1.3-Preview.apk
aapt dump badging preview/Folio-1.3-Preview.apk
```

Expected package `app.folio.preview`, code 13, target API 36, minimum API 30, arm64-v8a. The published signer certificate SHA-256 is `50f8d9fd0471c817dd8b4115b854bba3001a0817d285348f988f3705f9502b65`. A locally signed build has a different certificate.

## Build the parallel preview

Use Linux x86-64, JDK 21, Android platform 36 and build tools 35. Review `env` and `preview.sh` for the tool layout under `T` (default /tmp/t). Set `J` to android.jar if needed. Provide your own keystore with alias folio and password file outside the checkout. Never commit either.

```sh
base="$PWD/preview/Folio-1.2.apk"
work=$(mktemp -d)
unzip -q preview/Folio-1.3-source.zip -d "$work"
cd "$work"
export KEYSTORE=/absolute/path/to/your.keystore
export PASSWORD_FILE=/absolute/path/to/your-password-file
bash preview.sh "$base"
bash tests/verify13.sh "$base"
```

Output is `out/preview/Folio.apk`. The script checks the base APK hash and reuses its ARM64 libraries. Android UI and storage code call native search and file classification through JNI. The original package build uses make.sh and additional tools documented in the archive. It cannot update 1.2 without its original key.

## Run checks from the extracted source

```sh
bash tests/compile13.sh
SKIP_NATIVE=1 bash tests/run.sh
(cd tests/robotest && python3 fetch.py && bash run)
```

Simulation requires Python, curl, unzip, pdftoppm, an Android jar and access to Maven Central and Google Maven. See HOST-TESTS.txt, ANDROID-SIMULATION.txt and PREVIEW-VERIFICATION.txt in the archive.

Four simulated API 34 tests passed with native initialization suppressed. PDF scrolling used synthetic pages rendered by Poppler. The Android PdfRenderer integration test was skipped because the simulator returned zero pages. The preview reused byte-verified native binaries and skipped native host tests.

## Before shipping an update

1. Keep the Preview package and signer, increment version code and verify installation over the previous Preview on a test device.
2. Run Phone self-test with disposable data. Test denied access, copy, cancel, collisions, Trash restore and vault backup recovery.
3. Scroll a multipage PDF both ways, rotate, zoom and check bookmarks. Cancel and save image edits and compare the original bytes.
4. Check APK icons, large fonts and all themes. Measure cold and warm timings separately on the same device.
5. Verify signatures and checksums, update documentation and attach only public artifacts. Keep signing and recovery material offline.
