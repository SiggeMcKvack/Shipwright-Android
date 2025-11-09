# Threading and Concurrency Issues Report

**Date:** 2025-11-09
**Severity:** CRITICAL - Multiple race conditions can cause crashes

---

## Overview

Found **9 distinct threading and synchronization issues** involving race conditions, improper mutex usage, and unsynchronized shared state. These issues are particularly dangerous on Android where lifecycle callbacks occur on different threads than the main game loop.

---

## Critical Threading Issues

### 1. Unsynchronized Static Variables in SDLActivity (CRITICAL)

**Location:** `Android/app/src/main/java/org/libsdl/app/SDLActivity.java`

**Affected Variables:**
- `mSDLThread` (line 223) - SDL main thread reference
- `mSurface` (line 212) - Rendering surface
- `mIsResumedCalled` (line 172) - Resume state flag
- `mHasFocus` (line 172) - Focus state flag
- `mNextNativeState`, `mCurrentNativeState` (lines 204-205) - State machine
- `mSingleton` (line 187) - Activity singleton reference

**Issue:**
```java
// onDestroy() called on UI thread (line 598)
if (SDLActivity.mSDLThread != null) {
    SDLActivity.nativeSendQuit();
    try {
        SDLActivity.mSDLThread.join();  // Reading mSDLThread
    } catch(Exception e) { }
}

// Meanwhile in SDLMain thread (line 1893)
SDLActivity.mSDLThread = null;  // Writing mSDLThread - RACE!
SDLActivity.mSingleton.finish();
```

**Race Condition:**
- UI thread reads `mSDLThread` to call `join()`
- SDL thread writes `mSDLThread = null` concurrently
- No synchronization between threads
- Can result in null pointer or incomplete shutdown

**Impact:**
- Random crashes during app shutdown
- Activity lifecycle confusion
- Incomplete cleanup leaving threads running

**Recommended Fix:**
```java
// Add synchronization
private static final Object sThreadLock = new Object();

// In onDestroy()
synchronized (sThreadLock) {
    if (SDLActivity.mSDLThread != null) {
        SDLActivity.nativeSendQuit();
        // ... join logic
    }
}

// In SDLMain thread
synchronized (sThreadLock) {
    SDLActivity.mSDLThread = null;
}
```

---

### 2. JNI Global Variable Race Conditions (CRITICAL)

**Location:** `soh/soh/Extractor/Extract.cpp:118-119` and `soh/src/code/z_camera.c:43-44`

**Issue - File Picker:**
```cpp
// Global variables - NO synchronization
const char* javaRomPath = NULL;
bool fileDialogOpen = false;

// Called from C main thread
void openFilePickerFromC(JNIEnv* env, jobject javaObject) {
    fileDialogOpen = true;  // WRITE
    // ... call Java method
}

// Called from Java UI thread via JNI
extern "C" void JNICALL Java_com_dishii_soh_MainActivity_nativeHandleSelectedFile(
    JNIEnv* env, jobject obj, jstring filePath) {
    javaRomPath = strdup(filePathStr);  // WRITE
    fileDialogOpen = false;  // WRITE - RACE!
}

// Read from main thread
while (fileDialogOpen) {  // READ - can see stale value
    std::this_thread::sleep_for(10ms);
}
```

**Issue - Touch Camera:**
```c
// In z_camera.c - Global variables, no synchronization
float touchCameraYaw = 0;
float touchCameraPitch = 0;

// Called from Java UI thread 60+ times per second
extern void JNICALL Java_com_dishii_soh_MainActivity_setCameraState(
    JNIEnv *env, jobject jobj, jint axis, jfloat value) {
    switch(axis){
        case 0: touchCameraYaw = value;    break;  // WRITE
        case 1: touchCameraPitch = value;  break;  // WRITE
    }
}

// Read from game thread in camera update (60 FPS)
newCamX += -touchCameraYaw * 10.0f;    // READ - RACE!
newCamY += touchCameraPitch * 10.0f;   // READ - RACE!
```

**Impact:**
- **File Picker:** Can miss file selection, infinite wait loop, or use wrong file path
- **Touch Camera:** Torn reads causing camera jitter, incorrect camera angles, or stuttering
- No memory barriers = CPU may reorder operations
- ARM weak memory model makes this worse on Android

