# Shipwright-Android Codebase Audit Summary

**Date:** 2025-11-09
**Project:** Shipwright-Android (Zelda: Ocarina of Time PC port for Android)
**Audit Focus:** Stability, Memory Leaks, Performance, Android-specific Issues

---

## Executive Summary

This comprehensive audit identified **multiple critical stability and performance issues** in the Shipwright-Android codebase, particularly related to the PC-to-Android port. The application has **10 critical memory leaks**, **9 high-priority threading issues**, and **13 Android-specific concerns** that likely contribute to the occasional crashes reported.

### Severity Breakdown

| Category | Critical | High | Medium | Low | Total |
|----------|----------|------|--------|-----|-------|
| Memory Leaks | 3 | 4 | 3 | 0 | 10 |
| Threading/Concurrency | 1 | 4 | 4 | 0 | 9 |
| Performance Issues | 1 | 2 | 8 | 2 | 13 |
| PC-to-Android Port Issues | 0 | 5 | 5 | 0 | 10 |
| **TOTAL** | **5** | **15** | **20** | **2** | **42** |

---

## Top Priority Issues (Must Fix for Stability)

### 1. **Singleton Memory Leaks (CRITICAL)**
- **Location:** `soh/soh/OTRGlobals.cpp:1206-1238`
- **Issue:** 8-10 singleton instances created with `new` but never deleted in `DeinitOTR()`
- **Impact:** Application-wide memory leak on every session, worsens with each restart
- **Fix:** Add proper deletion in `DeinitOTR()` function

### 2. **Camera String Memory Leak (CRITICAL)**
- **Location:** `soh/soh/OTRGlobals.cpp:442-447`
- **Issue:** Camera strings allocated with `malloc()` and `strdup()` but never freed
- **Impact:** Memory leak acknowledged in code comment: "never deallocated..."
- **Fix:** Free allocations during shutdown or convert to static allocation

### 3. **JNI Race Conditions (CRITICAL)**
- **Location:** `soh/soh/Extractor/Extract.cpp:118-119`, `soh/src/code/z_camera.c:43-44`
- **Issue:** Global variables `javaRomPath`, `fileDialogOpen`, `touchCameraYaw`, `touchCameraPitch` accessed from multiple threads without synchronization
- **Impact:** Can cause crashes when Java and native threads access simultaneously
- **Fix:** Add mutex protection or use atomic variables

### 4. **SDLActivity Thread State Race Conditions (CRITICAL)**
- **Location:** `Android/app/src/main/java/org/libsdl/app/SDLActivity.java`
- **Issue:** Multiple static variables (`mSDLThread`, `mSurface`, `mIsResumedCalled`, etc.) modified without synchronization
- **Impact:** Activity lifecycle race conditions causing random crashes
- **Fix:** Synchronize all access to shared state variables

### 5. **Network Thread Synchronization (HIGH)**
- **Location:** `soh/soh/Network/Network.cpp`
- **Issue:** `isEnabled` and `isConnected` flags read/written from multiple threads without atomics
- **Impact:** Thread may not stop properly, stale reads causing incorrect behavior
- **Fix:** Convert to `std::atomic<bool>`

---

## Android-Specific Stability Issues

### Lifecycle Management
1. **No proper pause/resume handling** - Game continues rendering in background
2. **FLAG_KEEP_SCREEN_ON prevents proper power management** - Battery drain, no sleep
3. **No EGL context recreation** - Can crash on activity lifecycle events
4. **JNI blocking without timeout** - `wait_for_java_setup()` can hang indefinitely

### Input Handling Conflicts
1. **Three input systems competing** - Touch, mouse, and joystick all modify same camera variables
2. **Math.sqrt() in touch handler** - Expensive operation called 60+ times per second
3. **No input batching** - Multiple JNI calls per touch event creating overhead

### Performance Issues
1. **No VSync synchronization** - Renders frames at arbitrary rates, wasting battery
2. **Small file I/O buffers (1KB)** - Should be 64KB for large asset files
3. **UI visibility toggles cause layout thrashing** - Should use View.GONE instead of View.INVISIBLE

---

## Detailed Reports

