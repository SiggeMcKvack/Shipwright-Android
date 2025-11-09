# PC-to-Android Port Issues Report

**Date:** 2025-11-09
**Focus:** Desktop assumptions that don't translate to mobile, architectural mismatches

---

## Overview

Identified **10 categories of PC-to-Android port issues** where desktop assumptions conflict with Android's mobile constraints, lifecycle model, and input paradigm. These architectural mismatches contribute to instability and poor user experience.

---

## Desktop Assumption Issues

### 1. Fixed Resolution Assumptions (MEDIUM)

**Location:** `soh/include/z64.h`, `soh/src/code/main.c`

**Desktop Assumption:**
```c
#define SCREEN_WIDTH 320
#define SCREEN_HEIGHT 240

s32 gScreenWidth = SCREEN_WIDTH;  // N64 native resolution
s32 gScreenHeight = SCREEN_HEIGHT;
```

**Android Reality:**
- Devices range from 720p (1280x720) to 4K (3840x2160)
- Aspect ratios vary: 16:9, 18:9, 20:9, foldables
- Display density varies: 160 DPI to 640+ DPI
- Resolution can change (multi-window, rotation)

**Impact:**
- Game renders at 320x240 then upscales (pixelated)
- Doesn't use full screen capability
- Black bars on widescreen devices
- Poor visual quality on high-DPI screens

**Proper Mobile Approach:**
```java
// Get actual display size
DisplayMetrics metrics = new DisplayMetrics();
getWindowManager().getDefaultDisplay().getRealMetrics(metrics);

// Pass to native, render at native resolution
nativeSetScreenResolution(metrics.widthPixels, metrics.heightPixels);

// Support different aspect ratios
float aspectRatio = (float) metrics.widthPixels / metrics.heightPixels;
```

---

### 2. Desktop File Path Assumptions (HIGH)

**Location:** `soh/soh/Extractor/Extract.cpp`, asset loading code

**Desktop Assumption:**
```cpp
// Assumes file system paths work like desktop
std::filesystem::path assetPath = "/assets/extractor/xmls/";
```

**Android Reality:**
- APK assets in compressed archive (not filesystem)
- External storage requires permissions
- Scoped storage restrictions (Android 10+)
- Paths like `/sdcard/` deprecated
- Can't write to arbitrary locations

**Issues Found:**
```java
// Line 329 in MainActivity.java - Deprecated API
File targetRootFolder = new File(
    Environment.getExternalStorageDirectory(),  // DEPRECATED API 29
    "Android/media/com.dishii.soh/SOH/"
);
```

**Proper Mobile Approach:**
```java
// Use scoped storage paths
File appStorageDir;
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
    // Android 10+ scoped storage
    appStorageDir = getExternalFilesDir(null);
} else {
    appStorageDir = new File(
        Environment.getExternalStorageDirectory(),
        "SOH"
    );
}
```

---

### 3. Desktop Input Model Assumptions (HIGH)

**Location:** `soh/src/code/z_camera.c`, input handling

**Desktop Assumption:**
- Precise mouse input (pixel-perfect pointing)
- Keyboard + mouse always available
- Can easily switch between input devices
- Relative mouse motion for camera

**Android Reality:**
- Touch input is imprecise (finger covers area)
- No mouse/keyboard by default
- Virtual on-screen controls needed
- Touch is absolute position, not relative motion

**Conflicting Code:**
```c
// Three input systems all modifying same camera state
#ifdef __ANDROID__
newCamX += -touchCameraYaw * 10.0f;    // Absolute touch position
#endif

// But also:
newCamX += mouse.delta.x;               // Relative mouse motion
newCamX += controller.rightStick.x;     // Analog stick

// These have different semantics!
```

**Issues:**
1. Touch treated as relative when it's absolute on screen
2. All three sources add together (conflicting inputs)
3. No input priority system
4. No gesture support (pinch zoom, swipe)

