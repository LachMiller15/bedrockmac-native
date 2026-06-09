# BedrockMac — Project Context

**Last updated:** 2026-05-29
**Status:** Tier 1 (AVD-in-a-Mac-shell) is the next phase to begin. Tier 3 (native fake Android, the actual goal) is planned and tractable. Three prior architecture attempts are documented as evidence and won't be re-attempted.

---

## 1. The goal

A **single double-clickable Mac `.app`** on Apple Silicon that, when launched, drops the user straight into **current Minecraft Bedrock**, looking and behaving exactly like a native Mac game:

- Dock icon, native menu bar, native `NSWindow` chrome
- No visible VM, terminal, Android UI, or Windows desktop
- Working **multiplayer + Realms** via Xbox Live sign-in
- **Current Bedrock version**, kept up to date as Mojang ships updates
- Performance competitive with native Mac games (target: 100+ fps on M2)
- Standard Mac UX: Cmd-Q quits cleanly, worlds persist, settings live in `~/Library/Application Support/BedrockMac/`

The user owns Bedrock on:
- Windows PC
- iOS (iPad)
- Android (Galaxy Tab S8+, currently running Bedrock **1.26.30.32**)
- Java Edition (PC)

Galaxy Tab is the source of truth for the Android APK we run.

The user has a free Apple ID (no paid Developer Program), so distribution path will use ad-hoc signing + right-click-Open Gatekeeper bypass initially, with the option to upgrade to a paid Developer ID later for notarization.

---

## 2. Architectures we tried (and what each taught us)

### Attempt A: Stripped Linux guest in Apple's `Virtualization.framework`

**Where:** [`~/BedrockMac/`](BedrockMac/) — full working artifacts preserved.

**What worked:**
- Built a 137 MB Alpine arm64 initramfs ([guest/build-rootfs.sh](BedrockMac/guest/build-rootfs.sh))
- Boots a Linux guest under Apple `VZVirtualMachine` cleanly in ~2 seconds ([spike/main.swift](BedrockMac/spike/main.swift))
- Reaches a BusyBox `#` userspace prompt
- Confirms Apple's framework + ad-hoc codesigning + the `com.apple.security.virtualization` entitlement all work fine

**What broke:**
- **Apple's `VZVirtioGraphicsDeviceConfiguration` exposes a framebuffer-only virtio-gpu — no 3D, no Vulkan, no GLES.** Kernel inside the guest reports `[drm] features: -virgl -context_init -resource_blob -host_visible`. Confirmed on macOS 26.3.1 / M2.
- Without 3D, Mesa falls back to software lavapipe → unplayable.

**What we learned:** Apple deliberately doesn't expose 3D to Linux guests. There's no API to flip. This path is permanently dead until Apple changes their framework.

**Detailed writeup:** [`BedrockMac/spike/RESULTS.md`](BedrockMac/spike/RESULTS.md)

### Attempt B: QEMU + `kosmickrisp` patched stack (3D virtio-gpu via virglrenderer + ANGLE + MoltenVK)

**Where:** Build artifacts in `/opt/homebrew/Cellar/qemu/1.0.27/` (installed via Homebrew tap `startergo/qemu-virgl-kosmickrisp`).

**What worked:**
- QEMU 10.2.50 from kosmickrisp tap installed cleanly after resigning the bottle dylibs ad-hoc (they were signed-but-tainted from the build server and macOS 26 kernel rejected them).
- Boots Linux guest under HVF with `-device virtio-gpu-gl-pci,venus=on,blob=on,hostmem=2G -display cocoa,gl=on`.
- Kernel reports `[drm] features: +virgl +edid +resource_blob +context_init` — full 3D path exposed.
- Host virglrenderer log: `GL strings: version='OpenGL 4.1 (Metal)' renderer='Apple M2' glsl='4.10'` — VirGL/OpenGL passthrough to Apple's Metal driver works end-to-end.
- 3 capsets exposed to the guest (VirGL, VirGL2, attempted Venus).

**What broke:**
- Venus (Vulkan-over-virtio-gpu) initialization fails: `failed to initialize venus renderer / virgl could not be initialized: -1`.
- Tried both KosmicKrisp ICD and MoltenVK ICD as the host Vulkan provider — same failure.
- No symbol-level debug output even with `VREND_DEBUG=all VN_DEBUG=init,result`.
- This is an active upstream WIP — the kosmickrisp tap maintainer is iterating on it; not yet ready.

**What we learned:**
- The OpenGL path WORKS. If Bedrock used OpenGL ES on Linux, we'd be in business.
- But it uses **Vulkan** in some paths, and Vulkan via Venus on macOS is bleeding-edge research.
- A QEMU-in-a-`.app` approach would also require ad-hoc resigning the entire QEMU bundle on install, which is messy.

**Detailed writeup:** [`BedrockMac/spike/RESULTS.md`](BedrockMac/spike/RESULTS.md) (continued)

### Attempt C: mcpelauncher native (run the Bedrock Android `.so` directly on macOS via a Bionic shim)

**Where:** [`~/bedrockmac-native/`](bedrockmac-native/) — full source + patches preserved.

**This was the deepest attempt, three sessions of intensive work, ~660 net lines of patches across 5 sub-repos.**

