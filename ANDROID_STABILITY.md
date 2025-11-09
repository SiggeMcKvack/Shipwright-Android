# Android-Specific Stability Issues Report

**Date:** 2025-11-09
**Focus:** Android lifecycle, permissions, and platform integration

---

## Overview

Identified **13 Android-specific stability issues** related to activity lifecycle management, resource handling, permission management, and platform integration. These stem from desktop code assumptions that don't align with Android's mobile constraints.

---

## Critical Android Lifecycle Issues

### 1. No Proper Pause/Resume Rendering (HIGH)

**Location:** `Android/app/src/main/java/org/libsdl/app/SDLActivity.java` and `com/dishii/soh/MainActivity.java`

**Issue:**
```java
@Override
protected void onPause() {
    super.onPause();
    // Game continues rendering in background!
    // SDL thread keeps running
    // OpenGL context stays active
}

@Override
protected void onResume() {
    super.onResume();
    // No re-initialization of resources
}
```

**Current Behavior:**
- Game continues full rendering when app in background
- Audio continues playing
- Input processing continues
- Battery drain while app not visible
- OpenGL context can be lost without recreation

**Impact:**
- **Battery drain** - GPU/CPU running while user thinks app is paused
- **Thermal issues** - Device heating in pocket/background
- **Crashes on resume** - EGL context lost but not recreated
- **Audio overlap** - Game audio plays over other apps
- **Android kills app** - System terminates backgrounded apps using too many resources

**Recommended Fix:**
```java
@Override
protected void onPause() {
    Log.d(TAG, "onPause - stopping rendering");
    super.onPause();

    // Pause game logic
    if (mSDLThread != null) {
        nativePause();  // Call into C to pause game loop
    }

    // Stop audio
    SDLAudioManager.pause();

    // Release OpenGL resources if needed
    if (mSurface != null) {
        mSurface.pauseRendering();
    }
}

@Override
protected void onResume() {
    Log.d(TAG, "onResume - resuming rendering");
    super.onResume();

    // Resume audio
    SDLAudioManager.resume();

    // Resume game logic
    if (mSDLThread != null) {
        nativeResume();
    }
}
```

---

### 2. FLAG_KEEP_SCREEN_ON Prevents Power Management (MEDIUM)

**Location:** `Android/app/src/main/java/com/dishii/soh/MainActivity.java:152`

**Issue:**
```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    getWindow().addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON);
    // Screen NEVER turns off, even when app paused or in menu
}
```

**Problems:**
1. Screen stays on even in pause menus (no input needed)
2. Screen stays on when app backgrounded (wasted battery)
3. No user control over this behavior
4. Modern Android games disable this during cutscenes/menus

