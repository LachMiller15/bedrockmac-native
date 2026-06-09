# BedrockMac native — session 1 status (2026-05-26)

## TL;DR

We **broke through the pairip / Play Integrity wall** that has blocked every public attempt to run Bedrock 1.21.130+ and 1.26.x outside of a real Android device. Bedrock 1.26.30.32 now loads on the M2, initializes its rendering stack on ANGLE→Vulkan→MoltenVK→Metal, and starts up far enough to call `MinecraftGame::init`. We then hit a new (different) crash class — uncaught C++ exception from JNI callback code.

## What got built

- Project tree at [~/bedrockmac-native/](.)
- All upstream repos cloned via `mcpelauncher-manifest` umbrella + ChristopherHX's macOS build recipe.
- `mcpelauncher-client` builds clean from source as native arm64 Mach-O.
- `Frameworks/mvk-angle/` set up with `libEGL.dylib` (ANGLE), `libGLESv2.dylib`, `libMoltenVK.dylib`, and a `MoltenVK_icd.json` pointing at the local dylib.
- Vanilla Bedrock **1.26.30.32** pulled from Galaxy Tab S8+, splits merged into `gamedir/`.

## Patches landed (saved in [patches/](patches/))

1. **[`01-libc-shim-pthread-sigmask-and-div-family.patch`](patches/01-libc-shim-pthread-sigmask-and-div-family.patch)** — adds `pthread_sigmask`, `div`, `ldiv`, `lldiv`, `labs`, `llabs` to libc-shim symbol table. Bedrock 1.26 calls these at load time.

2. **[`02-linker_soinfo-pairip-skip.patch`](patches/02-linker_soinfo-pairip-skip.patch)** — *the big one*. Adds two pairip-mitigation paths to `mcpelauncher-linker`'s `soinfo::call_constructors`:
   - **Heuristic skip-all**: if a library has `libpairipcore.so` as a child (DT_NEEDED), it's pairip-hardened; NULL out all its init_array entries before they execute. Exception: `libminecraftpe.so` keeps its real constructors.
   - **Targeted skip**: `mcpelauncher_linker_skip_init_array_entry(basename, offset_from_load_bias)` hook for one-off cases the heuristic misses.
   - mprotects the init_array region to RW before writing, since GNU_RELRO can mark it read-only.

3. **[`03-mcpelauncher-client-pairip.patch`](patches/03-mcpelauncher-client-pairip.patch)** — extern declaration of the linker hook in main.cpp, plus commenting out the `vm.attachLibrary("libPlayFabMultiplayer.so", ...)` call in `jni_support.cpp` (its `JNI_OnLoad` is pairip-protected and crashes via NULL GOT).

## What now works

```
✅ Launcher binary builds clean as native arm64
✅ All Bedrock APK splits merged into a usable game directory
✅ libpairipcore.so loads (without crashing)
✅ libsqliteX.so loads
✅ libPlayFabMultiplayer.so loads with all its 13 static constructors skipped
✅ libmaesdk.so (Microsoft Auth SDK) loads with all 24 of its constructors skipped
✅ libHttpClient.Android.so loads
✅ libminecraftpe.so loads (real game constructors run)
✅ JNI VM initializes
✅ Window created
✅ FakeEGL queries process
✅ Bedrock chooses graphics backend: OpenGL ES 2 via ANGLE
✅ ANGLE picks Vulkan backend, MoltenVK reports the M2's hardware
✅ GL info logged: "ANGLE (Apple, Vulkan 1.1.334 (Apple M2 (0x1A030208)), MoltenVK-0.2.2209)"
✅ MinecraftGame::init && setSize entered
❌ Uncaught C++ exception during JNI bridge → std::terminate → SIGABRT
```

## Current blocker (Phase 2.5 → Phase 2 transition)

After all the pairip skipping the launcher logs nine `Missing native symbol` warnings for `Java_com_mojang_minecraftpe_MainActivity_*` (including `nativeRegisterThis`, `nativeInitializeWithApplicationContext`, `nativeInitializeXboxLive`, etc.) and `Java_com_mojang_minecraftpe_PlayIntegrity_nativePlayIntegrityComplete`. These are JNI methods Bedrock's Java code expects native implementations for. Bedrock 1.26 likely registers them via `RegisterNatives()` at runtime instead of `Java_*` exports — but our launcher's `JniSupport::registerNatives` uses a `dlsym(handle, "Java_...")` lookup that fails for these.

When Bedrock's Java initialization code calls one of these (via `MDispatch::CallMethod` in libjnivm), the unbound method throws → uncaught C++ exception → `std::terminate()`.

Crash function at `libminecraftpe.so+0x141221dc` is annotated as inside `Java_com_mojang_minecraftpe_FilePickerManager_nativeDirectoryPickResult@@Base+0x41debc` (huge offset — this is general C++ code, not specifically the file picker). The throw immediately follows a `bl __cxa_throw` with arg = 59.

## Paths forward (next session)

1. **Audit the missing native bindings.** Each `Missing native symbol` warning points to a JNI method the launcher needs to either:
   - Register a stub for via `JniSupport::registerNatives` symbol resolver, OR
   - Implement properly (e.g. `nativeInitializeWithApplicationContext` is critical).
   Look at `mcpelauncher-client/src/jni/jni_support.cpp:132` and `jni_descriptors.cpp` — the descriptors that already exist should be matched up with the missing symbols.

2. **Identify exactly which Java call throws.** Add logging to `MDispatch::CallMethod` in libjnivm or to `JniSupport::registerNatives`'s error path to find which specific method call triggers the abort.

3. **Check upstream's open PRs**. After our pairip work, our findings (pairip skip-all + JNI binding gaps) are reportable upstream. ChristopherHX likely cares.

4. **Side benefit: our pairip patches are upstreamable**. The heuristic skip is reasonable, generic, and unlocks every recent Bedrock release on every platform mcpelauncher targets.

## What's preserved

- Patches at [`patches/`](patches/) — apply against fresh checkouts to recreate this state.
- Working build at [`build/manifest/mcpelauncher-client/mcpelauncher-client`](build/manifest/mcpelauncher-client/mcpelauncher-client).
- Game dir at [`gamedir/`](gamedir/).
- ANGLE / MoltenVK frameworks at [`build/manifest/Frameworks/mvk-angle/`](build/manifest/Frameworks/mvk-angle/).
- All session logs in `/tmp/mcpe-*.log`.

To re-run from scratch:
```bash
cd ~/bedrockmac-native/build/manifest && ninja mcpelauncher-client
./mcpelauncher-client/mcpelauncher-client \
  --game-dir ~/bedrockmac-native/gamedir \
  --data-dir ~/bedrockmac-native/userdata/data \
  --cache-dir ~/bedrockmac-native/userdata/cache \
  --force-opengles
```