**Proper Mobile Approach:**
```c
// Input priority system
CameraInput GetCameraInput() {
    if (PhysicalControllerActive()) {
        return GetControllerInput();  // Prefer controller
    } else if (TouchInputRecent()) {
        return ConvertTouchToRelative();  // Convert touch properly
    }
    return {0, 0};
}
```

---

### 4. Memory Allocation Assumptions (MEDIUM)

**Location:** `soh/src/code/main.c:112`

**Desktop Assumption:**
```c
gSystemHeapSize = 1024 * 1024 * 4;  // Fixed 4MB heap
```

**Android Reality:**
- Devices range from 1GB to 16GB+ RAM
- Low-end devices may have only 512MB available per app
- High-end devices can support much larger heaps
- Memory limits vary by device and Android version

**Impact:**
- Fixed 4MB might be too small for high-res textures
- Doesn't scale to device capabilities
- Wastes memory on low-end devices
- Underutilizes high-end devices

**Proper Mobile Approach:**
```java
// Query available memory
ActivityManager am = (ActivityManager) getSystemService(ACTIVITY_SERVICE);
int memoryClass = am.getMemoryClass();  // MB available to app

// Scale heap based on device
int heapSize;
if (memoryClass >= 512) {
    heapSize = 64 * 1024 * 1024;  // 64MB for high-end
} else if (memoryClass >= 256) {
    heapSize = 32 * 1024 * 1024;  // 32MB for mid-range
} else {
    heapSize = 16 * 1024 * 1024;  // 16MB for low-end
}
nativeSetHeapSize(heapSize);
```

---

### 5. Desktop Application Lifecycle (CRITICAL)

**Desktop Assumption:**
- App runs until user closes it
- Close button = termination
- Process lifecycle controlled by user
- Window minimize = still running full speed

**Android Reality:**
- Activity lifecycle: `onCreate → onStart → onResume → onPause → onStop → onDestroy`
- System can kill app in background anytime
- Must save state on `onPause` (not `onDestroy`)
- Should stop expensive operations when not visible

**Current Issues:**
```java
@Override
protected void onPause() {
    super.onPause();
    // Game continues rendering!
    // Audio keeps playing!
    // No resource release!
}
```

**Impact:**
- Battery drain while app in background
- System kills app due to resource usage
- State loss when app killed
- Audio plays over other apps

**Proper Mobile Approach:**
```java
@Override
protected void onPause() {
    super.onPause();

    // Save game state immediately (system may kill process)
    nativeSaveState();

    // Pause rendering
    nativePauseRendering();

    // Stop audio
    SDLAudioManager.pause();

    // Release camera/sensors
    releaseHardwareResources();
}

@Override
protected void onResume() {
    super.onResume();

    // Restore state
    nativeRestoreState();

    // Resume rendering
    nativeResumeRendering();

    // Resume audio
    SDLAudioManager.resume();
}
```

---

### 6. OpenGL vs OpenGL ES (MEDIUM)

**Desktop Assumption:**
- Full OpenGL 3.x/4.x available
- Desktop texture formats (DXT, etc.)
- Compatibility profile available
- Powerful GPU with lots of VRAM

**Android Reality:**
- OpenGL ES 2.0/3.0/3.1 (subset of desktop GL)
- Different texture formats (ETC2, ASTC)
- Only core profile (no compatibility)
- Mobile GPUs with limited memory

**Build Configuration:**
```cmake
# From app/build.gradle
arguments "-DUSE_OPENGLES=ON"
```

**Potential Issues:**
- Code may use GL functions not in ES
- Shaders may lack precision qualifiers
- Texture formats may need conversion
- No validation shown in code

**Proper Mobile Approach:**
```cpp
#ifdef USE_OPENGLES
    // Use ES-specific code paths
    #define GL_VERSION GL_ES_VERSION_3_0

    // Precision qualifiers required in shaders
    const char* fragmentShader = R"(
        precision mediump float;  // Required in ES
        varying vec2 texCoord;
        // ...
    )";
#else
    // Desktop GL code
#endif
```