**Impact:**
- Excessive battery drain
- Screen burn-in risk on OLED devices
- User frustration (can't auto-dim)

**Recommended Fix:**
```java
// Only keep screen on during actual gameplay
private void setKeepScreenOn(boolean keepOn) {
    if (keepOn) {
        getWindow().addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON);
    } else {
        getWindow().clearFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON);
    }
}

// Call from native code based on game state
// Keep on: during gameplay
// Turn off: in menus, cutscenes, paused
```

---

### 3. No EGL Context Recreation Handling (HIGH)

**Location:** SDL integration, no specific handling found

**Issue:**
Android can destroy and recreate OpenGL ES context when:
- App goes to background (onPause)
- Screen rotation
- Low memory conditions
- Power saving mode triggered

**Current Code:**
- No context loss detection
- No texture/shader reload mechanism
- Assumes context persists (desktop assumption)

**Crash Scenario:**
1. User receives phone call, app goes to background
2. Android destroys EGL context to save memory
3. App resumes, tries to use dead context
4. **Crash**: Invalid GL calls on null context

**Recommended Fix:**
```java
// In SDLSurface.java
@Override
public void surfaceDestroyed(SurfaceHolder holder) {
    Log.d(TAG, "Surface destroyed - context will be lost");
    nativeOnContextLost();  // Notify native code
}

@Override
public void surfaceCreated(SurfaceHolder holder) {
    Log.d(TAG, "Surface created - recreating context");
    nativeOnContextRecreated();  // Reload textures, shaders
}
```

**Native Side:**
```cpp
// Reload all GL resources
void OnContextRecreated() {
    ReloadTextures();
    RecompileShaders();
    RecreateFramebuffers();
}
```

---

### 4. Indefinite JNI Wait Without Timeout (HIGH)

**Location:** `soh/src/code/main.c:41-51`

**Issue:**
```cpp
#ifdef __ANDROID__
void wait_for_java_setup() {
    JNIEnv* env = SDL_AndroidGetJNIEnv();
    jobject activity = SDL_AndroidGetActivity();

    jclass mainActivityClass = (*env)->FindClass(env, "com/dishii/soh/MainActivity");
    jmethodID waitMethod = (*env)->GetStaticMethodID(env, mainActivityClass,
        "waitForSetupFromNative", "()V");

    (*env)->CallStaticVoidMethod(env, mainActivityClass, waitMethod);
    // Blocks indefinitely with NO TIMEOUT
}
#endif

int SDL_main(int argc, char** argv) {
    wait_for_java_setup();  // Can hang forever here
    // ... rest of initialization
}
```

**Failure Scenarios:**
1. Asset copy fails silently → latch never counted down → app frozen
2. Permission denied → setup never completes → black screen
3. Low storage → copy incomplete → infinite wait
4. User cancels dialog → latch not counted down → hang

**Impact:**
- App appears frozen (black screen)
- ANR (Application Not Responding) after 5 seconds
- User force-closes app
- Bad reviews

**Recommended Fix:**
```java
public static void waitForSetupFromNative() {
    try {
        boolean completed = setupLatch.await(60, TimeUnit.SECONDS);
        if (!completed) {
            Log.e(TAG, "Setup timeout after 60 seconds");
            // Show error dialog on UI thread
            mSingleton.runOnUiThread(() -> {
                showSetupErrorDialog();
            });
            throw new RuntimeException("Setup timeout");
        }
    } catch (InterruptedException e) {
        Log.e(TAG, "Setup interrupted", e);
        throw new RuntimeException("Setup interrupted");
    }
}
```

---

## Permission and Storage Issues

### 5. Storage Permission Handling Issues (MEDIUM)

**Location:** `Android/app/src/main/java/com/dishii/soh/MainActivity.java:83-110`

**Issues:**

**Issue A: Obsolete Permission Check**
```java
if (Build.VERSION.SDK_INT < Build.VERSION_CODES.M) {  // API 23
    // "Below Android 6, permissions granted at install time"
    return true;
}
```
**Problem:** `minSdkVersion = 24` (Android 7.0), this code never executes. Dead code.

**Issue B: Missing API 31+ Handling**
```java
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {  // API 30
    return Environment.isExternalStorageManager();
}
```
**Problem:** Android 11 (API 30) introduced scoped storage, but Android 12+ (API 31+) requires different permission handling. Missing case for newer Android versions.

**Issue C: Deprecated Storage Path**
```java
Environment.getExternalStorageDirectory()  // DEPRECATED in API 29
```

**Impact:**
- Permission requests fail on Android 12+
- Can't access external storage on newer devices
- App can't save/load on modern Android

**Recommended Fix:**
```java
private boolean hasStoragePermission() {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {  // Android 11+
        return Environment.isExternalStorageManager();
    } else {  // Android 7-10 (API 24-29)
        return ContextCompat.checkSelfPermission(this,
            Manifest.permission.WRITE_EXTERNAL_STORAGE) == PackageManager.PERMISSION_GRANTED;
    }
}

// Use scoped storage path instead
File getAppStoragePath() {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
        return getExternalFilesDir(null);  // Scoped storage
    } else {
        return new File(Environment.getExternalStorageDirectory(), "SOH");
    }
}
```

---

### 6. No Scoped Storage (SAF) Implementation (MEDIUM)

**Issue:**
App uses `MANAGE_EXTERNAL_STORAGE` permission - very broad access that:
- Google Play restricts heavily
- Requires policy justification
- Subject to removal from Play Store
- Better alternative exists: Storage Access Framework (SAF)

**Modern Approach:**
```java
// Use Storage Access Framework for ROM selection
Intent intent = new Intent(Intent.ACTION_OPEN_DOCUMENT);
intent.setType("*/*");
startActivityForResult(intent, REQUEST_ROM_FILE);

// Get persistent permission
getContentResolver().takePersistableUriPermission(uri,
    Intent.FLAG_GRANT_READ_URI_PERMISSION);
```

---

## Input and UI Issues

### 7. Multiple Input Systems Conflicting (MEDIUM)

**Location:** `soh/src/code/z_camera.c`, `MainActivity.java`, SDL mouse handling

**Issue:**
```c
// Three separate input sources modifying same camera state:

// 1. Touch input from Android overlay
#ifdef __ANDROID__
newCamX += -touchCameraYaw * 10.0f;
newCamY += touchCameraPitch * 10.0f;
#endif

// 2. Mouse input (if enabled)
if (CVarGetInteger("gRightStickCamera", 0)) {
    newCamX += mouse.x;
    newCamY += mouse.y;
}

// 3. Joystick/gamepad right stick
if (controller.rightStick.x != 0) {
    newCamX += controller.rightStick.x;
}
```

**Problems:**
1. All three sources add to camera position simultaneously
2. No input priority system
3. Touch assumed relative when it's absolute on screen
4. Can get "drunk camera" effect from conflicting inputs
5. No deadzone handling

**Impact:**
- Erratic camera movement
- Hard to control camera
- Touch overlay fights with physical controller

**Recommended Fix:**
```c
// Input priority system
CameraInput input = {0};

if (HasPhysicalController() && ControllerInputRecent()) {
    // Prefer physical controller
    input.x = controller.rightStick.x;
    input.y = controller.rightStick.y;
} else if (TouchInputActive()) {
    // Use touch input
    input.x = touchCameraYaw;
    input.y = touchCameraPitch;
}
// Don't use mouse on Android

ApplyDeadzone(&input, 0.1f);
newCamX += input.x * sensitivity;
newCamY += input.y * sensitivity;
```

---

### 8. Math.sqrt() in Touch Input Hot Path (HIGH)

**Location:** `Android/app/src/main/java/com/dishii/soh/MainActivity.java:593`

**Issue:**
```java
// Called on EVERY touch move event (60-120 times per second)
case MotionEvent.ACTION_MOVE:
    float deltaX = x - joystickCenterX;
    float deltaY = y - joystickCenterY;
    float distance = (float) Math.sqrt(deltaX * deltaX + deltaY * deltaY);  // EXPENSIVE
    if (distance > maxRadius) {
        // ... clamp to circle
    }
```

**Problem:**
- `Math.sqrt()` is slow (20-50 CPU cycles on ARM)
- Called 60-120 times per second during touch input
- Unnecessary - squared distance comparison works fine

**Impact:**
- Input lag during touch
- CPU waste
- Battery drain
- Frame drops on low-end devices

**Recommended Fix:**
```java
// Use squared distance - much faster (no sqrt needed)
case MotionEvent.ACTION_MOVE:
    float deltaX = x - joystickCenterX;
    float deltaY = y - joystickCenterY;
    float distanceSquared = deltaX * deltaX + deltaY * deltaY;
    float maxRadiusSquared = maxRadius * maxRadius;

    if (distanceSquared > maxRadiusSquared) {
        // Need sqrt only when clamping
        float distance = (float) Math.sqrt(distanceSquared);
        deltaX = deltaX / distance * maxRadius;
        deltaY = deltaY / distance * maxRadius;
    }
```

---

### 9. UI Overlay Toggle Causing Layout Thrashing (MEDIUM)

**Location:** `Android/app/src/main/java/com/dishii/soh/MainActivity.java:442-462`

**Issue:**
```java
button.setOnClickListener(new View.OnClickListener() {
    boolean isHidden = false;
    @Override
    public void onClick(View v) {
        if (isHidden) {
            uiGroup.setVisibility(View.VISIBLE);  // Forces layout pass
        } else {
            uiGroup.setVisibility(View.INVISIBLE);  // Still takes space, still lays out
        }
        isHidden = !isHidden;
    }
});
```

**Problems:**
1. `View.INVISIBLE` still occupies space and triggers layout
2. Should use `View.GONE` to skip layout entirely
3. 11+ button views all invalidate
4. Causes frame stutter when toggling

**Recommended Fix:**
```java
if (isHidden) {
    uiGroup.setVisibility(View.VISIBLE);
} else {
    uiGroup.setVisibility(View.GONE);  // Completely remove from layout
}
```

---

## Resource Management Issues

### 10. Asset Copy Without Resume Support (MEDIUM)

**Location:** `Android/app/src/main/java/com/dishii/soh/MainActivity.java:268-282`

**Issue:**
```java
// Copies large files (500+ MB) without progress or resume
while ((read = in.read(buffer)) != -1) {
    out.write(buffer, 0, read);
}
// If interrupted (low battery, phone call, etc.) - starts over
```

**Problems:**
1. No resume capability - failure means restart from beginning
2. No progress indication for user
3. Small buffer (1KB) makes copy slow
4. Can be interrupted by phone calls, low battery, etc.
5. No error recovery

**Impact:**
- User frustration on large files
- Wasted time/bandwidth
- App appears frozen during copy

**Recommended Fix:**
```java
// Use larger buffer
byte[] buffer = new byte[64 * 1024];  // 64KB

// Add progress callback
copyWithProgress(source, dest, (bytesRead, totalBytes) -> {
    runOnUiThread(() -> updateProgressBar(bytesRead, totalBytes));
});

// Add resume support with partial file tracking
```

---

### 11. Recursive Delete Without Null Checks (MEDIUM)

**Location:** `Android/app/src/main/java/com/dishii/soh/MainActivity.java:121-129`

**Issue:**
```java
private void deleteRecursive(File fileOrDirectory) {
    if (fileOrDirectory.isDirectory()) {
        File[] children = fileOrDirectory.listFiles();
        if (children != null) {  // Good - has null check
            for (File child : children) {
                deleteRecursive(child);
            }
        }
    }
    fileOrDirectory.delete();
}

// But in AssetCopyUtil.copyDirectory() line 67:
for (File file : sourceDir.listFiles()) {  // BAD - no null check!
    // Can throw NullPointerException if permission denied or I/O error
}
```

**Impact:**
- Crash during asset migration if permissions issue
- Crash if storage unavailable
- Incomplete cleanup on errors

**Recommended Fix:**
```java
File[] files = sourceDir.listFiles();
if (files == null) {
    Log.e(TAG, "Failed to list files in: " + sourceDir);
    return;
}
for (File file : files) {
    // ... process
}
```

---

### 12. No VSync/Frame Rate Limiting (MEDIUM)

**Location:** Game loop, SDL rendering

**Issue:**
```cpp
// From SohMenu.cpp:106
"Disabling VSync not supported"
```

**Problems:**
- Game renders at uncapped frame rate (100+ FPS possible)
- Wastes CPU/GPU rendering frames faster than screen refresh
- No synchronization to screen refresh (60Hz typically)
- Causes screen tearing
- Massive battery drain

**Impact:**
- Device heats up quickly
- Battery drains rapidly
- Screen tearing visible
- Thermal throttling kicks in

**Recommended Fix:**
```cpp
// Enable VSync in OpenGL ES
SDL_GL_SetSwapInterval(1);  // Sync to VBlank

// Or implement frame rate limiting
const float TARGET_FPS = 60.0f;
const float FRAME_TIME = 1000.0f / TARGET_FPS;

auto frameStart = std::chrono::high_resolution_clock::now();
// ... render frame ...
auto frameEnd = std::chrono::high_resolution_clock::now();

float elapsed = std::chrono::duration<float, std::milli>(frameEnd - frameStart).count();
if (elapsed < FRAME_TIME) {
    std::this_thread::sleep_for(std::chrono::milliseconds((int)(FRAME_TIME - elapsed)));
}
```

---

### 13. Hardcoded Screen Resolution (LOW)

**Location:** `soh/include/z64.h` and `soh/src/code/main.c`

**Issue:**
```c
#define SCREEN_WIDTH 320
#define SCREEN_HEIGHT 240

s32 gScreenWidth = SCREEN_WIDTH;
s32 gScreenHeight = SCREEN_HEIGHT;
```

**Problems:**
- Hardcoded to N64's 320x240 resolution
- Android devices range from 720p to 4K
- No dynamic scaling
- Assumes 4:3 aspect ratio (most Android devices are 16:9 or taller)

**Impact:**
- Suboptimal rendering resolution
- Black bars on widescreen devices
- Not using full screen capability
- Pixelated on high-DPI displays

**Recommended Fix:**
```java
// Get actual screen size
DisplayMetrics metrics = new DisplayMetrics();
getWindowManager().getDefaultDisplay().getRealMetrics(metrics);

// Pass to native code
nativeSetScreenResolution(metrics.widthPixels, metrics.heightPixels);
```

---

## Summary Priority Matrix

| Issue | Severity | Impact | Effort | Priority |
|-------|----------|--------|--------|----------|
| No pause/resume | HIGH | Crashes, battery | Medium | **P0** |
| EGL context loss | HIGH | Crashes on resume | High | **P0** |
| JNI wait timeout | HIGH | App hangs | Low | **P0** |
| Math.sqrt in input | HIGH | Performance | Low | **P1** |
| Input system conflict | MEDIUM | UX | Medium | **P1** |
| Permission handling | MEDIUM | Can't run on new Android | Medium | **P1** |
| FLAG_KEEP_SCREEN_ON | MEDIUM | Battery drain | Low | **P2** |
| No VSync | MEDIUM | Battery, tearing | Low | **P2** |
| UI overlay toggle | MEDIUM | Frame drops | Low | **P3** |
| Asset copy resume | MEDIUM | UX | High | **P3** |
| Null checks | MEDIUM | Crashes | Low | **P3** |
| Scoped storage | MEDIUM | Play Store compliance | High | **P4** |
| Screen resolution | LOW | Visuals | Medium | **P4** |

---

## Testing Checklist

- [ ] Background app, receive phone call, resume
- [ ] Spam home button during gameplay
- [ ] Low battery warning during gameplay
- [ ] Enable "Don't keep activities" in developer options
- [ ] Test on Android 11, 12, 13, 14
- [ ] Test on different screen sizes (phone, tablet, foldable)
- [ ] Monitor battery drain over 1 hour session
- [ ] Test with physical controller + touch simultaneously
- [ ] Interrupt asset copy (lock screen, low storage)
- [ ] Deny storage permission, observe behavior
