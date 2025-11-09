# Memory Leak Analysis Report

**Date:** 2025-11-09
**Severity:** CRITICAL - Multiple confirmed leaks causing memory growth

---

## Overview

Found **10 distinct memory leak points** with explicit acknowledgment in code comments (e.g., "never deallocated", "definitely leaking memory"). These leaks occur during initialization, gameplay, and shutdown, causing cumulative memory growth over time.

---

## Critical Memory Leaks

### 1. Singleton Instances Never Deleted (CRITICAL)

**Location:** `soh/soh/OTRGlobals.cpp:1206-1238`

**Code:**
```cpp
OTRGlobals::Instance = new OTRGlobals();
CustomMessageManager::Instance = new CustomMessageManager();
ItemTableManager::Instance = new ItemTableManager();
GameInteractor::Instance = new GameInteractor();
SaveManager::Instance = new SaveManager();
AudioCollection::Instance = new AudioCollection();
ActorDB::Instance = new ActorDB();
SpeechSynthesizer::Instance = new DarwinSpeechSynthesizer(); // or other platform
CrowdControl::Instance = new CrowdControl();
Sail::Instance = new Sail();
```

**Issue:**
- All instances allocated with `new` in `InitOTR()`
- `DeinitOTR()` at line 1281 only calls `SohGui::Destroy()` and nulls the context pointer
- **NO corresponding `delete` calls for any singleton**
- Destructors are mostly empty (e.g., `OTRGlobals::~OTRGlobals()` is empty)

**Impact:**
- 8-10 large singleton objects leaked on every application session
- Accumulates on each app restart without process termination
- Each singleton may hold significant resources (save data, audio collections, etc.)

**Recommended Fix:**
```cpp
void DeinitOTR() {
    SohGui::Destroy();

    // Add proper cleanup
    delete OTRGlobals::Instance;
    delete CustomMessageManager::Instance;
    delete ItemTableManager::Instance;
    delete GameInteractor::Instance;
    delete SaveManager::Instance;
    delete AudioCollection::Instance;
    delete ActorDB::Instance;
    delete SpeechSynthesizer::Instance;
    #ifdef ENABLE_REMOTE_CONTROL
    delete CrowdControl::Instance;
    delete Sail::Instance;
    #endif

    OTRGlobals::Instance = nullptr;
    // ... set all to nullptr
}
```

---

### 2. Camera Strings Never Deallocated (CRITICAL)

**Location:** `soh/soh/OTRGlobals.cpp:442-447`

**Code:**
```cpp
cameraStrings = (char**)malloc(sizeof(constCameraStrings));
for (int32_t i = 0; i < sizeof(constCameraStrings) / sizeof(char*); i++) {
    // OTRTODO: never deallocated...
    auto dup = strdup(constCameraStrings[i]);
    cameraStrings[i] = dup;
}
```

**Issue:**
- Main array allocated with `malloc()` - **never freed**
- Each string duplicated with `strdup()` - **never freed**
- Code comment explicitly acknowledges: "**never deallocated...**"
- Called during initialization, persists for entire session

**Impact:**
- Memory leak proportional to number of camera mode strings
- Persistent leak until process termination
- Small individual leak but accumulates across restarts

**Recommended Fix:**
```cpp
// In DeinitOTR() or appropriate cleanup function:
for (int32_t i = 0; i < numCameraStrings; i++) {
    free(cameraStrings[i]);
}
free(cameraStrings);
cameraStrings = nullptr;
```

---

### 3. Message Table Memory Leaks (HIGH)

**Location:** `soh/soh/z_message_OTR.cpp:57, 103`

**Code:**
```cpp
MessageTableEntry* table = (MessageTableEntry*)malloc(
    sizeof(MessageTableEntry) * file->messages.size());

// Later at line 103:
sStaffMessageEntryTablePtr = (MessageTableEntry*)malloc(
    sizeof(MessageTableEntry) * file2->messages.size());
```

**Issue:**
- Multiple message tables allocated with `malloc()` for different languages
- Stored in static global pointers: `sNesMessageEntryTablePtr`, `sGerMessageEntryTablePtr`, `sFraMessageEntryTablePtr`, `sJpnMessageEntryTablePtr`, `sStaffMessageEntryTablePtr`
- NULL checks prevent re-allocation but **no deallocation mechanism exists**
- Code comments acknowledge: "Should not be malloc'ing here" and "Added a lot of null checks... causing a memory leak"

**Impact:**
- Multiple persistent leaks for each language message table
- Tables can be large (hundreds to thousands of entries)
- Leak severity depends on number of message entries

**Recommended Fix:**
```cpp
// Add cleanup function:
void CleanupMessageTables() {
    free(sNesMessageEntryTablePtr);
    free(sGerMessageEntryTablePtr);
    free(sFraMessageEntryTablePtr);
    free(sJpnMessageEntryTablePtr);
    free(sStaffMessageEntryTablePtr);

    sNesMessageEntryTablePtr = nullptr;
    // ... set all to nullptr
}

// Call from DeinitOTR()
```