**Recommended Fix:**
```cpp
// File Picker - Use atomics
#include <atomic>
std::atomic<const char*> javaRomPath{nullptr};
std::atomic<bool> fileDialogOpen{false};

// Touch Camera - Use atomics
#ifdef __ANDROID__
#include <atomic>
std::atomic<float> touchCameraYaw{0.0f};
std::atomic<float> touchCameraPitch{0.0f};
#endif
```

---

### 3. Network Thread Synchronization Issues (HIGH)

**Location:** `soh/soh/Network/Network.cpp`

**Issue:**
```cpp
class Network {
    bool isEnabled = false;   // NOT atomic
    bool isConnected = false; // NOT atomic
    std::thread receiveThread;

    void Enable() {
        isEnabled = true;  // WRITE from main thread
        receiveThread = std::thread(&Network::ReceiveFromServer, this);
    }

    void Disable() {
        isEnabled = false;  // WRITE from main thread - RACE!
        receiveThread.join();  // Can deadlock
    }

    void ReceiveFromServer() {
        while (isEnabled) {  // READ from worker thread - RACE!
            while (!isConnected && isEnabled) {  // Double-check without atomics
                // ... connection attempt
                isConnected = true;  // WRITE from worker thread
            }
        }
    }
};
```

**Race Conditions:**
1. Main thread writes `isEnabled = false`
2. Worker thread reads `isEnabled` - may see stale `true` value
3. Worker thread doesn't exit, `join()` blocks forever
4. `isConnected` written by worker, read by main thread without sync

**Impact:**
- Thread may not stop when Disable() called
- Deadlock waiting for thread to join
- Stale connection state causing incorrect behavior

**Recommended Fix:**
```cpp
std::atomic<bool> isEnabled{false};
std::atomic<bool> isConnected{false};
```

---

### 4. CrowdControl Mutex Held During Sleep (HIGH)

**Location:** `soh/soh/Network/CrowdControl/CrowdControl.cpp:71-121`

**Issue:**
```cpp
void CrowdControl::ProcessActiveEffects() {
    while (isEnabled) {
        activeEffectsMutex.lock();  // LOCK ACQUIRED

        auto it = activeEffects.begin();
        while (it != activeEffects.end()) {
            // ... process effects ...
            it++;
        }

        activeEffectsMutex.unlock();
        std::this_thread::sleep_for(std::chrono::seconds(1));  // Sleep OUTSIDE lock (good)
    }
}

// But in OnIncomingJson():
activeEffectsMutex.lock();
activeEffects.push_back(incomingEffect);  // Quick operation
activeEffectsMutex.unlock();
```

**Issue:**
- While the sleep is outside the lock (good), the entire effect processing happens under lock
- Other threads blocked from adding effects during processing
- Lock contention can cause network thread to stall

**Better Pattern:**
```cpp
void CrowdControl::ProcessActiveEffects() {
    while (isEnabled) {
        std::vector<Effect> effectsCopy;

        {
            std::lock_guard<std::mutex> lock(activeEffectsMutex);
            effectsCopy = activeEffects;  // Copy under lock
        }

        // Process without holding lock
        for (auto& effect : effectsCopy) {
            // ... process ...
        }

        std::this_thread::sleep_for(std::chrono::seconds(1));
    }
}
```

---

### 5. HIDDeviceUSB Input Thread Not Synchronized (HIGH)

**Location:** `Android/app/src/main/java/org/libsdl/app/HIDDeviceUSB.java`

**Issue:**
```java
private boolean mRunning;  // NOT volatile
private Thread mInputThread;

public boolean open() {
    mRunning = true;  // Write on main thread
    mInputThread = new InputThread();
    mInputThread.start();  // Child thread reads mRunning
    return true;
}

class InputThread extends Thread {
    public void run() {
        while (mRunning) {  // Read on worker thread - RACE!
            // ... read from USB ...
        }
    }
}

public void close() {
    mRunning = false;  // Write on main thread - RACE!
    mInputThread.join();
}
```

**Impact:**
- Worker thread may not see `mRunning = false` write
- Thread doesn't stop, `join()` blocks forever
- USB resources not released

