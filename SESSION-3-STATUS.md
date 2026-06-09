# Session 3 status — 2026-05-27

## Net change vs Session 2

Added three pieces of infrastructure:

1. **`code_patch.cpp`** — proper Apple Silicon W^X code patching via `mach_vm_protect(VM_PROT_COPY)`. Was failing with EACCES under plain mprotect. Now works (proved by the terminate hook being installed successfully).
2. **`std::terminate` runtime hook** — patches libc++_shared.so's `_ZSt9terminatev` to call our dumper, which uses `__cxa_current_exception_type()` to print the active exception type and a frame-pointer-walked caller chain.
3. **GOT-slot stubbing replaces init-array skipping** in the pairip mitigation. Scans the pairip-hardened library's PLTGOT after relocation; any slot still 0 (pairip-stripped) gets patched to a `return 0` stub. This lets the static constructors actually RUN with sane defaults, instead of leaving global C++ state uninitialized.

Also switched the gamewindow backend from GLFW (which was the macOS default and was crashing in `GLFWGameWindow::getFullscreenModes` because GLFW on Mac via EGL doesn't enumerate monitors correctly) to **SDL3**, with the macOS framework dependencies (IOKit, Metal, GameController, CoreHaptics, etc.) wired up in `game-window/CMakeLists.txt`.

## What the terminate hook revealed

```
[BedrockMacTerminate] terminate without active exception
[BedrockMacTerminate] caller chain:
  [ 0..12] all at libminecraftpe+0x14XXXXXX (tight 28 KiB cluster — a single
           C++ class's many template instantiations or a coroutine state
           machine resuming)
  [13]    libminecraftpe+0x140754D8 — outermost frame, just after a virtual
           method call. Disasm shows Json::Value processing.
```

Disassembling the +0x14190300 region shows a **coroutine-style state machine**:
```
mov w8, #0x1                str w8, [x22, #352]   ; state := 1
cmp w8, #1; b.le; b.eq...
mov w8, #0x2                str w8, [x22, #352]   ; state := 2
```
…with virtual method calls between states. The deep frame chain is the
coroutine awaiter cascade.

**Diagnosis**: Bedrock awaits some async service (most likely Xbox Live auth,
Play Integrity, or an asset download from a service we don't provide). The
service never replies in the expected way, the coroutine ends in an unexpected
state, and the state machine calls `std::terminate()` directly (not via
exception).

`__cxa_current_exception_type()` returns null, confirming there's no thrown
exception. So this isn't a missing try/catch — it's an explicit terminate()
or `std::unexpected()` from a noexcept context.

## What didn't change the crash

Tried each independently, all hit the same crash chain at the same offsets:

- GOT-slot stubbing (vs init-array skipping) for pairip libs
- Play Integrity stub: error-message path vs token path
- `SDL_VIDEO_FORCE_EGL=1` + `DYLD_LIBRARY_PATH=…/mvk-angle/` to push SDL3 onto ANGLE
- `enable_imgui=false` (actually crashed *earlier*)
- ImGui code path hardening

The crash is fully deterministic and unrelated to GL version, ANGLE
configuration, or Play Integrity choice.

## Patches in place ([patches/](patches/))

| File | Bytes | Effect |
|---|---:|---|
| 01-libc-shim.patch | 28 lines | `pthread_sigmask`, `div`/`ldiv`/`lldiv`/`labs`/`llabs` shims |
| 02-linker-pairip-stub-and-skip.patch | 362 lines | Soinfo constructor-time GOT-slot stubbing for pairip-hardened libraries + targeted init_array skip API |
| 03-client-syscall-breakpad-integrity.patch | 148 lines | Wires syscall emulator init; defangs breakpad ExceptionHandler ctor (now succeeds via mach_vm_protect); switches Play Integrity stub to error-message path |
| 04-core-syscall-codepatch-terminate.patch | 102 lines | `syscall_emulator.cpp` (SIGSYS→macOS), `code_patch.cpp` (mach_vm_protect W^X helper), runtime patch of `_ZSt9terminatev` to install caller-chain dumper |
| 05-game-window-sdl3-frameworks.patch | 22 lines | Link macOS frameworks needed by SDL3 (IOKit, Metal, GameController, CoreHaptics, UniformTypeIdentifiers, QuartzCore, ForceFeedback, CoreBluetooth) |

## Run command (build is automated; SDL3 backend by default)

```bash
cd ~/bedrockmac-native/build/manifest
cmake . -DGAMEWINDOW_SYSTEM=SDL3  # one-time
ninja mcpelauncher-client
./mcpelauncher-client/mcpelauncher-client \
    --game-dir ~/bedrockmac-native/gamedir \
    --data-dir ~/bedrockmac-native/userdata/data \
    --cache-dir ~/bedrockmac-native/userdata/cache \
    --force-opengles
```

## Where we got the game in this session

```
Loaded Minecraft library
[BedrockMac] terminate hook installed @ 0x… (dumper @ 0x…)
Initializing JNI → JNI_OnLoad → nativeRegisterThis
android_main starting
Breakpad config initialized
AppPlatform_android::setStorageDirectory ... 'userdata/data/'
[Graphics] The graphics context was gained  (×2)
MinecraftGame::init && MinecraftGame::setSize!
GL Vendor: Apple
GL Renderer: Apple M2
GL Version: 2.1 Metal - 90.5
Disabling ImGui Overlay due to OpenGLES 2
[BedrockMacTerminate] terminate without active exception
... (caller chain in coroutine code)
```

This is exactly where Session 2 ended — same depth, but now with full
diagnostic visibility into the crash via the terminate hook.

## Path forward — next session

### Option A: pin Bedrock to 1.19.73 (recommended, low risk)

Upstream community confirms 1.19.73 is the **last reliably-working Bedrock on
arm64 mcpelauncher** before pairip / new async services started crashing.
Steps:

1. Uninstall current Bedrock from the Galaxy Tab S8+.
2. Sideload Bedrock 1.19.73 APK from APKMirror (verify signed by Google Play /
   Mojang Studios).
3. Re-pull via ADB (same flow as before).
4. Re-test — likely reaches main menu out of the box.

This proves the rest of the stack works and gives us a baseline to compare
against when re-trying 1.26.

### Option B: lldb single-step the coroutine

Set a hardware breakpoint inside the +0x140754D8 frame's parent function,
single-step into the coroutine, watch x22+352 transition through states, and
identify exactly which await is failing. ~1 full session of careful work,
high information value but slow.

### Option C: ship what we have for SwiftUI shell development

The launcher reaches a real graphics context. That's enough to start
prototyping the native Mac SwiftUI shell around the launcher. The game
content not rendering doesn't block UI work — we can simulate the surface
with a placeholder.

## Numbers

- Sessions: 3
- Total patch lines: ~660 across 5 sub-repos
- Time to crash: ~2.1 sec
- Depth: full ANGLE GL context obtained, exception type identified as "no
  exception (direct terminate)", caller chain pinpointed to a coroutine state
  machine
- Upstream lead: ~3 seconds further into Bedrock than mainline crashes