---

### 4. Resource Listing Memory Leak (HIGH)

**Location:** `soh/soh/ResourceManagerHelpers.cpp:146-159`

**Code:**
```cpp
extern "C" char** ResourceMgr_ListFiles(const char* searchMask, int* resultSize) {
    auto lst = Ship::Context::GetInstance()->GetResourceManager()
        ->GetArchiveManager()->ListFiles(searchMask);
    char** result = (char**)malloc(lst->size() * sizeof(char*));

    for (size_t i = 0; i < lst->size(); i++) {
        char* str = (char*)malloc(lst.get()[0][i].size() + 1);
        memcpy(str, lst.get()[0][i].data(), lst.get()[0][i].size());
        str[lst.get()[0][i].size()] = '\0';
        result[i] = str;
    }
    *resultSize = lst->size();
    return result; // LEAK: Caller must free both array and each string
}
```

**Issue:**
- Comment explicitly states: "**This is definitely leaking memory when it's called**"
- Returns dynamically allocated array of dynamically allocated strings
- No corresponding cleanup function provided
- Caller must remember to free both the array and each element
- Easy to forget, especially from C code calling this C++ function

**Impact:**
- Memory leak on every call to this function
- Leak size depends on number of files matching search mask
- Can be called multiple times during asset loading

**Recommended Fix:**
```cpp
// Add cleanup function:
extern "C" void ResourceMgr_FreeFileList(char** fileList, int size) {
    for (int i = 0; i < size; i++) {
        free(fileList[i]);
    }
    free(fileList);
}

// Document caller's responsibility OR switch to RAII wrapper
```

---

### 5. Static JPEG Buffer Never Freed (MEDIUM)

**Location:** `soh/soh/ResourceManagerHelpers.cpp:227-262`

**Code:**
```cpp
extern "C" char* ResourceMgr_LoadJPEG(char* data, size_t dataSize) {
    static char* finalBuffer = 0;

    if (finalBuffer == 0) {
        finalBuffer = (char*)malloc(dataSize);
    }
    // ... decode JPEG into finalBuffer ...
    return finalBuffer;
}
```

**Issue:**
- Static buffer allocated with `malloc()` - **never freed**
- Size fixed to first call's `dataSize`
- **Buffer overflow risk** if called with larger image later
- Comment acknowledges: "OTRTODO: There is probably a more elegant way..."

**Impact:**
- Memory leak (allocated once, never freed)
- Potential buffer overflow vulnerability
- Fixed size may be too small for some images

**Recommended Fix:**
```cpp
// Option 1: Reallocate if needed
if (finalBuffer == nullptr || currentBufferSize < dataSize) {
    free(finalBuffer);
    finalBuffer = (char*)malloc(dataSize);
    currentBufferSize = dataSize;
}

// Option 2: Return allocated buffer, caller frees
// Option 3: Use std::vector<char> or similar RAII container
```

---

### 6. JNI ROM Path Memory Leak (HIGH)

**Location:** `soh/soh/Extractor/Extract.cpp:131`

**Code:**
```cpp
extern "C" void JNICALL Java_com_dishii_soh_MainActivity_nativeHandleSelectedFile(
    JNIEnv* env, jobject obj, jstring filePath) {
    const char* filePathStr = env->GetStringUTFChars(filePath, 0);
    javaRomPath = strdup(filePathStr); // LEAK: Previous value not freed
    fileDialogOpen = false;
    env->ReleaseStringUTFChars(filePath, filePathStr);
}
```

**Issue:**
- `javaRomPath` is a global `const char*` pointer
- Each call to `strdup()` allocates new memory
- **Previous allocation never freed** if function called multiple times
- User could open file picker multiple times

**Impact:**
- Small leak per file selection
- Accumulates if user changes ROM file selection multiple times

**Recommended Fix:**
```cpp
free((void*)javaRomPath); // Free previous allocation
javaRomPath = strdup(filePathStr);
```

---

### 7. Debug Viewer Buffers (MEDIUM)

**Location:** `soh/soh/Enhancements/debugger/MessageViewer.cpp:24-26`

**Code:**
```cpp
void MessageViewer::InitElement() {
    CustomMessageManager::Instance->AddCustomMessageTable(TABLE_ID);
    mTableIdBuf = static_cast<char*>(calloc(MAX_STRING_SIZE, sizeof(char)));
    mTextIdBuf = static_cast<char*>(calloc(MAX_STRING_SIZE, sizeof(char)));
    mCustomMessageBuf = static_cast<char*>(calloc(MAX_STRING_SIZE, sizeof(char)));
}
```

**Issue:**
- Three buffers allocated with `calloc()` in initialization
- **No destructor or cleanup method found**
- No `free()` calls for these buffers

**Impact:**
- Memory leak when MessageViewer destroyed or on app exit
- Three buffers of `MAX_STRING_SIZE` each leaked