The following detailed reports provide comprehensive analysis of each issue category:

1. **[MEMORY_LEAKS.md](./MEMORY_LEAKS.md)** - Detailed analysis of all 10 memory leak issues
2. **[THREADING_ISSUES.md](./THREADING_ISSUES.md)** - Concurrency and race condition problems
3. **[ANDROID_STABILITY.md](./ANDROID_STABILITY.md)** - Android-specific stability concerns
4. **[PERFORMANCE_ISSUES.md](./PERFORMANCE_ISSUES.md)** - Performance bottlenecks and optimizations
5. **[PORT_ISSUES.md](./PORT_ISSUES.md)** - PC-to-Android port architectural mismatches

---

## Recommended Fix Priority

### Phase 1: Critical Stability (1-2 weeks)
1. Fix singleton memory leaks in `DeinitOTR()`
2. Add mutex protection to JNI global variables
3. Synchronize SDLActivity thread state access
4. Convert network flags to atomic types
5. Add timeout to `wait_for_java_setup()`

### Phase 2: Android Lifecycle (1 week)
1. Implement proper onPause/onResume to stop rendering
2. Add EGL context recreation handling
3. Fix FLAG_KEEP_SCREEN_ON usage (make conditional)
4. Resolve input system conflicts

### Phase 3: Performance (1-2 weeks)
1. Implement VSync/frame rate limiting
2. Replace Math.sqrt with squared-distance checks
3. Batch JNI input calls
4. Increase file I/O buffer sizes
5. Fix UI overlay toggle efficiency

### Phase 4: Memory Cleanup (1 week)
1. Free camera strings and message tables
2. Add destructors to debug viewer classes
3. Fix vertex buffer cleanup
4. Implement RAII patterns with smart pointers

---

## Testing Recommendations

1. **Memory Leak Testing**
   - Use Android Studio Memory Profiler during extended sessions
   - Monitor memory growth over multiple app restarts
   - Check for memory increase after activity pause/resume cycles

2. **Thread Safety Testing**
   - Enable ThreadSanitizer during development builds
   - Test rapid activity lifecycle transitions
   - Stress test file picker while game is loading

3. **Performance Testing**
   - Monitor battery drain during 1-hour gameplay session
   - Check thermal throttling on sustained play
   - Measure frame times and identify stuttering

4. **Stability Testing**
   - Extended play sessions (2+ hours)
   - Rapid app switching (home button spam)
   - Low memory conditions (background apps)
   - Device rotation tests

---

## Conclusion

The Shipwright-Android port is functional but has significant stability and performance issues stemming from:

1. **Desktop code assumptions** that don't translate to mobile
2. **Incomplete cleanup** in shutdown paths (memory leaks)
3. **Thread safety issues** from concurrent Java/C++ access
4. **Android lifecycle mismatches** causing crashes on pause/resume

Addressing the **Phase 1 critical issues** should significantly improve stability and reduce crashes. The memory leaks and race conditions are the most likely culprits for the occasional crashes reported.

**Estimated effort to address all issues:** 5-7 weeks of development + 2-3 weeks testing

---

## Files Requiring Changes

### High Priority Files
- `soh/soh/OTRGlobals.cpp` - Singleton cleanup, camera string leak
- `soh/soh/Extractor/Extract.cpp` - JNI race conditions, ROM picker
- `soh/src/code/z_camera.c` - Touch camera race conditions
- `soh/src/code/main.c` - JNI wait timeout
- `Android/app/src/main/java/org/libsdl/app/SDLActivity.java` - Thread synchronization
- `Android/app/src/main/java/com/dishii/soh/MainActivity.java` - Lifecycle, performance

### Medium Priority Files
- `soh/soh/z_message_OTR.cpp` - Message table leaks
- `soh/soh/Network/Network.cpp` - Network thread flags
- `soh/soh/Network/CrowdControl/CrowdControl.cpp` - Mutex usage
- `soh/soh/SaveManager.cpp` - File I/O optimization
- Various enhancement/debug files - Missing destructors

---

**Report Generated:** Automated codebase audit
**Next Steps:** Review detailed reports and prioritize fixes based on crash analytics
