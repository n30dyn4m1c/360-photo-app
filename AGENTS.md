# AGENTS.md

Android app (Kotlin, Compose, CameraX, OpenCV 4.12 from Maven) that guides the
user around a 360° sphere, auto-fires the shutter on alignment, stitches the
frames on-device into a 2:1 equirectangular JPEG, and tags it with GPano XMP.
Single module `:app`, package `com.n30dyn4m1c.photosphere`. `README.md` is the
detailed design doc — read the relevant section before changing a subsystem.

## Commands

```bash
echo "sdk.dir=$ANDROID_HOME" > local.properties      # required once per clone; git-ignored
./gradlew :app:testDebugUnitTest                     # all JVM unit tests (no device)
./gradlew :app:testDebugUnitTest --tests 'com.n30dyn4m1c.photosphere.stitching.SeamSolverTest'
./gradlew :app:testDebugUnitTest --tests '*SphereCaptureCoordinatorTest.someTestName'
./gradlew :app:lintDebug                             # Android lint
./gradlew :app:assembleDebug                         # one APK per ABI -> app/build/outputs/apk/debug/
./gradlew :app:installDebug                          # installs the ABI matching the connected device
./gradlew :app:connectedDebugAndroidTest             # instrumented UI tests; needs device/emulator
```

- Needs Android SDK platform 37 + build-tools. Gradle daemon runs on a JDK 21
  toolchain (`gradle/gradle-daemon-jvm.properties`, auto-provisioned via foojay);
  code compiles to Java/Kotlin 17.
- **Cloud sessions have no Android SDK**, so Gradle cannot build or test here.
  Don't spend time installing one; push the branch and read the result of the
  `Android` workflow (`.github/workflows/android.yml`: unit tests → lint →
  assembleDebug) with
  `gh api 'repos/n30dyn4m1c/360-photo-app/actions/runs?branch=<branch>&per_page=5'`.
  Say plainly in your report that tests were verified by CI, not locally.
- Don't raise the memory caps or worker count in `gradle.properties`; they are
  sized for the owner's 15 GiB machine. Configuration cache is on.

## Architecture

```
camera/    capture loop. PhotoSphereCameraScreen (CameraX + Compose, the big file)
           delegates the *rule* to SphereCaptureCoordinator (no camera, no Compose).
           SphereTarget (plan), TargetSelection (any-order), AlignmentGate (2°/300 ms),
           SphereProjection, CameraOptics (FOV), SphereCaptureProfile/SphereDeviceProfile
           (3A locks, per-device tuning e.g. Galaxy S23).
sensor/    OrientationTracker: game rotation vector -> yaw/pitch/roll StateFlow.
stitching/ PhotoSphereStitcher (orchestration, statuses) -> PoseRefiner (ORB + RANSAC
           pose graph, focal refinement) -> EquirectangularRenderer -> MultibandBlender
           or SeamFinder/SeamSolver (graph-cut). Pure math: RotationMath,
           SphericalGeometry, LensModel, PivotModel, ExposureCompensation, SeamWeights.
storage/   ImageBufferManager (frames on disk + pose), SphereImageStore (cache), MediaExporter.
metadata/  GPanoXmpInjector (JPEG segment splice).
result/    PanoramaResultScreen, PanoramaView (in-app pannable viewer).
ui/theme/  the only palette, type scale, shapes.
```

There is no `org.opencv.stitching` in the Android OpenCV artifact and no
native `cv::Stitcher` — never add code that depends on it. The pipeline uses
the sensor poses as the starting point and refines them; keep it that way.

## Conventions that differ from defaults

- **Keep logic testable on the plain JVM.** There is no Robolectric and no
  `unitTests.isReturnDefaultValues`: any call into `android.*` or OpenCV from a
  unit test throws. Put maths and state machines in pure Kotlin (`DoubleArray`
  matrices, no `Mat`), expose them as `internal` functions/objects, and keep
  Android/OpenCV glue thin. Android compile-time constants (e.g.
  `Surface.ROTATION_90`, `Manifest.permission.*`) are fine in tests.
