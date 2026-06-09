# Session 2 status — 2026-05-27

## Where we are

Bedrock 1.26.30.32 reliably reaches `MinecraftGame::init && MinecraftGame::setSize!`
on Apple Silicon M2, with an ANGLE-via-MoltenVK GL context attached. The pairip
wall (upstream blocker for 1.21.130+ and all 1.26.x) is broken through. The
remaining blocker is a SIGABRT with no abort message immediately after the
launcher prints GL Version / Renderer info. Type of abort is currently opaque
without lldb attach + breakpoints on `__cxa_throw`.

Best run flow ([/tmp/mcpe-baseline.log](file:///tmp/mcpe-baseline.log)):

```
Loaded Minecraft library
Initializing JNI → JNI_OnLoad → nativeRegisterThis → GameActivity_onCreate
android_main starting. internalDataPath is '/internal', externalDataPath is '/external'
Breakpad config: directory is: /crash, sessionid is: ...
AppPlatform_android::setStorageDirectory ... '/Users/.../userdata/data/'
[Graphics] The graphics context was gained  (×2)
MinecraftGame::init && MinecraftGame::setSize!
GL Vendor: Google Inc. (Apple)
GL Renderer: ANGLE (Apple, Vulkan 1.1.334 (Apple M2 (0x1A030208)), MoltenVK-0.2.2209)
GL Version: OpenGL ES 2.0 (ANGLE 2.1.27632 git hash: bb9e1870521d)
ImGuiUIInit Disabling ImGui Overlay due to OpenGLES 2
libc++abi: terminating
abort message:                       ← empty, exception type lost
Signal 6 received
```

## Patches in place ([patches/](patches/))

| File | Bytes | Effect |
|---|---:|---|
| 01-libc-shim.patch | 28 lines | Adds `pthread_sigmask`, `div`/`ldiv`/`lldiv`/`labs`/`llabs` to Bionic libc shim |
| 02-mcpelauncher-linker-bionic-pairip-skip.patch | 343 lines | In `soinfo::call_constructors`, heuristic skip-all of every `init_array` entry in any library that has `libpairipcore.so` as DT_NEEDED (except `libminecraftpe.so` itself). Plus a targeted skip API for one-off cases. mprotect to RW for the init_array page before writing. |
| 03-mcpelauncher-client.patch | 145 lines | Wires `install_syscall_emulator()` early in main; defangs Bedrock's `google_breakpad::ExceptionHandler` ctors (mprotect currently fails with EACCES on Apple Silicon — needs `mach_vm_protect` w/ `VM_PROT_COPY`; game proceeds anyway because breakpad's downstream code gracefully tolerates partial init) |
| 04-mcpelauncher-core-syscall-emulator.patch | 34 lines | New `syscall_emulator.cpp` plus CMake hookup. Installs SA_SIGINFO SIGSYS handler that reads Linux syscall number from `x8`, dispatches to macOS equivalents (`sigaltstack`, `getrandom`, `gettid`, `getpid`, `prctl`, `tkill`/`tgkill`, `set_tid_address`), writes return into `x0`, advances PC past `svc`. Disables the prior `SIG_IGN(SIGSYS)` in `crash_handler.cpp` that previously silently returned garbage. Links `Security.framework` for `SecRandomCopyBytes`. |

## Run command

```bash
cd ~/bedrockmac-native/build/manifest
ninja mcpelauncher-client
./mcpelauncher-client/mcpelauncher-client \
    --game-dir ~/bedrockmac-native/gamedir \
    --data-dir ~/bedrockmac-native/userdata/data \
    --cache-dir ~/bedrockmac-native/userdata/cache \
    --force-opengles
```

## Open issues (for next session)

### 1. Empty-message SIGABRT after GL init (active blocker)

`libc++abi: terminating` followed by `abort message: ` (empty). `std::set_terminate`
doesn't intercept — Bedrock's MinecraftGame::init probably re-registers its own
terminate handler. Exception type currently unknown.

Next steps to nail it down:
- Attach lldb with `breakpoint set --name __cxa_throw` and read the exception
  object's type-info from `x0` at that breakpoint.
- Hook `__cxa_throw` and `__cxa_rethrow` via the launcher's
  `MinecraftUtils::loadMinecraftLib` relocation list (add to the
  `__cxa_pure_virtual` / `__cxa_guard_acquire` setup at minecraft_utils.cpp:618)
  — log the exception's `type_info::name()` to the launcher log so it's
  captured without a debugger.
- Once the exception type is known, the cause is usually obvious (missing
  asset, shader compile error, init service failure, etc.).

### 2. GLES version still 2.0 instead of 3.x

ANGLE is configured by SDL3's Cocoa backend; SDL3 requests
`SDL_GL_CONTEXT_MAJOR_VERSION=3` for ES2 mode but the resulting context
reports ES 2.0. Tried `SDL_HINT_VIDEO_FORCE_EGL` env var and via in-code
`SDL_SetHint`: env var has no observable effect; in-code hint plus
`DYLD_LIBRARY_PATH=$Frameworks/mvk-angle` perturbed breakpad enough to make
things crash *earlier* in load. May or may not be the actual blocker —
the empty-message abort happens right after the GL version log, and the
"#version 100" GLSL shaders ImGui tries to compile work on ES 2.

Worth re-testing once the exception type from (1) is known. If exception is
"GLES 3 required" or similar, this is the real fix path; if it's something
else, fix that first and revisit GLES later.

### 3. mprotect EACCES on libminecraftpe code pages

Apple Silicon hardened code pages refuse PROT_WRITE even when dropping
PROT_EXEC first (W^X enforced). The breakpad-defang patch logs a warning
and continues; we're lucky it works. For other code-patching needs we'll
hit this hard. Fix: use `mach_vm_protect(VM_PROT_COPY | VM_PROT_WRITE)` to
get a copy-on-write writable page first, then restore. Or use Apple's
`pthread_jit_write_protect_np` if the binary opted into JIT (Bedrock didn't).

### 4. Missing JNI symbols (non-blocking)

```
Missing native symbol: Java_com_mojang_minecraftpe_MainActivity_nativeRegisterThis
                        ...nativeInitializeWithApplicationContext
                        ...nativeUnregisterThis
                        ...nativeCaretPosition
                        ...nativeInitializeXboxLive
                        ...nativeinitializeLibHttpClient (typo in Bedrock — note lowercase 'i')
                        ...nativeInitializeLibHttpClient
Java_com_microsoft_xal_browser_WebView_urlOperationSucceeded
Java_com_mojang_minecraftpe_PlayIntegrity_nativePlayIntegrityComplete
```

These are JNI bindings that normally come from libPlayFabMultiplayer's
`JNI_OnLoad` and similar pairip-protected paths we've skipped. Don't block
current init but will matter for Xbox Live / Realms.

## Numbers

- Time to reach `Loaded Minecraft library`: ~1.5 sec
- Time to reach `MinecraftGame::init`: ~2.0 sec
- Time to crash: ~2.1 sec
- Patch line count: ~550 across 4 sub-repos
- Distance from upstream behavior on this Bedrock build: we get ~3 seconds
  further than the upstream launcher does, since upstream crashes during
  libPlayFabMultiplayer init_array (pairip wall) and we don't.
