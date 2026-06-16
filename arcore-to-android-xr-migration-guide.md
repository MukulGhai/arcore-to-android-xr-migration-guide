# ARCore Cloud Anchors → Android XR (Jetpack XR) Migration Guide

## Table of Contents
1. [Executive Summary](#1-executive-summary)
2. [Critical Blocker: Cloud Anchors on Android XR](#2-critical-blocker-cloud-anchors-on-android-xr)
3. [Architecture Overview: Before vs After](#3-architecture-overview-before-vs-after)
4. [Technology Mapping](#4-technology-mapping)
5. [Phase 1 — Project Setup & Dependencies](#5-phase-1--project-setup--dependencies)
6. [Phase 2 — Activity & Full Space Entry Point](#6-phase-2--activity--full-space-entry-point)
7. [Phase 3 — Migrate from OpenGL to SceneCore + glTF](#7-phase-3--migrate-from-opengl-to-scenecore--gltf)
8. [Phase 4 — Migrate Anchors to ARCore for Jetpack XR](#8-phase-4--migrate-anchors-to-arcore-for-jetpack-xr)
9. [Phase 5 — Migrate Cloud Anchor Hosting & Resolving](#9-phase-5--migrate-cloud-anchor-hosting--resolving)
10. [Phase 6 — Migrate UI from Views to Compose for XR](#10-phase-6--migrate-ui-from-views-to-compose-for-xr)
11. [Phase 7 — Hit Testing & Placing Objects](#11-phase-7--hit-testing--placing-objects)
12. [Phase 8 — Modifying Object Properties (Color)](#12-phase-8--modifying-object-properties-color)
13. [Permissions & Manifest](#13-permissions--manifest)
14. [Java Interop Considerations](#14-java-interop-considerations)
15. [Known Limitations & Risks](#15-known-limitations--risks)
16. [Recommended Migration Sequence](#16-recommended-migration-sequence)

---

## 1. Executive Summary

You are migrating a Java ARCore Cloud Anchor app (OpenGL, Views) to a **native immersive Android XR app** using **Jetpack XR** (SceneCore + ARCore for Jetpack XR + Compose for XR), targeting **Full Space** on an Android XR headset (e.g., Samsung Galaxy XR).

The core changes are:

| Concern | Old (ARCore phone) | New (Android XR / Jetpack XR) |
|---|---|---|
| Session | `com.google.ar.core.Session` | `androidx.xr.runtime.Session` |
| Rendering | OpenGL ES custom renderer | SceneCore `GltfModelEntity` |
| UI | Android Views (`Fragment`, `Activity`) | Jetpack Compose for XR (`SpatialPanel`, `Subspace`) |
| Anchors | `ARCore Anchor` + `AnchorEntity` (implicit) | `ARCore for Jetpack XR Anchor` → `SceneCore AnchorEntity` |
| Cloud Anchors | `session.hostCloudAnchorAsync()` | **Same API via `@UnsupportedArCoreCompatApi`** (see Section 2) |
| Full Space | N/A (phone AR) | `requestFullSpaceMode()` |
| Language | Java | **Kotlin strongly recommended**; Java supported via `-guava` artifact |

---

## 2. Critical Blocker: Cloud Anchors on Android XR

**This is the single most important thing to understand before starting the migration.**

### The Situation

**ARCore for Jetpack XR does NOT natively expose a Cloud Anchors API** in its public surface as of Developer Preview 4 (June 2026). The public `androidx.xr.arcore` API covers:

- Local spatial anchors (persist/load from device storage)
- Plane detection & hit testing
- Geospatial API (VPS-based, XR Glasses only, preview)
- Motion tracking

Cloud Anchors (the cross-device `hostCloudAnchorAsync` / `resolveCloudAnchorAsync` flow) are **part of the legacy `com.google.ar.core` package**, which powers ARCore for Jetpack XR on mobile via Google Play Services for AR.

### The Solution: `@UnsupportedArCoreCompatApi`

Google exposes an escape hatch for exactly this scenario. You can reach the **underlying ARCore runtime** from within your Jetpack XR session:

```kotlin
import androidx.xr.arcore.ArCoreRuntime
import androidx.xr.arcore.UnsupportedArCoreCompatApi

@OptIn(UnsupportedArCoreCompatApi::class)
fun getUnderlyingArCoreSession(xrSession: Session): com.google.ar.core.Session? {
    val arCoreRuntime = xrSession.runtimes
        .firstNotNullOfOrNull { it as? ArCoreRuntime }
        ?: return null

    // This gives you the raw com.google.ar.core.Session
    return arCoreRuntime.session()
}
```

Once you have the underlying `com.google.ar.core.Session`, you can call `hostCloudAnchorAsync()` and `resolveCloudAnchorAsync()` exactly as you do today.

> **Important caveat:** The `@UnsupportedArCoreCompatApi` annotation means this API is explicitly marked for compatibility/transitional use and **may be removed in a future release**. You should file a feature request with Google (via the Android XR issue tracker) for first-class Cloud Anchor support in ARCore for Jetpack XR.

### On-XR-Headset Behavior

ARCore for Jetpack XR on the XR headset (Samsung Galaxy XR) uses an OpenXR-based perception stack, **not** Google Play Services for AR. The `ArCoreRuntime` escape hatch via `arCoreRuntime.session()` is documented primarily for the **mobile runtime path**. On a pure XR headset, you may find that Cloud Anchor hosting/resolving is unavailable or degraded.

**Practical recommendation:** Test Cloud Anchor hosting on the headset early in your development cycle using `session.runtimes` to confirm what runtimes are available. If Cloud Anchors are unavailable on the headset runtime, you have two fallback options:

1. Use **Geospatial Anchors** (VPS-based) for XR Glasses / outdoors use cases — these do involve cloud communication and can be shared, but require GPS and VPS coverage.
2. Implement your own persistence layer: store the anchor's local `Pose` + a UUID in your backend, and use local anchor persistence (`AnchorPersistenceMode.LOCAL`) per-device with a server-side mapping.

---

## 3. Architecture Overview: Before vs After

### Before (ARCore phone app)

```
MainActivity (AppCompatActivity)
  └── HelloArFragment / CloudAnchorFragment
        ├── ARCore Session (com.google.ar.core.Session)
        │     ├── Frame.hitTest() → HitResult → Anchor
        │     ├── session.hostCloudAnchorAsync()
        │     └── session.resolveCloudAnchorAsync()
        ├── GLSurfaceView
        │     └── HelloArRenderer (OpenGL ES)
        │           ├── ObjectRenderer (per-object GL calls)
        │           └── BackgroundRenderer (camera feed)
        └── Android Views (Buttons, TextInputLayout, Snackbar)
```

### After (Android XR / Jetpack XR)

```
XrActivity (ComponentActivity)
  └── setContent { 
        SpatialPanel (control UI via Compose)
        Subspace {
          // 3D scene lives here
        }
      }
  ├── XR Runtime Session (androidx.xr.runtime.Session)
  │     └── ARCore for Jetpack XR Session (androidx.xr.arcore.Session)
  │           ├── Plane.subscribe() → detected planes
  │           ├── session.hitTest() → HitResult → Anchor
  │           ├── Anchor.create() / Anchor.persist() / Anchor.load()
  │           └── (@UnsupportedArCoreCompatApi) underlying ARCore Session
  │                 ├── hostCloudAnchorAsync()
  │                 └── resolveCloudAnchorAsync()
  └── SceneCore (via Session.getSceneCore())
        ├── ActivitySpace (root of scene graph)
        ├── AnchorEntity (wraps ARCore anchor, positioned in world)
        │     └── GltfModelEntity (your 3D object, child of anchor)
        └── PanelEntity (optional: floating 2D UI panel in 3D space)
```

---

## 4. Technology Mapping

| ARCore (phone) | Android XR / Jetpack XR equivalent | Notes |
|---|---|---|
| `com.google.ar.core.Session` | `androidx.xr.arcore.Session` | Accessed from `androidx.xr.runtime.Session` |
| `Frame.hitTest()` | `Session.hitTest(ray)` | Ray-based in XR, not screen-tap based |
| `Anchor` | `androidx.xr.arcore.Anchor` + `AnchorEntity` | Interoperable; anchor → entity via `Session.createAnchorEntity()` |
| `session.hostCloudAnchorAsync()` | `@UnsupportedArCoreCompatApi` escape hatch | See Section 2 & 9 |
| `session.resolveCloudAnchorAsync()` | `@UnsupportedArCoreCompatApi` escape hatch | See Section 2 & 9 |
| `ObjectRenderer` (OpenGL) | `GltfModelEntity` | Requires converting geometry to `.glb`/`.gltf` |
| `BackgroundRenderer` (camera) | Automatic in passthrough/MR mode | Platform handles passthrough |
| `GLSurfaceView` | Removed entirely | SceneCore handles rendering |
| `ArFragment` / `Fragment` | `ComponentActivity` + Compose | No Fragment needed |
| Android Views (Buttons etc.) | Jetpack Compose for XR (`SpatialPanel`) | Can reuse View-based UI inside `AndroidView` composable |
| `Snackbar` / `Toast` | `SpatialDialog` or floating `PanelEntity` | |
| `PlaneRenderer` | Automatic in ARCore for Jetpack XR | Or subscribe to `Plane` events |
| `session.configure()` | `session.configure()` on XR session | Different config object |
| `Pose` | `androidx.xr.runtime.math.Pose` | Different package; similar structure |

---

## 5. Phase 1 — Project Setup & Dependencies

### 5.1 Gradle (app/build.gradle.kts)

```kotlin
android {
    compileSdk = 35
    defaultConfig {
        minSdk = 33  // Android XR requires API 33+
        targetSdk = 35
    }
    // If staying in Java, you still need Kotlin for XR Compose
    // Recommend migrating to Kotlin or using mixed-language project
}

dependencies {
    // === Jetpack XR Runtime ===
    implementation("androidx.xr.runtime:runtime:1.0.0-alpha13")
    implementation("androidx.xr.runtime:runtime-openxr:1.0.0-alpha13")  // XR headset backend
    // For running on mobile (testing): runtime-arcore or runtime-play-services

    // === SceneCore ===
    implementation("androidx.xr.scenecore:scenecore:1.0.0-alpha13")

    // === ARCore for Jetpack XR ===
    implementation("androidx.xr.arcore:arcore:1.0.0-alpha13")
    // Java-compatible async API (Guava ListenableFuture):
    implementation("androidx.xr.arcore:arcore-guava:1.0.0-alpha13")

    // === Compose for XR ===
    implementation("androidx.xr.compose:compose:1.0.0-alpha13")
    implementation("androidx.compose.material3:material3:1.3.1")

    // === Legacy ARCore (for Cloud Anchors via compat API) ===
    implementation("com.google.ar:core:1.46.0")

    // === Standard Jetpack ===
    implementation("androidx.activity:activity-compose:1.9.3")
    implementation("androidx.lifecycle:lifecycle-runtime-ktx:2.8.7")
}
```

> **Check versions:** Always verify the latest alpha on [developer.android.com/jetpack/androidx/releases/xr-arcore](https://developer.android.com/jetpack/androidx/releases/xr-arcore).

### 5.2 Manifest

```xml
<manifest>
    <!-- XR Full Space -->
    <uses-feature
        android:name="android.hardware.xr.immersive"
        android:required="true" />

    <!-- ARCore perception -->
    <uses-permission android:name="android.permission.SCENE_UNDERSTANDING_COARSE" />
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.INTERNET" />

    <!-- Cloud Anchors API (same as before) -->
    <meta-data
        android:name="com.google.ar.core.min_apk_version"
        android:value="241900000" />

    <application>
        <!-- ARCore required (for Cloud Anchors) -->
        <meta-data
            android:name="com.google.ar.core"
            android:value="required" />

        <!-- Your XR activity -->
        <activity
            android:name=".XrMainActivity"
            android:exported="true"
            android:theme="@style/Theme.AppCompat.NoActionBar">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

---

## 6. Phase 2 — Activity & Full Space Entry Point

Replace your `AppCompatActivity` with a `ComponentActivity` that immediately requests Full Space.

### Old (phone ARCore)

```java
public class CloudAnchorActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_cloud_anchor);
        // Fragment hosts GLSurfaceView + ARCore session
    }
}
```

### New (Android XR)

```kotlin
class XrMainActivity : ComponentActivity() {

    private lateinit var xrSession: Session

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Request Full Space immediately — no floating panel
        requestFullSpaceMode()

        // Create the XR Runtime Session (attaches to this Activity's lifecycle)
        xrSession = Session.create(this, setOf(
            SessionCreateFlag.LOAD_SCENE_CORE,
            SessionCreateFlag.LOAD_ARCORE
        ))

        // Configure ARCore for anchor persistence
        val config = xrSession.config.copy(
            anchorPersistence = Config.AnchorPersistenceMode.LOCAL
        )
        xrSession.configure(config)

        // Compose UI + 3D scene
        setContent {
            XrApp(xrSession)
        }
    }
}
```

### Full Space Compose Root

```kotlin
@Composable
fun XrApp(session: Session) {
    // 2D control panel (floating in space)
    SpatialPanel(
        modifier = SpatialModifier.fillSpatialSize()
    ) {
        ControlPanel(session)
    }

    // 3D subspace — all SceneCore entities live here
    Subspace {
        AnchorScene(session)
    }
}
```

---

## 7. Phase 3 — Migrate from OpenGL to SceneCore + glTF

Your `ObjectRenderer` and `BackgroundRenderer` are replaced entirely.

### 7.1 Convert Your 3D Object to glTF

Your OpenGL mesh(es) need to become `.glb` files (binary glTF). Options:

- Export from Blender as glTF 2.0 Binary (`.glb`)
- Use the [Khronos glTF validator](https://github.khronos.org/glTF-Validator/) to verify
- Place `.glb` files in `app/src/main/assets/models/`

glTF materials support PBR (Physically Based Rendering), which is what SceneCore uses.

### 7.2 Load and Place a 3D Model

```kotlin
// In a coroutine or LaunchedEffect
val modelFuture = GltfModel.create(session, Uri.parse("models/your_object.glb"))
val model = modelFuture.await()  // suspends until loaded

// Create an entity for this model (not yet placed)
val modelEntity = GltfModelEntity.create(session, model)

// Attach to parent (e.g., an AnchorEntity or ActivitySpace)
modelEntity.setParent(anchorEntity)

// Position relative to parent anchor (offset in meters)
modelEntity.setPose(Pose(
    translation = Vector3(0f, 0f, 0f),  // at the anchor origin
    rotation = Quaternion.identity
))
modelEntity.setScale(0.1f)  // scale as needed
```

### 7.3 Passthrough / Mixed Reality

On Android XR, the platform handles passthrough automatically when the user is in Mixed Reality mode. You do **not** need to render a camera background texture — that is handled by the OS. Remove your `BackgroundRenderer` entirely.

---

## 8. Phase 4 — Migrate Anchors to ARCore for Jetpack XR

### Old (phone ARCore)

```java
// Hit test from screen tap
Frame frame = session.update();
List<HitResult> hits = frame.hitTest(tapX, tapY);
if (!hits.isEmpty()) {
    Anchor anchor = hits.get(0).createAnchor();
    anchors.add(anchor);
}
```

### New (Android XR) — Plane Detection + Hit Test

```kotlin
// Collect detected planes
val arcoreSession: androidx.xr.arcore.Session = 
    androidx.xr.arcore.Session.create(xrSession)

// Subscribe to planes
arcoreSession.planes
    .collect { planes ->
        // planes is a Set<Plane> — use for visualization / constraints
    }

// Hit test from a Ray (e.g., from controller input or gaze)
// InputEvent contains a ray in world space
suspend fun placeAnchorFromHitTest(
    ray: Ray,
    arcoreSession: androidx.xr.arcore.Session,
    sceneSession: Session
): AnchorEntity? {
    val hitResults = arcoreSession.hitTest(ray)
    val bestHit = hitResults.firstOrNull() ?: return null

    return when (val result = bestHit.trackable.createAnchor(bestHit.hitPose)) {
        is AnchorCreateSuccess -> {
            // Bridge to SceneCore: AnchorEntity wraps the ARCore anchor
            sceneSession.createAnchorEntity(result.anchor)
        }
        else -> null
    }
}
```

### Creating an AnchorEntity and Attaching Objects

```kotlin
// Once you have an ARCore Anchor, wrap it in a SceneCore AnchorEntity
val anchorEntity: AnchorEntity = session.createAnchorEntity(anchor)

// Now parent your 3D model to it
modelEntity.setParent(anchorEntity)
```

### Persisting Anchors Locally

```kotlin
// Save anchor across sessions (local device only)
anchor.persist()  // returns a UUID

// Later: load it back
val uuids = Anchor.getPersistedAnchorUuids(arcoreSession)
when (val loaded = Anchor.load(arcoreSession, uuids.first())) {
    is AnchorCreateSuccess -> {
        val restoredAnchorEntity = session.createAnchorEntity(loaded.anchor)
    }
}
```

---

## 9. Phase 5 — Migrate Cloud Anchor Hosting & Resolving

This is the most delicate part of the migration. Since Cloud Anchors are not in the public ARCore for Jetpack XR API, you use the compatibility escape hatch.

### 9.1 Enabling Cloud Anchors on the Underlying Session

```kotlin
@OptIn(UnsupportedArCoreCompatApi::class)
fun configureCloudAnchors(xrSession: Session) {
    val arCoreRuntime = xrSession.runtimes
        .firstNotNullOfOrNull { it as? ArCoreRuntime } ?: return

    val rawSession: com.google.ar.core.Session = arCoreRuntime.session()

    val config = com.google.ar.core.Config(rawSession)
    config.cloudAnchorMode = com.google.ar.core.Config.CloudAnchorMode.ENABLED
    rawSession.configure(config)
}
```

> Call this once after your XR session is created, before any Cloud Anchor operations.

### 9.2 Hosting a Cloud Anchor

```kotlin
@OptIn(UnsupportedArCoreCompatApi::class)
suspend fun hostCloudAnchor(
    xrSession: Session,
    anchor: com.google.ar.core.Anchor,  // the underlying ARCore anchor
    ttlDays: Int = 1
): String? {
    val arCoreRuntime = xrSession.runtimes
        .firstNotNullOfOrNull { it as? ArCoreRuntime } ?: return null
    val rawSession = arCoreRuntime.session()

    return suspendCancellableCoroutine { continuation ->
        val future = rawSession.hostCloudAnchorAsync(anchor, ttlDays) { cloudAnchorId, state ->
            if (state == com.google.ar.core.Anchor.CloudAnchorState.SUCCESS) {
                continuation.resume(cloudAnchorId)
            } else {
                continuation.resume(null)
            }
        }
        continuation.invokeOnCancellation { future.cancel() }
    }
}
```

### 9.3 Resolving a Cloud Anchor

```kotlin
@OptIn(UnsupportedArCoreCompatApi::class)
suspend fun resolveCloudAnchor(
    xrSession: Session,
    cloudAnchorId: String
): com.google.ar.core.Anchor? {
    val arCoreRuntime = xrSession.runtimes
        .firstNotNullOfOrNull { it as? ArCoreRuntime } ?: return null
    val rawSession = arCoreRuntime.session()

    return suspendCancellableCoroutine { continuation ->
        val future = rawSession.resolveCloudAnchorAsync(cloudAnchorId) { anchor, state ->
            if (state == com.google.ar.core.Anchor.CloudAnchorState.SUCCESS) {
                continuation.resume(anchor)
            } else {
                continuation.resume(null)
            }
        }
        continuation.invokeOnCancellation { future.cancel() }
    }
}
```

### 9.4 Bridging a Raw ARCore Anchor to SceneCore

After hosting/resolving you have a `com.google.ar.core.Anchor`. To place SceneCore entities on it, you need to bridge it to `androidx.xr.arcore.Anchor`:

```kotlin
@OptIn(UnsupportedArCoreCompatApi::class)
fun bridgeAnchorToSceneCore(
    rawAnchor: com.google.ar.core.Anchor,
    arcoreSession: androidx.xr.arcore.Session,
    xrSession: Session
): AnchorEntity? {
    // The XR ARCore session can wrap the underlying anchor
    // Use the session's createAnchorEntity overload that accepts a Pose
    // and manually sync it (or use the underlying frame to get the pose)
    val arCoreRuntime = xrSession.runtimes
        .firstNotNullOfOrNull { it as? ArCoreRuntime } ?: return null
    val lastFrame = arCoreRuntime.perceptionManager.lastFrame()

    // Convert com.google.ar.core.Pose to androidx.xr.runtime.math.Pose
    val rawPose: com.google.ar.core.Pose = rawAnchor.pose
    val xrPose = Pose(
        translation = Vector3(rawPose.tx(), rawPose.ty(), rawPose.tz()),
        rotation = Quaternion(rawPose.qx(), rawPose.qy(), rawPose.qz(), rawPose.qw())
    )

    // Create a world-space anchor entity at this pose
    return when (val result = Anchor.create(arcoreSession, xrPose)) {
        is AnchorCreateSuccess -> xrSession.createAnchorEntity(result.anchor)
        else -> null
    }
}
```

> **Note:** For the Jetpack XR headset runtime there may not be an `ArCoreRuntime` at all; in that case, Cloud Anchor-style cross-device sharing will require an alternative approach (your own spatial backend). Test this early.

---

## 10. Phase 6 — Migrate UI from Views to Compose for XR

You do not need to rewrite everything at once. Compose for XR supports `AndroidView` interop.

### Option A: Minimal approach — wrap existing Views in AndroidView

```kotlin
@Composable
fun ControlPanel(session: Session) {
    AndroidView(
        factory = { context ->
            // Inflate your existing XML layout
            LayoutInflater.from(context).inflate(R.layout.cloud_anchor_controls, null)
        },
        update = { view ->
            // Wire up existing button listeners
            view.findViewById<Button>(R.id.host_button).setOnClickListener { /* ... */ }
            view.findViewById<Button>(R.id.resolve_button).setOnClickListener { /* ... */ }
        }
    )
}
```

### Option B: Recommended — native Compose for XR controls

```kotlin
@Composable
fun ControlPanel(
    onHostAnchor: () -> Unit,
    onResolveAnchor: (String) -> Unit,
    statusMessage: String
) {
    var anchorId by remember { mutableStateOf("") }

    Column(modifier = Modifier.padding(16.dp)) {
        Text(text = statusMessage, style = MaterialTheme.typography.bodyMedium)

        Spacer(Modifier.height(8.dp))

        Button(onClick = onHostAnchor) {
            Text("Host Cloud Anchor")
        }

        Spacer(Modifier.height(8.dp))

        OutlinedTextField(
            value = anchorId,
            onValueChange = { anchorId = it },
            label = { Text("Cloud Anchor ID") }
        )

        Button(onClick = { onResolveAnchor(anchorId) }) {
            Text("Resolve Cloud Anchor")
        }
    }
}
```

### Spatial Panel Layout

```kotlin
@Composable
fun XrApp(session: Session, viewModel: AnchorViewModel) {
    val status by viewModel.statusMessage.collectAsState()

    // 2D control panel — floats in space near the user
    SpatialPanel(
        modifier = SpatialModifier
            .width(400.dp)
            .height(600.dp)
    ) {
        ControlPanel(
            onHostAnchor = viewModel::hostCurrentAnchor,
            onResolveAnchor = viewModel::resolveAnchor,
            statusMessage = status
        )
    }

    // 3D scene
    Subspace {
        AnchorScene(session = session, viewModel = viewModel)
    }
}
```

---

## 11. Phase 7 — Hit Testing & Placing Objects

On XR, there is no screen tap. Input comes from **hand tracking, gaze, or controller ray**.

### Collecting Input Events

```kotlin
// In your activity or composable
xrSession.inputEvents.collect { inputEvent ->
    if (inputEvent.action == InputEvent.ACTION_DOWN) {
        val ray = inputEvent.ray  // world-space ray
        placeAnchorFromHitTest(ray, arcoreSession, xrSession)
    }
}
```

### Alternative: Air Tap / Pinch Gesture (Hand Tracking)

```kotlin
xrSession.handEvents.collect { handEvent ->
    if (handEvent.type == HandEvent.Type.PINCH_DOWN) {
        val gazeRay = xrSession.viewpoints.first().gaze  // forward gaze ray
        placeAnchorFromHitTest(gazeRay, arcoreSession, xrSession)
    }
}
```

---

## 12. Phase 8 — Modifying Object Properties (Color)

### Old (OpenGL)

```java
// Setting color via uniform in shader
objectRenderer.setMaterialProperties(0f, 3.5f, 1.0f, 6.0f);
GLES20.glUniform4f(colorUniform, r, g, b, a);
```

### New (SceneCore glTF materials)

As of Developer Preview 4, SceneCore exposes `GltfModelNode` and `KhronosPbrMaterial` for per-node material overrides:

```kotlin
// Create a PBR material with a custom color
val pbrMaterial = KhronosPbrMaterial.create(
    session = xrSession,
    alphaMode = AlphaMode.OPAQUE
)
pbrMaterial.setBaseColorFactor(
    Color(red = 1.0f, green = 0.2f, blue = 0.2f, alpha = 1.0f)
)

// Apply to a specific node in your glTF model
val modelNode = modelEntity.getNode("YourMeshNodeName")
modelNode?.setMaterial(pbrMaterial)
```

> This API landed in **Developer Preview 4 (May 2026)**. If using an earlier alpha, you'll need to bake color variants into separate `.glb` files.

### Simpler Approach: Pre-baked Color Variants

If material overrides are not stable enough for your needs, prepare multiple `.glb` files (one per color) and swap the `GltfModelEntity` when the user changes color. This is less elegant but fully reliable.

---

## 13. Permissions & Manifest

### Runtime Permission Request

```kotlin
// In your Activity.onCreate or a Composable with rememberLauncherForActivityResult
val permissionLauncher = registerForActivityResult(
    ActivityResultContracts.RequestMultiplePermissions()
) { results ->
    val allGranted = results.values.all { it }
    if (!allGranted) {
        // Show error — cannot proceed without SCENE_UNDERSTANDING_COARSE
    }
}

permissionLauncher.launch(arrayOf(
    Manifest.permission.SCENE_UNDERSTANDING_COARSE,
    Manifest.permission.CAMERA,
    Manifest.permission.INTERNET
))
```

---

## 14. Java Interop Considerations

Your existing codebase is in Java. The Jetpack XR SDK is **Kotlin-first** with coroutines/Flow-based APIs. Here is how to handle this:

### Option 1: Migrate to Kotlin (Recommended)

Given the scale of this migration, migrating to Kotlin as you rewrite is the lowest-friction path. Android Studio's Java-to-Kotlin converter can handle most of the mechanical conversion.

### Option 2: Use the `-guava` Artifact

For the ARCore for Jetpack XR APIs, use the Guava-compatible artifact:

```groovy
implementation "androidx.xr.arcore:arcore-guava:1.0.0-alpha13"
```

This exposes `ListenableFuture`-based APIs you can consume from Java without coroutines:

```java
ListenableFuture<Session> sessionFuture = Session.createAsync(this, flags);
Futures.addCallback(sessionFuture, new FutureCallback<Session>() {
    @Override public void onSuccess(Session session) { /* ... */ }
    @Override public void onFailure(Throwable t) { /* ... */ }
}, executor);
```

### Option 3: Kotlin Wrappers Around Java Code

Keep your Java business logic (Cloud Anchor ID management, color state, etc.) and write thin Kotlin wrappers that bridge to the XR APIs, calling back into Java for domain logic.

### Java is NOT supported for Jetpack Compose

Jetpack Compose for XR requires Kotlin. If you want to keep Java elsewhere, your UI layer must be in Kotlin.

---

## 15. Known Limitations & Risks

| Risk | Severity | Mitigation |
|---|---|---|
| Cloud Anchors on XR headset runtime may not work | **High** | Test early; prepare local-persist + server-side fallback |
| `@UnsupportedArCoreCompatApi` may be removed | **Medium** | File Google feedback; monitor release notes; keep old ARCore SDK pinned |
| OpenGL removal is a full rewrite of rendering | **Medium** | Use glTF export; validate models in Android XR emulator early |
| ARCore for Jetpack XR is still in alpha (API instability) | **Medium** | Pin versions; review release notes with each alpha bump |
| No screen/touch input — requires new input paradigm | **Medium** | Design input around gaze + pinch / controller ray from the start |
| Kotlin required for Compose for XR | **Low** | Plan Kotlin migration alongside feature migration |
| `GltfModelNode` / material API is DP4+ only | **Low** | Use pre-baked glTF color variants as fallback |

---

## 16. Recommended Migration Sequence

Complete these phases in order. Each phase produces a testable state in the Android XR emulator.

**Phase 1 — Environment setup (1–2 days)**
Set up Android Studio with the XR emulator. Add all Jetpack XR dependencies. Confirm the project builds.

**Phase 2 — Skeleton XrActivity in Full Space (1 day)**
Create `XrMainActivity`, call `requestFullSpaceMode()`, set up `Session.create()`, render nothing yet. Confirm the app launches in Full Space on the emulator.

**Phase 3 — Static 3D object in scene (2–3 days)**
Convert one of your AR objects to `.glb`. Load it with `GltfModelEntity` attached to `ActivitySpace`. Confirm it appears in the scene.

**Phase 4 — Plane detection + hit test → place object (2 days)**
Subscribe to planes. Wire controller/gaze ray input to `hitTest()`. Create an `Anchor` + `AnchorEntity`. Parent the `GltfModelEntity` to it. Confirm placement works.

**Phase 5 — Local anchor persistence (1 day)**
Call `anchor.persist()` and `Anchor.load()`. Verify anchors survive session restart.

**Phase 6 — Cloud Anchor hosting (3–5 days)**
Implement the `@UnsupportedArCoreCompatApi` escape hatch. Enable `CloudAnchorMode.ENABLED` on the underlying ARCore session. Implement host flow. Test on emulator and on real XR hardware if available.

**Phase 7 — Cloud Anchor resolving (2–3 days)**
Implement `resolveCloudAnchorAsync` path. Test cross-device resolve flow end-to-end.

**Phase 8 — Compose for XR control panel (2–3 days)**
Migrate the host/resolve UI to `SpatialPanel` + Compose. Remove all old Views.

**Phase 9 — Color / object property modification (1–2 days)**
Implement `KhronosPbrMaterial` color override (or glTF variant swap). Wire to UI.

**Phase 10 — Polish and QA (ongoing)**
Tune placement UX, test edge cases, review against Android XR app quality guidelines.

---

*This guide reflects the Android XR SDK as of Developer Preview 4 (June 2026). API packages and version numbers should be verified against the latest release at [developer.android.com/jetpack/androidx/releases/xr-arcore](https://developer.android.com/jetpack/androidx/releases/xr-arcore).*