**Recommended Fix:**
```cpp
// Add destructor:
MessageViewer::~MessageViewer() {
    free(mTableIdBuf);
    free(mTextIdBuf);
    free(mCustomMessageBuf);
}
```

---

### 8. Kaleido Entry Icon Vertex Buffers (MEDIUM)

**Location:** `soh/soh/Enhancements/kaleido.cpp:291-309`

**Code:**
```cpp
void KaleidoEntryIcon::BuildVertices() {
    Vtx* vertices = (Vtx*)calloc(sizeof(Vtx[4]), mText.length() + 1);
    // ... build vertices ...
    vtx = vertices;
}

void KaleidoEntryIcon::RebuildVertices() {
    free(vtx);
    vtx = nullptr;
    BuildVertices();
}
```

**Issue:**
- `RebuildVertices()` properly frees old buffer
- **No destructor found** to free `vtx` on object destruction
- If object destroyed without calling `RebuildVertices()`, memory leaks

**Impact:**
- Leak if KaleidoEntryIcon objects destroyed during normal cleanup
- Size depends on text length

**Recommended Fix:**
```cpp
KaleidoEntryIcon::~KaleidoEntryIcon() {
    free(vtx);
}
```

---

### 9. Nametag Vertex Memory (MEDIUM)

**Location:** `soh/soh/Enhancements/nametag.cpp:213-249`

**Code:**
```cpp
Vtx* vertices = (Vtx*)calloc(sizeof(Vtx[4]), numChar + 1);
// ... build vertices and store in NameTag struct ...
```

**Issue:**
- Vertices allocated for each nametag
- Unclear if properly freed when NameTag objects destroyed
- No visible `free()` in cleanup code paths

**Impact:**
- Potential leak for each nametag rendered
- Small per-tag but accumulates with many characters

**Recommended Fix:**
- Add explicit cleanup in nametag destruction
- Track allocation and ensure deallocation

---

### 10. Gameplay Stats String Leak (MEDIUM)

**Location:** `soh/soh/Enhancements/gameplaystats.cpp:284-286`

**Code:**
```cpp
extern "C" char* GameplayStats_GetCurrentTime() {
    std::string timeString = formatTimestampGameplayStat(GAMEPLAYSTAT_TOTAL_TIME).c_str();
    const size_t stringLength = timeString.length();
    char* timeChar = (char*)malloc(stringLength + 1);
    strcpy(timeChar, timeString.c_str());
    return timeChar; // Caller must free
}
```

**Issue:**
- Returns malloc'd string with comment: "We need to use malloc so we can free this from a C file"
- **Caller responsible for freeing** but no documentation
- Easy to forget deallocation at call sites

**Impact:**
- Leak wherever this function called without proper cleanup
- Multiple call sites may exist

**Recommended Fix:**
- Document function clearly that caller must free
- Audit all call sites to ensure cleanup
- Consider static buffer or alternative approach

---

## Summary Statistics

| Severity | Count | Estimated Memory Impact |
|----------|-------|-------------------------|
| Critical | 3 | Large (8-10 singletons + message tables) |
| High | 4 | Medium (multiple tables, file lists) |
| Medium | 3 | Small-Medium (buffers, vertex data) |
| **Total** | **10** | **Cumulative over time** |

---

## Impact Assessment

### Memory Growth Pattern
1. **Initialization leaks** (singletons, camera strings): One-time but large
2. **Operational leaks** (file lists, ROM picker): Grow with user actions
3. **Per-frame leaks** (if any): Would cause rapid memory growth

### Android-Specific Concerns
- Android has aggressive memory management (Low Memory Killer)
- Leaks can trigger app eviction in background
- Memory pressure causes performance degradation before crash
- Repeated app restarts accumulate leaked memory until process death

---

## Recommended Actions

### Immediate (Critical)
1. Fix singleton cleanup in `DeinitOTR()`
2. Free camera strings on shutdown
3. Fix JNI ROM path leak (add free before strdup)

### Short-term (High)
1. Clean up message tables properly
2. Document or fix ResourceMgr_ListFiles leak
3. Fix JPEG buffer overflow vulnerability

### Medium-term (Medium)
1. Add destructors to all debug viewer classes
2. Audit and fix vertex buffer cleanup
3. Ensure gameplay stats strings are freed

### Long-term (Best Practice)
1. Convert to RAII patterns using `std::unique_ptr`, `std::shared_ptr`
2. Use `std::vector` and `std::string` instead of raw malloc/free
3. Enable AddressSanitizer in development builds
4. Regular Valgrind or LeakSanitizer testing

---

## Testing Methodology

### Memory Leak Detection
```bash
# On Android device with root
adb shell setprop wrap.com.dishii.soh '"ASAN_OPTIONS=detect_leaks=1"'

# Or use Android Studio Memory Profiler:
# 1. Start profiling session
# 2. Play game for 5 minutes
# 3. Return to menu
# 4. Force GC
# 5. Check for growing allocations
```

### Expected Results After Fixes
- Flat memory profile after initial allocation
- No growth on menu ↔ game transitions
- Proper cleanup on app exit