- **Rotation/angle conventions are load-bearing** and pinned by tests:
  - Rotations are row-major 3×3 `DoubleArray`s mapping **camera → world**
    (`CameraBasis.toRotationMatrix`, `RotationMath`). World is Z-up.
  - The lens looks along device **−Z**. Yaw/roll span ±180°, pitch ±90°, and
    **pitch is negative above the horizon** everywhere (plan, tracker, stitcher).
  - `OrientationTracker`'s angle extraction is the exact inverse of the basis
    built in `SphereProjection`/`CameraBasis`. Change them together and run
    `OrientationTrackerTest`, `SphericalGeometryTest`, `RotationMathTest`. Past
    bugs here (transposes, handedness) put every frame on one longitude.
  - Lens distortion uses `LENS_DISTORTION` with coordinates normalised by
    **focal length** (OpenCV convention), never the old `LENS_RADIAL_DISTORTION`
    convention.
- **Capture state changes go through `SphereCaptureCoordinator`'s lock**
  (capture, undo, restart). Don't move the capture rule back into the screen,
  and discard results from a superseded session rather than applying them.
- **Frames stay on disk**, never as a list of decoded bitmaps. Frames leave the
  buffer only via `ImageBufferManager.clear()` (after a successful stitch) or
  `cancelSession()`; a failed stitch keeps them.
- **Stitch memory:** the renderer/blender work in horizontal bands. Don't
  allocate a full-canvas float `Mat`. Release every `Mat` you create.
- **JPEGs are never re-encoded after the stitch.** GPano injection splices APP1
  bytes; export and share are byte copies. Re-encoding loses quality and can
  drop the XMP.
- **Preview and ImageCapture stay pinned to 4:3**, and FOV is read from the
  camera CameraX actually bound. A wrong FOV silently ruins overlap.
- **Portrait lock** in the manifest is required: plan, sensor angles and EXIF
  must share one display rotation per session.
- **UI:** dark-only theme, no dynamic colour. Colours come only from
  `ui/theme/Color.kt` (no `Color(0x…)` elsewhere); if you change
  `SphereBackground`, update `sphere_background` in `res/values/colors.xml` too.
  User-facing text goes in `res/values/strings.xml`; debug-only UI may hardcode
  text and must sit behind `BuildConfig.DEBUG`. For conditionally inert
  controls pass `enabled = …` instead of checking inside `onClick`.
- **Permissions:** `RequirePermissions` reads grants back from the system; an
  empty result map is a *cancelled* dialog, not a grant and not "don't ask
  again". Keep `PermissionGateTest` passing.
- All four CameraX artifacts share one version in `gradle/libs.versions.toml`;
  add dependencies through the version catalog only.
- `FileProvider` (`res/xml/file_paths.xml`) exposes only `cacheDir/spheres/`.

## Verification

1. Add or update JVM tests for any change to pure logic (`app/src/test/...`
   mirrors the main package layout); run the affected test class, then the full
   suite (locally, or via CI in cloud sessions).
2. Camera, sensor and OpenCV behaviour can only be confirmed on a physical
   device with a gyroscope — an emulator can't produce a sphere that stitches.
   If you changed those paths, say what the user should check on-device. Debug
   builds have aids: the **Orientation debug** screen (top-right), the
   **Dist / Refine / Seam** toggles on the capture screen, and stitch
   diagnostics on the result screen.
3. If behaviour described in `README.md` changes, update that section (and its
   project-layout tree) in the same commit — doc drift has been a recurring fix.

## Git

- Never commit `*.apk`, `local.properties`, `/third_party/`, `.kotlin/`.
- Commit subjects are imperative sentences describing the user-visible outcome
  (e.g. "Fix radial distortion units so frames paint and stitch"); bodies are
  prose explaining *why*, and note the unit-test count when it changed.
- CI lint is `continue-on-error`; don't treat a green run as lint-clean.