---

### 7. Blocking File Dialogs (HIGH)

**Desktop Assumption:**
```cpp
// Desktop can block and show file dialog
std::string path = ShowFileDialog("Select ROM");
// Execution pauses here until user selects file
UseRomFile(path);
```

**Android Reality:**
- All UI operations must be asynchronous
- Blocking main thread = ANR (Application Not Responding)
- File picker is separate Activity (callback-based)
- Cannot block native thread waiting for Java UI

**Current Implementation:**
```cpp
#ifdef __ANDROID__
bool fileDialogOpen = false;  // Global flag - RACE CONDITION
const char* javaRomPath = NULL;

// Native code waits in loop - BAD
while (fileDialogOpen) {
    std::this_thread::sleep_for(10ms);  // Polling - wasteful
}
// Uses javaRomPath after loop
#endif
```

**Issues:**
1. Global variables without synchronization
2. Polling wastes CPU
3. No timeout (can hang forever)
4. Assumes single-threaded access

**Proper Mobile Approach:**
```cpp
// Use callback-based approach
void RequestRomFile(std::function<void(const char*)> callback) {
    JNIEnv* env = SDL_AndroidGetJNIEnv();

    // Store callback
    gRomSelectCallback = callback;

    // Launch file picker (non-blocking)
    LaunchFilePicker(env);
}

// JNI callback when file selected
extern "C" void JNICALL Java_MainActivity_onRomSelected(
    JNIEnv* env, jobject obj, jstring path) {

    const char* pathStr = env->GetStringUTFChars(path, 0);

    // Invoke callback
    if (gRomSelectCallback) {
        gRomSelectCallback(pathStr);
    }

    env->ReleaseStringUTFChars(path, pathStr);
}
```

---

### 8. Hardcoded Platform Checks (MEDIUM)

**Location:** Multiple files with `#ifdef __ANDROID__`

**Issues:**
```cpp
// Line 46 in main.c - Hardcoded class name
jclass mainActivityClass = (*env)->FindClass(env,
    "com/dishii/soh/MainActivity");  // String literal - brittle
```

**Problems:**
1. Class name could change (refactoring breaks it)
2. No compile-time checking
3. Fails silently at runtime if class renamed
4. Should use Java's class reference instead

**Better Approach:**
```cpp
// Get class from activity object (always correct)
jobject activity = SDL_AndroidGetActivity();
jclass activityClass = (*env)->GetObjectClass(env, activity);

// Find method without hardcoded class name
jmethodID method = (*env)->GetMethodID(env, activityClass,
    "waitForSetupFromNative", "()V");
```

---

### 9. No Power Management (MEDIUM)

**Desktop Assumption:**
- Plugged into AC power
- Can run at full speed indefinitely
- No thermal constraints
- Fan cooling available

**Android Reality:**
- Running on battery (power constrained)
- Thermal throttling after sustained load
- No active cooling (passive only)
- Users notice device heat/battery drain

**Current Code:**
```java
// Line 152 in MainActivity.java
getWindow().addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON);
// Screen NEVER turns off, even in menus
```

**Issues:**
1. No VSync = renders at maximum FPS (wastes power)
2. Screen always on (battery drain)
3. Continuous rendering even in menus (unnecessary)
4. No low-power mode

**Proper Mobile Approach:**
```cpp
// Adaptive rendering
void RenderFrame() {
    if (InGameplay()) {
        RenderAt60FPS();
        KeepScreenOn(true);
    } else if (InMenu()) {
        RenderAt30FPS();  // Menus don't need 60 FPS
        KeepScreenOn(false);  // Allow screen dimming
    } else if (InCutscene()) {
        RenderAt24FPS();  // Match video framerate
        KeepScreenOn(true);
    }
}

// Implement VSync
SDL_GL_SetSwapInterval(1);
```

---

### 10. Single-Window Assumption (LOW)

**Desktop Assumption:**
- One window = one application instance
- Window size controlled by user
- Window can be minimized but keeps running