**What worked:**
- Built `mcpelauncher-client` from source as native arm64 ([`build/manifest/mcpelauncher-client/mcpelauncher-client`](bedrockmac-native/build/manifest/mcpelauncher-client/mcpelauncher-client))
- Pulled real vanilla **Bedrock 1.26.30.32** from the user's Galaxy Tab S8+ via ADB ([`gamedir/`](bedrockmac-native/gamedir/) — 1.3 GB merged from base + arm64-v8a split + assets + en + xhdpi splits)
- ANGLE + MoltenVK wired into [`build/manifest/Frameworks/mvk-angle/`](bedrockmac-native/build/manifest/Frameworks/mvk-angle/)
- **Broke through the pairip wall** that blocks upstream mcpelauncher (open issues #1640, #1679, #1686, #1729). Our solution: heuristic skip-all `init_array` for any library that has `libpairipcore.so` as DT_NEEDED. Upstream has no working fix.
- Built a **Linux→macOS syscall emulator** that catches `SIGSYS` and dispatches Bedrock's direct Linux syscalls (`sigaltstack`, `getrandom`, `gettid`, `getpid`, `prctl`, `tkill`, `tgkill`, `set_tid_address`) to macOS equivalents. Reads syscall number from `x8`, args from `x0..x5`, writes return to `x0`, advances PC past `svc`.
- Built a **proper Apple Silicon W^X code-patcher** using `mach_vm_protect(VM_PROT_COPY)` (since plain `mprotect` is refused on hardened pages).
- Patched `_ZSt9terminatev` in libc++_shared.so at runtime to install a diagnostic dumper.
- Switched gamewindow backend from GLFW (the macOS default, which crashed in `getFullscreenModes`) to SDL3 with required macOS frameworks (IOKit, Metal, GameController, CoreHaptics, etc.).
- Reached: `Loaded Minecraft library → JNI init → JNI_OnLoad → nativeRegisterThis → GameActivity_onCreate → android_main starting → AppPlatform::setStorageDirectory → Graphics context gained → MinecraftGame::init && MinecraftGame::setSize! → GL Vendor: Apple / Renderer: Apple M2 / Version: 2.1 Metal-90.5`

**What broke:**
- After `MinecraftGame::init`, Bedrock's **Rendering Pool(0) thread** enters a coroutine state machine that calls `std::terminate()` directly (NOT via uncaught exception — confirmed via `__cxa_current_exception_type()` returning null in our terminate hook).
- The crash chain in libminecraftpe is **a 28 KB-wide cluster of frames (+0x14190000 to +0x141AB000)** inside a single C++ template-instantiated class, with the outermost frame at +0x140754D8 right after a virtual method call (`vtable[6]` on object at `[x20, #96]`).
- The virtual call's target is **stripped** — no DWARF, no symbols, only nearest-JNI-export approximations from `addr2line` (which point to misleading symbols like `Java_com_mojang_minecraftpe_FilePickerManager_nativeDirectoryPickResult` that aren't the actual function).
- Strong inference: Bedrock's RenderDragon coroutine `await`s an async service (one of: PlayFab/MAESDK state we zeroed out, an ANGLE feature ANGLE doesn't expose on macOS, an asset-streaming service path), the await sees an unexpected state, the state machine hits an "impossible" branch that explicitly calls `std::terminate()`.

**What we learned:**
- Modern Bedrock is **structurally hard to fake** because it integrates tightly with services we have to emulate from outside, and we have no way to verify our emulation matches what real Android provides.
- The mcpelauncher project's recent stagnation is for this same reason — upstream has the same wall.
- **The fix would be obvious if we could observe Bedrock running on real Android.** We can't from outside.

**Detailed writeups:** [`SESSION-2-STATUS.md`](bedrockmac-native/SESSION-2-STATUS.md), [`SESSION-3-STATUS.md`](bedrockmac-native/SESSION-3-STATUS.md), [`SESSION-3-LLDB-FINDINGS.md`](bedrockmac-native/SESSION-3-LLDB-FINDINGS.md)

### Attempt D: Find a 1.19.73 APK (the upstream-confirmed last-working version) for diff-debugging

**What we tried:** APKMirror, apksum, mcpe-planet, mcpedl, mcpecube, archive.org, GitHub archive repos, workupload, uptodown.

**What we learned:** Public APK mirrors almost universally host **only the armeabi-v7a (32-bit)** variant of older Bedrock 1.19.x — Apple Silicon cannot execute 32-bit ARM at all. The user got 32-bit APKs twice (1.19.73 from apksum, 1.19.80 from somewhere else). No public mirror reliably hosts arm64-v8a 1.19.x.

**Path that would have worked:** Sideload Aurora Store on the tab, request Bedrock version history from Google Play, install 1.19.83 arm64 via Aurora, ADB pull. ~30 min of user time. **Not pursued** — user opted to stop chasing 1.19 entirely.

---

## 3. Filesystem map — where everything lives

### `/Users/millerlachl15gmail.com/BedrockMac/` — Attempt A + B (VM paths) preserved as evidence

```
BedrockMac/
├── README.md                            project overview for VM attempts
├── spike/
│   ├── main.swift                       Swift VZVirtualMachine launcher
│   ├── build.sh                         compile + ad-hoc-sign with virtualization entitlement
│   ├── spike.entitlements               com.apple.security.virtualization + hypervisor
│   ├── qemu-boot.sh                     QEMU+kosmickrisp launcher script
│   ├── RESULTS.md                       full writeup of both VM attempts
│   └── spike                            compiled signed binary (builds with build.sh)
├── guest/
│   ├── build-rootfs.sh                  Docker-based Alpine arm64 rootfs builder
│   ├── init                             guest PID 1 — probes virtio-gpu, runs vulkaninfo
│   └── rootfs/                          (built artifact) Alpine + mesa + venus ICD
└── downloads/                           kernel + initramfs + ubuntu-vmlinux artifacts
```

### `/Users/millerlachl15gmail.com/bedrockmac-native/` — Attempt C (mcpelauncher) and the active project root