**Recommended Fix:**
```java
private volatile boolean mRunning;  // Add volatile
```

---

### 6. MainActivity Setup Latch Issues (MEDIUM)

**Location:** `Android/app/src/main/java/com/dishii/soh/MainActivity.java`

**Issue:**
```java
private static final CountDownLatch setupLatch = new CountDownLatch(1);

public void checkAndSetupFiles() {
    if (!targetRootFolder.exists() || isMissingAssets) {
        new AlertDialog.Builder(this)
            .setPositiveButton("OK", (dialog, which) -> {
                Executors.newSingleThreadExecutor().execute(() -> {  // Anonymous executor
                    setupFilesInBackground(targetRootFolder);  // Counts down latch
                });
            })
            .show();
    } else {
        setupLatch.countDown();
    }
}

// In MainActivity.waitForSetupFromNative() - called from C thread
setupLatch.await();  // NO TIMEOUT - can block forever
```

**Issues:**
1. Executor created but never stored - cannot be shut down
2. If dialog cancelled, latch never counted down
3. `await()` has no timeout - native thread blocks forever
4. Resource leak from unclosed executor

**Impact:**
- Native thread hangs indefinitely if setup fails
- App appears frozen
- Executor threads leak

**Recommended Fix:**
```java
private ExecutorService setupExecutor = Executors.newSingleThreadExecutor();

public void checkAndSetupFiles() {
    // ... dialog setup ...
    setupExecutor.execute(() -> {
        setupFilesInBackground(targetRootFolder);
    });
}

// Add timeout
public static void waitForSetupFromNative() {
    try {
        if (!setupLatch.await(60, TimeUnit.SECONDS)) {
            Log.e(TAG, "Setup timeout - proceeding anyway");
        }
    } catch (InterruptedException e) {
        Log.e(TAG, "Setup interrupted");
    }
}

// In onDestroy()
setupExecutor.shutdown();
```

---

### 7. Audio Thread Condition Variable Misuse (MEDIUM)

**Location:** `soh/soh/OTRGlobals.cpp:546-591`

**Issue:**
```cpp
void OTRAudio_Thread() {
    while (audio.running) {
        {
            std::unique_lock<std::mutex> Lock(audio.mutex);
            while (!audio.processing && audio.running) {
                audio.cv_to_thread.wait(Lock);  // Line 551
            }
            // Lock released here automatically
        }
        std::unique_lock<std::mutex> Lock(audio.mutex);  // Line 558 - RE-ACQUIRED!

        // Do audio work while holding lock...
        audio.processing = false;
        audio.cv_from_thread.notify_one();
    }
}
```

**Issue:**
- Lock released and immediately re-acquired
- Window where state can change between checks
- Should keep lock held if continuing to use shared state

**Recommended Fix:**
```cpp
void OTRAudio_Thread() {
    while (audio.running) {
        std::unique_lock<std::mutex> Lock(audio.mutex);

        while (!audio.processing && audio.running) {
            audio.cv_to_thread.wait(Lock);
        }

        if (!audio.running) break;

        // Process audio while holding lock
        // ... audio work ...

        audio.processing = false;
        audio.cv_from_thread.notify_one();
    }
}
```

---

### 8. SDLActivity Lifecycle State Machine (MEDIUM)

**Location:** `Android/app/src/main/java/org/libsdl/app/SDLActivity.java:678-725`

**Issue:**
```java
public static void handleNativeState() {
    if (mNextNativeState == mCurrentNativeState) {  // Read without sync
        return;
    }

    if (mNextNativeState == NativeState.RESUMED) {
        if (mSurface.mIsSurfaceReady && mHasFocus && mIsResumedCalled) {
            if (mSDLThread == null) {  // TOCTOU race
                mSDLThread = new Thread(new SDLMain(), "SDLThread");
                mSDLThread.start();
            }
        }
    }
    // ... more state transitions
}
```

**Race Condition (Time-of-Check-Time-of-Use):**
1. Thread A checks `mSDLThread == null` → true
2. Thread B checks `mSDLThread == null` → true
3. Thread A creates new SDL thread
4. Thread B creates new SDL thread (overwrites!)
5. First thread leaks, second thread runs

