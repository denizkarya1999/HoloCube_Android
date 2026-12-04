# CLAUDE.md

Guidance for Claude Code when working in this repository. The README is the full reference
for what the app does, `Docs/DEVELOPMENT.md` explains the runtime flow and both models, and
`VALIDATION.md` records the checks that were performed. This file covers what you need to
build, test and change the code safely.

## What this is

HoloCube Android is the phone edition of the HoloCube Meta Quest app (Kotlin, Camera2, Android
Views with View Binding). It finds the HoloCube transmitter in the camera preview with a
YOLO26n model and names the direction it is seen from with a second, YOLO26n-seg model. Both
models are PyTorch `.pt` checkpoints. They run on the phone in an embedded Python 3.8 with
PyTorch 1.8.1, which Chaquopy packages into the APK. The app can also show the transmitter's
optical pattern full screen. `app` is the only module.

- Application ID and namespace: `com.developer27.holocube.mobile`
- SDK levels: min 26, target 34, compile 34
- Build: Gradle 8.9 (wrapper), Android Gradle Plugin 8.7.1, Kotlin 1.9.22, Chaquopy 16.1.0

## Commands

```bash
bash Tools/setup-python.sh                # once per clone: Python 3.8 in .build-tools/
./gradlew :app:testDebugUnitTest          # unit tests, run on the computer
./gradlew :app:assembleDebug              # debug APK in app/build/outputs/apk/debug/
./gradlew :app:lintDebug                  # Android lint
./gradlew :app:connectedDebugAndroidTest  # device tests, need a connected phone
```

- CI (`.github/workflows/android.yml`) uses JDK 17. It runs the setup script, then the unit
  tests, `assembleDebug`, `assembleDebugAndroidTest` and lint in one Gradle call.
- Chaquopy's pip step needs a Python 3.8 on the build computer. `app/build.gradle.kts` uses
  `.build-tools/pt/bin/python` when the setup script has created it and `python3.8` otherwise.
  Pass `-Pholocube.buildPython=<path>` to use another interpreter.
- The setup script and the first build download from the network.
- The Android SDK location comes from `local.properties`, which is not committed.
- Run one unit test class with
  `./gradlew :app:testDebugUnitTest --tests "*.YoloParserTest"`.

## Where things are

- `app/src/main/java/com/developer27/holocube/mobile/`: the four activities at the top level,
  then `camera/`, `transmitter/` and `videoprocessing/`. The README's "Where things live"
  section describes the files in one line each. `ModelSelection` is declared in
  `videoprocessing/VideoProcessor.kt`.
- `app/src/main/python/`: the Python runtime (`holocube_runtime.py`, `checkpoint_runtime.py`),
  the two checkpoints and the reference fixtures of their startup checks.
- `app/src/main/assets/`: the class-name list and the provenance record of each model.
- `app/src/test/`: unit tests for letterbox geometry, row parsing and model selection.
- `app/src/androidTest/`: device tests, with their fixtures in `assets/fixtures/`.

## Things to know before changing code

- **ARM64 by default.** The APK is built for `arm64-v8a` only. `-PholocubeAbi=x86_64` makes an
  emulator build; `Docs/DEVELOPMENT.md` says not to ship that APK.
- **Checkpoints are pinned by hash.** The SHA-256 of each `.pt` file is fixed in
  `checkpoint_runtime.py` and in `TransmitterHelper.kt` or `OrientationHelper.kt`, and the
  reference fixtures carry the same hash. The loader refuses any other file. To replace a
  model, change the hashes, the class names and the fixtures together ("Checkpoints" in
  `Docs/DEVELOPMENT.md`). The two files are about 10 MB and 13 MB. Do not replace or re-save
  one without being asked.
- **`checkpoint_runtime.py` is shared.** `Docs/DEVELOPMENT.md` states that it is the same file
  as in the HoloCube Quest repository. A change here makes the two differ.
- **The app is offline.** The manifest asks for the camera, the microphone and, up to API 28,
  storage writing. Do not add the internet permission or any network call.
- **Release signing.** The release build type is signed with the debug signing config. Do not
  change the signing setup without being asked.
- **Not committed.** `.gitignore` leaves out `local.properties`, `.build-tools/` (made by the
  setup script) and `Builds/` (local APK copies and device logs).
- **License.** `LICENSE` is AGPL-3.0. The README's "Credits and licenses" section says which
  parts come from Ultralytics under that license.
- **Say only what was checked.** `VALIDATION.md` lists, for each version, what passed on the
  computer and on the phone and what was not checked. A successful build is not a device
  check. Do not write that something works on the phone unless it was run there.
- **The README is behind the code in places.** Step 8 of "Build, install, and use" still
  describes one selectable model; the screen has a checkbox for each model. Trust the code.

## Releasing a version

Keep these in step: `versionCode` and `versionName` in `app/build.gradle.kts`, and
`about_version` in `app/src/main/res/values/strings.xml`. Add an entry for the version at the
top of `VALIDATION.md`, and retake the numbered screenshots that the change affects.

## Writing style

The README, the documents and the commit messages are written in plain, complete sentences.
Commit subjects are in the imperative and sentence case, with the version in parentheses when
the commit sets one, for example "Describe both models in the Guide (1.4.2)" and
"Add In-Device Local File Inference to Settings". When behavior changes, update the matching
part of the README and `Docs/DEVELOPMENT.md` in the same piece of work.