```
bedrockmac-native/
├── PROJECT-CONTEXT.md                   ← this file
├── SESSION-2-STATUS.md                  session 2 (post-pairip breakthrough) detailed status
├── SESSION-3-STATUS.md                  session 3 (lldb, SDL3 switch) detailed status
├── SESSION-3-LLDB-FINDINGS.md           the exact crash diagnosis from lldb
│
├── upstream/                            cloned source trees, modified
│   ├── mcpelauncher-manifest/           upstream mcpelauncher umbrella (~30 sub-repos as submodules)
│   │   ├── libc-shim/                   our Bionic libc emulation, patched
│   │   ├── mcpelauncher-linker/         our Android ELF linker, patched
│   │   ├── mcpelauncher-client/         the actual launcher binary source, patched
│   │   ├── mcpelauncher-core/           runtime + minecraft glue, patched
│   │   ├── game-window/                 GLFW/SDL3 backend, patched
│   │   ├── mcpelauncher-mac-bin/        Mac-side Bionic stubs (libc.so, liblog.so, etc.)
│   │   ├── libjnivm/                    JNI runtime implementation
│   │   ├── osx-elf-header/              Mach-O glue for loading ELF
│   │   └── ... (~20 more submodules)
│   └── osx-packaging-scripts/           ChristopherHX's official mcpelauncher Mac build recipe
│
├── build/                               build outputs
│   └── manifest/
│       ├── mcpelauncher-client/
│       │   └── mcpelauncher-client      ← THE LAUNCHER BINARY (arm64 Mach-O)
│       ├── Frameworks/
│       │   └── mvk-angle/               ANGLE + MoltenVK for graphics
│       │       ├── libEGL.dylib
│       │       ├── libGLESv2.dylib
│       │       ├── libMoltenVK.dylib
│       │       └── MoltenVK_icd.json
│       └── (~3 GB of CMake build artifacts)
│
├── gamedir/                             ← MERGED BEDROCK 1.26.30.32 (from Galaxy Tab ADB pull)
│   ├── lib/arm64-v8a/
│   │   ├── libminecraftpe.so            375 MB — the game binary
│   │   ├── libpairipcore.so             Play Integrity protection
│   │   ├── libPlayFabMultiplayer.so     Microsoft Xbox multiplayer SDK
│   │   ├── libmaesdk.so                 Microsoft Authentication SDK
│   │   ├── libfmod.so                   audio
│   │   └── libc++_shared.so + others
│   ├── assets/                          game assets (textures, sounds, JSON configs)
│   ├── res/                             Android resources
│   └── classes.dex                      Java/Kotlin bytecode (we don't run this)
│
├── apks/
│   ├── bedrock-1.19.73.apk              the bad 32-bit-only one user grabbed first
│   └── galaxy-tab-pull/                 the source-of-truth 1.26.30.32 splits
│       ├── base.apk                     23 MB
│       ├── split_config.arm64_v8a.apk   113 MB — native code
│       ├── split_config.en.apk          60 KB
│       ├── split_config.xhdpi.apk       113 KB
│       └── split_install_pack.apk       866 MB — game assets
│
├── userdata/                            user data + cache dirs the launcher writes to
│   ├── data/                            settings, worlds, screenshots
│   └── cache/                           runtime cache
│
├── deps/                                build dependencies for Attempt B
│   ├── virglrenderer/                   built virgl with venus
│   ├── qemu/                            built QEMU from source (unused, kosmickrisp tap is what's installed)
│   ├── install/                         local install prefix
│   ├── depot_tools/                     Chromium build tools (fetched, never used)
│   └── angle/                           Chromium ANGLE source (fetched, partial build only)
│
└── patches/                             ← TRACKED PATCH DIFFS (the actual work product)
    ├── 01-libc-shim.patch                       28 lines — Bionic libc additions
    ├── 02-linker-pairip-skip-init-array.patch  ~362 lines — soinfo pairip mitigation
    ├── 03-client-syscall-breakpad-integrity.patch ~148 lines — main.cpp wiring
    ├── 04-core-syscall-codepatch-terminate.patch ~102 lines — syscall emu + code patcher + terminate hook
    └── 05-game-window-sdl3-frameworks.patch     22 lines — SDL3 Mac framework linkage
```

### System-wide things we installed

Listed for awareness of what's on disk that other steps might depend on:

- **Homebrew formulas:** `cmake`, `ninja`, `meson`, `pkg-config`, `libepoxy`, `sdl2` (and sdl2_image), `vulkan-loader`, `vulkan-headers`, `molten-vk`, `glslang`, `spirv-tools`, `libpng`, `openssl@3`, `colima`, `docker`, `android-platform-tools`, `binutils`
- **Homebrew taps (third-party, user-authorized):** `startergo/qemu-virgl-kosmickrisp`, `startergo/virglrenderer`, `startergo/libepoxy`, `startergo/angle`, `startergo/gn`
- **`colima` VM** — small arm64 Linux VM used as a container builder for the Alpine rootfs work. ~3 GB on disk.
- **Python `pip` packages (user-level):** `pyyaml`, `distlib` (for the QEMU and virglrenderer builds)

---

## 4. Patches catalogue — what each one does

These are the real engineering output of the three sessions. Listed here so future-you knows what each does without re-reading the diffs.

### [`01-libc-shim.patch`](bedrockmac-native/patches/01-libc-shim.patch) — 28 lines

Adds five missing Bionic libc symbols to `libc-shim`:

- `pthread_sigmask` (Bedrock 1.26 uses it during thread setup; was missing)
- `div`, `ldiv`, `lldiv` (C stdlib int division returning struct)
- `labs`, `llabs` (C stdlib abs)

Pattern: add `{"symbol_name", function_pointer}` entries to the `add_pthread_shimmed_symbols` and `add_stdlib_shimmed_symbols` lists. The shim table is what the Android linker uses to resolve libc references when loading `.so` files.

### [`02-linker-pairip-skip-init-array.patch`](bedrockmac-native/patches/02-linker-pairip-skip-init-array.patch) — ~362 lines

The big one. Patches `mcpelauncher-linker/bionic/linker/linker_soinfo.cpp` `soinfo::call_constructors()` to:

1. Walk the soinfo's `get_children()` list looking for `libpairipcore.so` as a DT_NEEDED
2. If found AND this isn't libminecraftpe.so itself: mark this library as pairip-hardened
3. Before running `init_array`: `mprotect` the init_array page to RW, NULL out every entry, restore to RO
4. The existing call_function already skips nullptr entries

Also exposes `mcpelauncher_linker_skip_init_array_entry(lib_basename, offset_from_load_bias)` as an extern "C" function for targeted per-(library, offset) skips registered from `mcpelauncher-client`.

Why it works: pairip protects libraries by leaving certain GOT slots NULL in the on-disk binary, expecting libpairipcore to fill them at runtime after verifying the environment. Outside a real Android process the verification fails, slots stay NULL, and the first call through one (in a static constructor) crashes. We skip the constructors entirely, accepting that some global C++ state is uninitialized.

**Known cost:** the skipped state means some downstream Bedrock code crashes when accessing the uninitialized globals (the Tier 3 plan will fix this properly via real GOT slot stubbing).

### [`03-client-syscall-breakpad-integrity.patch`](bedrockmac-native/patches/03-client-syscall-breakpad-integrity.patch) — ~148 lines

Three things in `mcpelauncher-client/src/main.cpp`:

1. Adds `install_syscall_emulator()` call early in main() — installs the SIGSYS handler (defined in 04 below)
2. Adds `BreakpadDefang` block: looks up `_ZN15google_breakpad16ExceptionHandlerC1...` and `...C2...` in libminecraftpe, uses `bedrockmac_patch_code` to overwrite their first instruction with `ret` (`0xd65f03c0` in arm64). Prevents Bedrock's bundled Google Breakpad crash reporter from trying to set up Linux-specific signal handlers that crash our process.
3. Modifies `MainActivity::startPlayIntegrityCheck()` in `jni/main_activity.cpp` to call `nativeSetIntegrityToken` with a UUID stub (reaches furthest of three tested approaches: token vs error-message vs no-reply).

### [`04-core-syscall-codepatch-terminate.patch`](bedrockmac-native/patches/04-core-syscall-codepatch-terminate.patch) — ~102 lines

Adds two new files to `mcpelauncher-core/src/`:

- **`syscall_emulator.cpp`** — SA_SIGINFO handler for SIGSYS. Reads ucontext's `__ss.__x[8]` (Linux syscall number) and `__ss.__x[0..5]` (args). Dispatches:
  - 132 `sigaltstack` → macOS `sigaltstack()` with stack_t layout translation (Linux's `{ss_sp, ss_flags, padding, ss_size}` vs macOS's `{ss_sp, ss_size, ss_flags}`)
  - 167 `prctl` → returns 0 (we ignore process-control ops)
  - 172 `getpid` → macOS `getpid()`
  - 178 `gettid` → `pthread_mach_thread_np(pthread_self())`
  - 130/131 `tkill`/`tgkill` → no-op (Bedrock's breakpad uses these to signal its own dumper thread on crash, we don't want that anyway)
  - 278 `getrandom` → `SecRandomCopyBytes` (links `Security.framework`)
  - 96 `set_tid_address` → returns thread id stub
  - default → log "unhandled Linux syscall N" and return -ENOSYS

  Critically: includes a sanity check rejecting pointers below 0x10000 (Bedrock has been seen passing small integers like 0x4e as stack_t pointers — likely register pun, definitely not a valid pointer; we return -EFAULT rather than SIGSEGV inside our own handler).

- **`code_patch.cpp`** — exposes `bedrockmac_patch_code(addr, bytes, size)`. Uses `mach_vm_protect` with `VM_PROT_COPY | VM_PROT_READ | VM_PROT_WRITE` to get a copy-on-write writable version of an executable page (since plain `mprotect` refuses to add PROT_WRITE on Apple Silicon's hardened code pages). Writes, restores to RX, calls `sys_icache_invalidate`.

Also modifies `minecraft_utils.cpp::loadMinecraftLib` to patch `_ZSt9terminatev` (std::terminate) in libc++_shared.so at runtime with a small arm64 trampoline (`ldr x16, [pc, #8]; br x16; <8-byte target>`) jumping to our dumper. The dumper calls `__cxa_current_exception_type()` (which returns NULL for direct terminates, allowing us to confirm Bedrock's crash isn't via uncaught throw) and walks the frame pointer chain printing `lr` values for the caller stack.

### [`05-game-window-sdl3-frameworks.patch`](bedrockmac-native/patches/05-game-window-sdl3-frameworks.patch) — 22 lines

Adds macOS frameworks needed by SDL3's Cocoa backend to `game-window/CMakeLists.txt` when `GAMEWINDOW_SYSTEM=SDL3`: IOKit, Metal, GameController, CoreHaptics, UniformTypeIdentifiers, QuartzCore, ForceFeedback, CoreBluetooth.

Also implicit: build switched from `GLFW` (the macOS default in BuildSettings.cmake) to `SDL3` via `cmake . -DGAMEWINDOW_SYSTEM=SDL3` — this fixes a `GLFWGameWindow::getFullscreenModes` crash that happens because GLFW on macOS-via-EGL doesn't enumerate monitors correctly.

---

## 5. Technical knowledge bank — things we now know about Bedrock 1.26 internals

This is the hard-won knowledge that the Tier 3 fake-Android plan rests on. Every item below was discovered by us during the three mcpelauncher sessions.

### Library load order (from logs)

In order:
1. `libm.dylib` (host), `libz.dylib` (host)
2. `libc.so` (our shim from `mcpelauncher-mac-bin/lib/arm64-v8a/`)
3. `liblog.so` (our shim)
4. `libfmod.dylib` (host native version)
5. `libjnivmsupport.so` (our shim — JNI runtime)
6. `libc++_shared.so` (Bedrock's own, from APK)
7. `libpairipcore.so` (Bedrock's, from APK — Play Integrity)
8. `libsqliteX.so` (our shim — SQLite hooks for telemetry)
9. `libPlayFabMultiplayer.so` (Bedrock's — Xbox multiplayer SDK) — pairip-hardened
10. `libHttpClient.Android.so` (Bedrock's — Microsoft HTTP client) — pairip-hardened
11. `libmaesdk.so` (Bedrock's — Microsoft Authentication SDK) — pairip-hardened
12. `libminecraftpe.so` (Bedrock's — the game)

### Pairip protection internals

Bedrock libraries that have `libpairipcore.so` as `DT_NEEDED` are pairip-hardened. Their behavior:

- Build time: scrambles certain functions, replaces calls to them with calls through GOT slots, leaves those GOT slots **null** in the on-disk binary
- Runtime: Android app's `Application` class loads libpairipcore.so first. pairipcore verifies the process (signed APK installed by Google Play, no debugger, no LD_PRELOAD, valid SELinux context, etc.), then patches the GOT slots with addresses of decoded copies of the scrambled functions
- In our environment the verification fails → step 3 never runs → GOT slots stay null → first call through one crashes

PlayFab/MAESDK have **multiple** pairip-protected functions across their init_array entries. The Tier 3 plan's "AVD oracle" approach lets us observe what addresses pairip actually writes into each slot in a working environment, then dump those values into our fake.

### Syscalls Bedrock makes directly (bypassing libc)

Confirmed seen: `sigaltstack` (multiple sites in libminecraftpe — used by bundled google_breakpad to set up alt stack for crash handlers), and Bedrock 1.26's code makes others we caught generically.

### JNI bindings Bedrock expects to find but our launcher doesn't register

Seen in logs as `Missing native symbol: ...`:

- `Java_com_mojang_minecraftpe_MainActivity_nativeRegisterThis`
- `Java_com_mojang_minecraftpe_MainActivity_nativeInitializeWithApplicationContext`
- `Java_com_mojang_minecraftpe_MainActivity_nativeUnregisterThis`
- `Java_com_mojang_minecraftpe_MainActivity_nativeCaretPosition`
- `Java_com_mojang_minecraftpe_MainActivity_nativeInitializeXboxLive`
- `Java_com_mojang_minecraftpe_MainActivity_nativeinitializeLibHttpClient` (note the lowercase 'i')
- `Java_com_mojang_minecraftpe_MainActivity_nativeInitializeLibHttpClient`
- `Java_com_microsoft_xal_browser_WebView_urlOperationSucceeded`
- `Java_com_mojang_minecraftpe_PlayIntegrity_nativePlayIntegrityComplete`

These come from `libPlayFabMultiplayer.so`'s `JNI_OnLoad` and similar pairip-protected paths we've skipped. They didn't block the current init but will matter for Xbox Live / Realms.

### Android NDK functions called as stubs

Seen in logs as `Android stub X called`:
- `AConfiguration_new`, `AConfiguration_fromAssetManager`, `AConfiguration_getLanguage`, `AConfiguration_getCountry`
- `ANativeWindow_setBuffersGeometry`

These are NDK API surfaces. Currently our launcher logs a warning and returns nothing.

### Activity lifecycle Bedrock walks

Logged sequence:
- `Entering JNI_OnLoad`
- `JNI_OnLoad completed`
- `Invoking nativeRegisterThis`
- `Invoking GameActivity_onCreate`
- `Executing main thread`
- `android_main starting. internalDataPath is '/internal', externalDataPath is '/external'`
- `Invoking start activity callbacks`
- `setCachedDeviceId(<uuid>)`
- `Breakpad config: directory is: /crash, sessionid is: <uuid>`
- `AppPlatform_android::setStorageDirectory ... 'userdata/data/'`
- `[Graphics] The graphics context was gained` (×2)
- `MinecraftGame::init && MinecraftGame::setSize!`
- (then crashes)

### Graphics requirements

Bedrock 1.26+ specifically checks `MinecraftVersion::isAtLeast(1, 26, 10, 0)` and if true, requires `<appdir>/../Frameworks/mvk-angle/libEGL.dylib` + `MoltenVK_icd.json`. Sets `ANGLE_DEFAULT_PLATFORM=vulkan` and `VK_ICD_FILENAMES`. Forces graphics_mode to 0 or 1 (Vibrant Visuals = 2 is unsupported).

Bedrock prefers GLES 3.x. We're currently delivering only OpenGL 2.1 / GLES 2.0 because SDL3's Cocoa backend creates a CGL context (not an ANGLE-EGL one). Fixing this requires routing SDL3 to ANGLE's libEGL or replacing SDL3's GL backend entirely.

### The crash location (the unsolved blocker)

- **Thread:** `Rendering Pool(0)` (named pthread, not main)
- **Crash type:** explicit `std::terminate()` call, NOT an uncaught exception (verified — `__cxa_current_exception_type()` returns NULL)
- **Outermost libminecraftpe frame:** +0x140754D8
- **Disasm context:** virtual method call (`ldr x8, [x0]; ldr x8, [x8, #48]; blr x8`) — `vtable[6]` on object at offset 96 of `[x20]`
- **Inner frames:** 28 KB-wide cluster +0x14122–0x141ABXXX (coroutine state machine resumption cascade)
- **Other threads at crash:** all blocked in `pthread_cond_wait` (main thread, Streaming Pool 0-3, IO Thread, REST Thread, LevelDB threads, Gameface Layout) — they're waiting for the render pool's result
- **Function structural pattern:** state machine setting `[x22, #352]` to 1, then 2, then ... (typical coroutine state field). Function ends with `__stack_chk_fail@plt` in the error landing pad.

### What we tested that did NOT fix the crash

- GOT-slot stubbing variant (vs init-array skipping) for pairip libs
- Play Integrity stub: error-message path vs token path vs no-reply
- `SDL_VIDEO_FORCE_EGL=1` + `DYLD_LIBRARY_PATH=…/mvk-angle/`
- `enable_imgui=false` (actually crashed earlier)
- ImGui code path hardening
- Various syscall emulator tweaks
- `--force-opengles` vs default (gl-core) mode
- Setting `std::set_terminate` from our main (Bedrock re-registers)

The crash is fully deterministic, in a fixed code location, and unrelated to the things we've tried changing. It needs real Android observation to solve.

---

## 6. The path forward — Tier 1, Tier 2, Tier 3

This is the plan. Three phases over ~6 months part-time, each delivering a working product on its own.

### Tier 1: AVD-in-a-Mac-shell (weeks 1-3)

**Architecture:**

```
┌──────────────────────────────────────────────────────────────┐
│  BedrockMac.app  (native macOS, SwiftUI)                     │
│  ├── Dock icon, native NSWindow, native menu bar             │
│  ├── First-run wizard: Google sign-in → Bedrock from Play   │
│  ├── First-run wizard: Microsoft sign-in for Xbox Live      │
│  ├── Native window hosts emulator's GPU output via IOSurface │
│  └── Quit → suspend emulator state (fast resume)             │
│                                                              │
│              ▲ embeds / hosts ▼                              │
│                                                              │
│  Google Android Emulator (qemu-system + gfxstream)           │
│  ├── Apple Hypervisor.framework backend (native ARM speed)   │
│  ├── gfxstream: guest GLES/Vulkan → host Metal               │
│  └── Pre-configured Pixel-like ARM Android system image      │
│                                                              │
│              ▲ runs inside ▼                                 │
│                                                              │
│  Custom minimal Android launcher (10-line Java APK we write) │
│  └── On boot: startActivity(Bedrock); finish self            │
│                                                              │
│              ▲ launches ▼                                    │
│                                                              │
│  Real Bedrock Android APK from Google Play Store             │
│  └── Auto-updates whenever Mojang ships a new version        │
└──────────────────────────────────────────────────────────────┘
```

**Why this works where our prior attempts didn't:**

- Bedrock thinks it's on Android because it **is** on Android. No lies to maintain.
- pairipcore actually verifies its environment successfully (real Google Play Services present) → GOT slots fill in normally → no pairip wall
- All the async services Bedrock awaits get real responses from real Play Services → no coroutine terminate
- Google already solved the 3D-acceleration-to-guest problem via gfxstream → Metal
- Microsoft Xbox Live auth works through Android Custom Tabs (the Bedrock standard sign-in flow)

**Concrete components:**

1. **Pre-configured AVD image (~3-4 GB):**
   - Base: Google's "Google Play" system image for arm64 (Android API 33+)
   - Pre-installed: nothing extra (clean image; first-run downloads Bedrock from Play)
   - Configuration: kiosk launcher set as system launcher via `pm` commands during provisioning
   - Lives at `~/Library/Application Support/BedrockMac/avd/`

2. **Custom Android kiosk launcher APK (~50 lines of Java):**
   - Single activity with `LAUNCHER` + `HOME` intent filters
   - On `onResume()`: `startActivity(getPackageManager().getLaunchIntentForPackage("com.mojang.minecraftpe"))`
   - `finish()` self so Bedrock is the only visible app
   - Disable Android's nav bar / status bar via `setSystemUiVisibility` immersive flags
   - Built once, side-loaded during first-run provisioning

3. **SwiftUI Mac shell:**
   - `App.swift` — lifecycle
   - `EmulatorHost.swift` — wraps the Google emulator's gRPC streaming interface to receive frames as `IOSurface` objects
   - `EmulatorWindow.swift` — `NSWindow` hosting a Metal-backed `NSView` that displays the streamed surface
   - `Provisioning.swift` — first-run flow: download emulator binary (if not bundled), create AVD from template, sideload kiosk launcher, prompt Google sign-in via webview, install Bedrock from Play
   - `Settings.swift` — preferences pane (render distance override, fullscreen, controller mapping, mouse capture toggle)
   - Native menu bar with Quit, Open Saves Folder (links to where the emulator stores Bedrock world data), Preferences, About

4. **Sign-in flows:**
   - Google: WKWebView for the OAuth flow, hands the result to the emulator via `adb shell` setting the relevant accounts
   - Microsoft (Xbox Live): Bedrock's own in-game webview, just works because it's the real Android Bedrock

**Cmd-Q behavior:**

- SwiftUI shell catches the app-termination event
- Sends `emulator -shutdown` or equivalent to save the Android state to disk
- Next launch: `emulator -no-boot-anim -no-snapshot-save -snapshot-load` resumes in ~2 seconds

**Performance target:**

- Cold first launch (post-provisioning): ~12 sec to Bedrock window
- Resume from suspend: ~2 sec to Bedrock window
- FPS in moderate world: 30-50 raw, 50-75 after the optimizations below
- RAM at idle: ~2 GB
- Disk: ~80 MB `.app` + ~4 GB OS image + ~3 GB Bedrock + worlds

**Engineering effort: ~3 weeks**

### Tier 2: Instrumentation harness (weeks 4-5, runs in parallel with Tier 1 use)

Goal: while Tier 1 is working (and you're playing on it), record everything Bedrock does on real Android, building the spec for Tier 3.

**Tools installed inside the AVD:**

1. **`frida-server`** — hook every JNI registration and call
2. **`strace -ff -ttt`** — log every syscall Bedrock issues
3. **`atrace`/`perfetto`** — Android framework call traces
4. **`simpleperf`** — CPU profiling, top hot paths
5. **GPU inspector** (Google's tool) — log every GLES draw call
6. **`lldb-server`** — single-step debugging inside Bedrock with full register access

**Scripts to write:**

- `record-bedrock-init.sh` — launches Bedrock cold and captures all of the above into timestamped trace files
- `compare-traces.py` — given two trace files (AVD-reference vs our-fake's stdout), highlight the first divergence
- `dump-pairip-got.py` — at runtime, dump every libPlayFabMultiplayer / libmaesdk / libminecraftpe GOT slot value after pairip injection. These become the values we hardcode in our fake.
- `single-step-coroutine.py` — frida script that breakpoints at +0x140754D8 in the AVD, single-steps the virtual call, dumps register state at each step, identifies the called function, follows it until either it returns or terminates

**Key data we capture:**

- **JNI registrations:** the exact `name → C function offset` pairs that real libPlayFabMultiplayer registers via `JNI_OnLoad`
- **Pairip GOT injections:** real values pairipcore writes into the GOT after verification
- **Service responses:** what real Google Play Services returns to Bedrock's queries (Account State, Play Integrity tokens, Marketplace catalog, etc.)
- **The coroutine await:** exact target function of the +0x140754D8 virtual call, and what it returns
- **Activity lifecycle ordering:** the exact sequence and timing of `onCreate`/`onStart`/`onResume`/`onWindowFocusChanged` that Bedrock expects
- **NDK calls:** every Android NDK function Bedrock invokes (AAssetManager, ANativeWindow, ALooper, AInputQueue, etc.) and the arguments

This is the **answer key** for Tier 3.

**Engineering effort: ~2 weeks, while Tier 1 is in use.**

### Tier 3: Fake Android — the actual destination (weeks 6-22)

**Goal:** replace the AVD entirely with a native Mac process that emulates exactly enough Android to run Bedrock. The `.app` becomes ~150 MB on disk, boots in ~1 second, runs at 130-160 fps.

**Architecture:**

```
┌──────────────────────────────────────────────────────────────┐
│  BedrockMac.app  (final form)                                │
│                                                              │
│  Fake Android shim (native macOS, single process)            │
│  ├── Bionic libc shim (~70% done — patches/01 in place)     │
│  ├── Android linker for ELF loading (~90% done)              │
│  ├── Syscall emulator (done — patch 04)                      │
│  ├── JNI runtime (libjnivm — ~80% done)                      │
│  ├── ELF→Mach-O cross-loader for Bedrock's .so files (done)  │
│  ├── Android NDK service implementations (TODO from traces):│
│  │   ├── AssetManager — file IO from extracted APK assets    │
│  │   ├── NativeWindow — Metal-backed surface, sized for app  │
│  │   ├── Looper — message queue with macOS dispatch backend  │
│  │   ├── Configuration — locale/density/etc.                 │
│  │   ├── AAudio/AudioTrack — Core Audio backend              │
│  │   └── Sensor — stubs (Bedrock doesn't really use sensors) │
│  ├── Activity lifecycle (TODO from traces):                  │
│  │   ├── Walk the exact onCreate/onResume sequence           │
│  │   └── Provide Application/Context Java objects (jnivm)    │
│  ├── Microsoft SDK shims (TODO from traces):                 │
│  │   ├── libmaesdk: Xbox Live auth via WKWebView Mac-side    │
│  │   ├── libPlayFabMultiplayer: relay to PlayFab REST API    │
│  │   ├── libHttpClient.Android.so: native HTTP via NSURLSession│
│  │   └── pairip mitigation: hardcode the GOT values we       │
│  │       observed in AVD                                     │
│  ├── ANGLE for GLES → Metal (built into the .app, not bundled│
│  │   from system) with custom integration that doesn't go    │
│  │   through SurfaceFlinger                                  │
│  └── Bedrock binary loaded once, kept resident               │
│                                                              │
│  Native NSWindow displays Bedrock's GLES output directly via │
│  shared IOSurface — no compositor pass, no copy              │
└──────────────────────────────────────────────────────────────┘
```

**The key insight:** for every service we need to fake, we have an AVD recording of what real Android returns. So we're not guessing — we're transcribing.

**Phased breakdown of Tier 3:**

**Tier 3a (weeks 6-9): Re-attempt the mcpelauncher path with the trace as a spec**

- Load Bedrock with the existing patches (1-5)
- Diff our launcher's behavior against AVD trace
- At every divergence, fix the fake to match
- Specifically: the pairip GOT injection should now write real observed values, not skip-init-array
- The coroutine crash at +0x140754D8 should now be diagnosable because we know what real Android returned

**Tier 3b (weeks 10-14): Implement the Microsoft SDK shims**

For Xbox Live auth (libmaesdk), the real flow is:
1. Bedrock calls into libmaesdk
2. libmaesdk uses Android's WebView for OAuth
3. User signs into Microsoft account
4. libmaesdk receives token, validates, hands to Bedrock

Our Mac shim version:
1. Bedrock calls into our libmaesdk stub
2. Stub presents a native `WKWebView` window for OAuth
3. We complete the same MSA OAuth flow Microsoft documents
4. Hand the token back to Bedrock in the same format libmaesdk would

For multiplayer (libPlayFabMultiplayer):
1. Bedrock calls libPlayFabMultiplayer for matchmaking, lobbies, etc.
2. libPlayFabMultiplayer talks to PlayFab REST API (HTTPS to playfab.com)
3. Implement the same API surface as a thin shim that uses NSURLSession

**Tier 3c (weeks 15-18): GLES → Metal pipeline**

- Ship ANGLE as part of the app bundle (~10 MB)
- Bedrock's libGLESv2 calls land in ANGLE's libGLESv2.dylib
- ANGLE translates to Metal
- Bedrock's surface is an IOSurface backing an MTLTexture that the Mac NSView samples directly
- No SurfaceFlinger, no Android compositor, no copy

**Tier 3d (weeks 19-22): Polish + performance**

- Cold-start optimization (Bedrock takes ~4 sec on real Android, we should match)
- Frame timing via CADisplayLink for buttery smoothness
- Suspend-to-snapshot for instant resume
- Crash reporter (so we see when things break in the wild)
- Code-signing + DMG packaging

**Engineering effort total Tier 3: ~16 weeks = 4 months part-time.**

### Total timeline

| Week | Phase | Output |
|---|---|---|
| 1-3 | Tier 1 | Shippable AVD-in-shell `.app`, you're playing Bedrock |
| 4-5 | Tier 2 | All AVD traces recorded, spec for Tier 3 written |
| 6-9 | Tier 3a | Native fake Android passes the coroutine wall |
| 10-14 | Tier 3b | Xbox Live + multiplayer working in native |
| 15-18 | Tier 3c | ANGLE → Metal direct pipeline |
| 19-22 | Tier 3d | Polish, packaging, ship |
| **23** | **Done** | **~150 MB .app, 130-160 fps, native feel** |

**~5-6 months part-time** for the final form.

---

## 7. Fake Android component status — what we have, what we need

Direct status table for Tier 3 work:

| Component | Status | Source location | Tier 3 work |
|---|---|---|---|
| Bionic libc shim | ~70% — pthread_sigmask, div family added | `upstream/mcpelauncher-manifest/libc-shim/` | Fill gaps from AVD strace |
| Android ELF linker | ~90% — loads libminecraftpe.so successfully | `upstream/mcpelauncher-manifest/mcpelauncher-linker/` | Polish error paths, fix GOT stubbing |
| JNI runtime | ~80% — libjnivm runs JNI_OnLoad | `upstream/mcpelauncher-manifest/libjnivm/` | Add missing JNI registrations from frida trace |
| Syscall emulator | done | `mcpelauncher-core/src/syscall_emulator.cpp` | Add more syscalls as observed |
| Code patcher (W^X) | done | `mcpelauncher-core/src/code_patch.cpp` | None |
| google_breakpad defang | done | `main.cpp` BreakpadDefang block | None |
| Pairip mitigation | partial — skip-all leaves state half-init | `linker_soinfo.cpp` | **Rewrite to inject real observed GOT values from AVD** |
| AAssetManager (Android NDK) | stub | mcpelauncher | Real impl from APK assets |
| ANativeWindow | partial stub | mcpelauncher (FakeWindow) | Real Metal-backed surface |
| ALooper | partial stub | mcpelauncher (FakeLooper) | macOS dispatch_queue backend |
| AConfiguration | warn-only stub | logs only | Real impl from system locale |
| AInputQueue | stub | mcpelauncher (FakeInputQueue) | macOS NSEvent → Android input |
| Activity lifecycle | partial — onCreate fires | mcpelauncher main_activity | Match AVD's exact sequence + timing |
| libmaesdk shim (MS Auth) | empty stub | TODO | Implement Xbox Live OAuth via WKWebView |
| libPlayFabMultiplayer shim | empty stub | TODO | Implement PlayFab REST shim |
| libHttpClient.Android shim | empty stub | TODO | NSURLSession-backed HTTP |
| ANGLE EGL/GLES | bundled but not wired to Bedrock | `Frameworks/mvk-angle/` | Direct integration, skip SDL3 |
| Audio (AAudio) | stub | mcpelauncher (FakeAudio) | Core Audio backend |
| Native window manager | SDL3 (transitional) | game-window/window_sdl3.cpp | Custom NSView host |

---

## 8. Risks and how we mitigate them

### Risk 1: Mojang changes Bedrock's expectations between versions

Every Bedrock update could add new Android API usage we don't shim, change pairip behavior, change service responses.

**Mitigation:** We keep the AVD as a regression-test harness. Each Bedrock release, we re-record traces and diff against last version. Most updates change rendering/content, not Android-API surface. Expected maintenance: a few days every quarter at most.

### Risk 2: Some Bedrock requirement is fake-resistant

Play Integrity API is specifically designed to resist what we're doing. If Mojang starts enforcing Play Integrity STRONG attestation on init (not just for Marketplace purchases as currently), our fake won't pass.

**Mitigation:** Even in worst case, Play Integrity is enforced for the Microsoft Store backend / Marketplace purchases only — not core game. We accept "Marketplace purchases unsupported in Tier 3" as a known limitation. Realms still works (it uses Xbox Live auth, not Play Integrity). Multiplayer via friends works. Skins/marketplace content is the only loss.

### Risk 3: The coroutine wall is still unsolvable even with AVD reference

If single-stepping the AVD shows the await target is itself a chain that requires Play Services internals we can't reasonably re-implement, Tier 3 hits a partial wall.

**Mitigation:** Tier 1 ships first and is a complete product. We use it indefinitely while we work on Tier 3. Worst case, Tier 3 never reaches FPS parity with native, and we ship the AVD version forever — still a 4 GB clean Mac app that runs Bedrock.

### Risk 4: Apple changes macOS, breaks our W^X patcher or Hypervisor APIs

Apple could tighten W^X further (already happened twice in macOS history), or change Hypervisor.framework semantics.

**Mitigation:** Mach VM APIs we use are stable and unlikely to change in incompatible ways without a transition period. Hypervisor.framework is widely depended on by Parallels/UTM/Docker for Mac, also unlikely to break. If it does, we have at minimum a year of deprecation warning.

### Risk 5: Engineering bandwidth — we don't finish

5-6 months is real time. If the user pauses for life reasons, the project drifts.

**Mitigation:** Tier 1 ships at week 3 as a complete product. Tier 2 is just observation, can pause/resume. Tier 3 phases (3a/3b/3c/3d) each leave the project in a working state — they're additive. Nothing is "broken until done."

### Risk 6: Legal / Mojang takedown

Distributing a tool that runs Bedrock could draw Mojang/Microsoft attention. We don't redistribute Bedrock itself (Tier 1 uses Play Store, Tier 3 uses user's own APK), but the launcher could still be DMCA'd.

**Mitigation:** We're following the same pattern as mcpelauncher (no Mojang complaints in years), Wine (long-tolerated by Microsoft), Dolphin (long-tolerated by Nintendo for some platforms). Tier 1 specifically — running real Android in an emulator — is exactly what Genymotion, BlueStacks, Android Studio do, and Mojang has never objected to any of those running Bedrock. Risk is low but non-zero. Distribution would be source-only on GitHub with user-provided APK — no binary redistribution of Mojang IP.

---

## 9. Concrete next actions

When the next session resumes, do these in order:

### Immediate

1. **Read this file** (PROJECT-CONTEXT.md). All the context lives here.
2. **Verify the existing build still works** by running:
   ```bash
   cd ~/bedrockmac-native/build/manifest
   ./mcpelauncher-client/mcpelauncher-client \
       --game-dir ~/bedrockmac-native/gamedir \
       --data-dir ~/bedrockmac-native/userdata/data \
       --cache-dir ~/bedrockmac-native/userdata/cache \
       --force-opengles
   ```
   Expected: reaches "MinecraftGame::init && MinecraftGame::setSize!", terminate hook fires. Confirms our patches still apply.

### Tier 1 setup (week 1 of next phase)

3. **Install Android command-line tools** via `brew install --cask android-commandlinetools` or download from Google. Install Android Emulator standalone (no Android Studio needed): `sdkmanager "emulator" "system-images;android-34;google_apis_playstore;arm64-v8a"`
4. **Create a test AVD** manually first: `avdmanager create avd -n bedrocktest -k "system-images;android-34;google_apis_playstore;arm64-v8a"` and launch with `emulator -avd bedrocktest`. Confirm Apple Hypervisor.framework backend is working.
5. **Install Bedrock from Play Store** inside that AVD using the user's Google account. Confirm it runs at 30+ fps. This is the baseline.
6. **Set up new project directory** at `~/bedrockmac/` (different from existing `~/bedrockmac-native/` which stays as evidence). New SwiftUI Xcode project.
7. **Write the kiosk launcher APK** (~50 lines of Java, Android Studio template).

### Tier 2 setup (week 4)

8. **Push `frida-server` arm64 binary** to AVD via adb.
9. **Write `record-bedrock-init.sh`** that orchestrates a clean boot + recording of all relevant logs.
10. **Hook `JNI_RegisterNatives`** with frida and capture every registration.
11. **Hook `pairipcore`'s GOT injection** specifically.

### Tier 3 (weeks 6+)

Specific entry points:
- Re-enable `mcpelauncher-client` with the current patches
- Add the AVD-observed pairip GOT values into our linker
- Walk through diff with AVD trace, fix divergences one by one
- Eventually replace SDL3 backend with custom Metal NSView host

---

## 10. Decisions taken

For the record, so future-you knows what was decided and why:

- **Game version target: latest current Bedrock, must keep up.** Confirmed by user at multiple decision points.
- **Engineering scope: fork + actively maintain the macOS bits.** Confirmed.
- **Multiplayer & Realms: required.** Confirmed.
- **Timeline: weeks to a couple months, no hard deadline.** User has revised expectations to "5-6 months is fine for the final form."
- **Apple Developer Program: free tier only.** Distribution via ad-hoc sign + right-click-Open or GitHub-hosted self-distribution.
- **Bedrock 1.19 pinning: rejected.** User decided not to invest time finding the right APK after multiple bad downloads. We stay on current Bedrock (1.26.30.32 from tablet).
- **Linux VM path: rejected.** Tried and proved blocked at 3D-passthrough. Bedrock has no Linux client; Linux saves disk but reintroduces the 3D wall.
- **Windows tiny11 path: rejected.** Heavier than Android, Windows licensing complication, slower boot. Android path wins on every dimension except raw FPS, where it's close.
- **Xbox Cloud Gaming wrapped in WKWebView: rejected.** Requires Game Pass Ultimate subscription, requires internet, doesn't deliver the "feels native" experience we want.
- **Direct mcpelauncher continuation without AVD reference: rejected.** Three sessions proved we can't get past the coroutine wall without an oracle to compare against.
- **AVD + native Mac shell (Tier 1): selected** as immediate target.
- **Native fake-Android with AVD as oracle (Tier 3): selected** as final destination.

---

## 11. Where to find the work that's already done

For future-you's reference:

- **All patches:** [`~/bedrockmac-native/patches/`](bedrockmac-native/patches/)
- **Detailed session writeups:**
  - [`SESSION-2-STATUS.md`](bedrockmac-native/SESSION-2-STATUS.md) — patches 1-2 landing, pairip wall broken
  - [`SESSION-3-STATUS.md`](bedrockmac-native/SESSION-3-STATUS.md) — code_patch, terminate hook, SDL3 switch
  - [`SESSION-3-LLDB-FINDINGS.md`](bedrockmac-native/SESSION-3-LLDB-FINDINGS.md) — the exact crash diagnosis
- **VM-attempt evidence:** [`~/BedrockMac/`](BedrockMac/) — preserved as proof of the 3D-passthrough wall
- **Working mcpelauncher build:** [`~/bedrockmac-native/build/manifest/mcpelauncher-client/mcpelauncher-client`](bedrockmac-native/build/manifest/mcpelauncher-client/mcpelauncher-client) — runs to MinecraftGame::init
- **Real Bedrock 1.26.30.32 game files (merged splits):** [`~/bedrockmac-native/gamedir/`](bedrockmac-native/gamedir/)
- **Original ADB-pulled split APKs:** [`~/bedrockmac-native/apks/galaxy-tab-pull/`](bedrockmac-native/apks/galaxy-tab-pull/)
- **ANGLE + MoltenVK for Bedrock 1.26+:** [`~/bedrockmac-native/build/manifest/Frameworks/mvk-angle/`](bedrockmac-native/build/manifest/Frameworks/mvk-angle/)

---

## 12. Mission statement, restated for clarity

**Build a Mac app that runs current Minecraft Bedrock with the same feel as a native Mac game.** Tier 1 ships first as an AVD-in-a-shell — quick, works, ~50-75 fps. Tier 2 records everything real Android does so Tier 3 has a spec to match. Tier 3 is a native fake-Android shim that runs Bedrock at 130-160 fps in a 150 MB app — the project's true destination, ~5-6 months out.

We went deep before in three architecturally different attempts. We hit real walls. We learned real things. The plan above is the synthesis of all that — it uses the lessons, leverages the AVD as the oracle we previously lacked, and ships incremental value at every phase.

The .app's destination state, after Tier 3, is **architecturally equivalent to a hypothetical Mojang-made Bedrock for Mac.** That's the real goal.