**Impact:**
- Multiple SDL threads created
- First thread becomes orphaned
- Unpredictable behavior with two game loops

**Recommended Fix:**
```java
private static final Object sStateLock = new Object();

public static void handleNativeState() {
    synchronized (sStateLock) {
        if (mNextNativeState == mCurrentNativeState) {
            return;
        }
        // ... rest of method
    }
}
```

---

### 9. HIDDeviceManager Native Callback Under Lock (HIGH)

**Location:** `Android/app/src/main/java/org/libsdl/app/HIDDeviceManager.java:337-358`

**Issue:**
```java
private void connectHIDDeviceUSB(UsbDevice usbDevice) {
    synchronized (this) {  // Lock acquired
        for (int interface_index = 0; interface_index < usbDevice.getInterfaceCount(); interface_index++) {
            HIDDeviceUSB device = new HIDDeviceUSB(this, usbDevice, interface_index);
            int id = device.getId();
            mDevicesById.put(id, device);
            HIDDeviceConnected(...);  // Line 354 - Calls native code UNDER LOCK
        }
    }
}
```

**Issue:**
- Native JNI call made while holding Java monitor lock
- If native code tries to call back to Java, can deadlock
- Native code execution time unpredictable, holds lock longer

**Deadlock Scenario:**
1. Java thread holds monitor lock, calls native code
2. Native code tries to call Java method that needs same lock
3. Deadlock - neither can proceed

**Recommended Fix:**
```java
private void connectHIDDeviceUSB(UsbDevice usbDevice) {
    List<Integer> deviceIds = new ArrayList<>();

    synchronized (this) {
        for (int interface_index = 0; interface_index < usbDevice.getInterfaceCount(); interface_index++) {
            HIDDeviceUSB device = new HIDDeviceUSB(this, usbDevice, interface_index);
            int id = device.getId();
            mDevicesById.put(id, device);
            deviceIds.add(id);
        }
    }

    // Call native code OUTSIDE lock
    for (int id : deviceIds) {
        HIDDeviceConnected(id);
    }
}
```

---

## Summary Table

| Issue | Severity | Type | Location | Crash Risk |
|-------|----------|------|----------|------------|
| SDLActivity static vars | CRITICAL | Race condition | SDLActivity.java | High |
| JNI global variables | CRITICAL | Race condition | Extract.cpp, z_camera.c | High |
| Network thread flags | HIGH | Race condition | Network.cpp | Medium |
| HID input thread | HIGH | Race condition | HIDDeviceUSB.java | Medium |
| HID manager callback | HIGH | Deadlock risk | HIDDeviceManager.java | High |
| CrowdControl mutex | HIGH | Lock contention | CrowdControl.cpp | Low |
| Setup latch timeout | MEDIUM | Hang/timeout | MainActivity.java | Medium |
| Audio thread locks | MEDIUM | Logic error | OTRGlobals.cpp | Low |
| Lifecycle state machine | MEDIUM | TOCTOU race | SDLActivity.java | Medium |

---

## Testing Recommendations

### Thread Sanitizer (TSan)
```bash
# Enable ThreadSanitizer in build
cmake -DCMAKE_BUILD_TYPE=Debug \
      -DCMAKE_CXX_FLAGS="-fsanitize=thread" \
      -DCMAKE_C_FLAGS="-fsanitize=thread"
```

### Stress Testing
1. **Rapid lifecycle transitions** - Spam home button during gameplay
2. **File picker spam** - Open/close file picker rapidly
3. **Network connect/disconnect** - Toggle network repeatedly
4. **USB controller hotplug** - Connect/disconnect USB device rapidly
5. **Low memory** - Run with other apps consuming memory

### Android Strictmode
```java
if (BuildConfig.DEBUG) {
    StrictMode.setThreadPolicy(new StrictMode.ThreadPolicy.Builder()
        .detectAll()
        .penaltyLog()
        .build());
}
```

---

## Recommended Fixes Priority

1. **Immediate:** Add `volatile` or `AtomicBoolean` to all shared flags
2. **High:** Convert JNI globals to atomic types with memory barriers
3. **High:** Add synchronization to SDLActivity state management
4. **Medium:** Add timeout to setup latch, fix executor leak
5. **Medium:** Move native callbacks outside synchronized blocks