**Android Reality:**
- Multi-window mode (split screen)
- Picture-in-picture mode
- Freeform windows (Samsung DeX)
- Window size changed by system

**Current Code:**
- No handling for multi-window mode
- No PiP support
- Assumes full-screen only

**Manifest:**
```xml
<!-- Should declare multi-window support -->
<activity
    android:name=".MainActivity"
    android:resizeableActivity="true"  <!-- Missing -->
    android:supportsPictureInPicture="true">  <!-- Missing -->
```

---

## Architecture Mismatch Summary

| Desktop Model | Android Reality | Current Status | Risk |
|---------------|-----------------|----------------|------|
| Fixed resolution | Variable resolution | ❌ Hardcoded | Medium |
| File system paths | Scoped storage | ⚠️ Deprecated API | High |
| Always-on execution | Lifecycle managed | ❌ No lifecycle handling | Critical |
| Synchronous I/O | Async required | ❌ Blocks threads | High |
| Mouse + keyboard | Touch primary | ⚠️ Conflicting inputs | High |
| Unlimited memory | Constrained | ⚠️ Fixed allocation | Medium |
| OpenGL full | OpenGL ES subset | ✅ Build flag set | Low |
| Modal dialogs | Async callbacks | ❌ Polling loop | High |
| AC powered | Battery powered | ❌ No optimization | Medium |
| Single window | Multi-window | ❌ Not supported | Low |

**Legend:** ✅ Handled correctly | ⚠️ Partial/deprecated | ❌ Not handled

---

## Recommended Port Improvements

### Phase 1: Critical Fixes
1. **Implement proper lifecycle handling** (onPause/onResume)
2. **Fix file dialog async pattern** (remove polling loop)
3. **Update storage APIs** (migrate from deprecated paths)
4. **Add input priority system** (prevent conflicts)

### Phase 2: Performance
1. **Dynamic resolution** based on device capabilities
2. **Implement VSync** and frame rate limiting
3. **Power management** (adaptive rendering)
4. **Memory scaling** based on device RAM

### Phase 3: User Experience
1. **Multi-window support**
2. **Gesture controls** (pinch, swipe)
3. **Haptic feedback** properly integrated
4. **Screen orientation** handling

---

## Testing on Real Devices

### Device Categories to Test
1. **Low-end** (2GB RAM, 720p, Android 10)
   - Test: Memory pressure, performance

2. **Mid-range** (4GB RAM, 1080p, Android 12)
   - Test: Typical user experience

3. **High-end** (8GB+ RAM, 1440p+, Android 14)
   - Test: Visual quality, feature support

4. **Tablet** (Different aspect ratio)
   - Test: UI scaling, resolution handling

5. **Foldable** (Dynamic screen changes)
   - Test: Resolution changes, multi-window

### Test Scenarios
- [ ] Fresh install on each device category
- [ ] Background app, receive call, resume
- [ ] Low battery behavior
- [ ] Storage full scenario
- [ ] Airplane mode (no network)
- [ ] Multi-window split screen
- [ ] Screen rotation during gameplay
- [ ] Physical controller + touch simultaneously
- [ ] 2-hour continuous gameplay session

---

## Migration Path

### From Desktop Paradigm
```cpp
// Desktop: Synchronous, blocking
std::string file = ShowFileDialog();
LoadROM(file);

// Desktop: Fixed resources
AllocateHeap(4MB);

// Desktop: Always running
while (running) { RenderFrame(); }
```

### To Mobile Paradigm
```cpp
// Mobile: Asynchronous, non-blocking
RequestFileDialog([](std::string file) {
    LoadROM(file);
});

// Mobile: Device-aware
int heapSize = GetDeviceMemoryClass() * MB;
AllocateHeap(heapSize);

// Mobile: Lifecycle-aware
while (running) {
    if (isVisible && !isPaused) {
        RenderFrame();
    } else {
        WaitForResume();
    }
}
```
