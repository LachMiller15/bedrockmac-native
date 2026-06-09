# BedrockMac

A research fork of [mcpelauncher-manifest](https://github.com/minecraft-linux/mcpelauncher-manifest) targeting **native Minecraft Bedrock launching on Apple Silicon macOS**.

> ⚠️ **Status: research / work-in-progress. Not a working launcher yet.**
> Bedrock initializes, makes draw calls, and presents frames — but renders an empty screen because the asset pipeline doesn't complete. See [`docs/STATUS.md`](docs/STATUS.md) for the detailed state.

## What this is

A documented attempt to make current Minecraft Bedrock (1.26.x) run natively on Apple Silicon Macs by:

1. Forking `mcpelauncher-manifest` (the upstream Linux launcher)
2. Adapting its fake-Android shim layer for macOS arm64
3. Wiring [ANGLE Metal](https://chromium.googlesource.com/angle/angle/) for GLES 3.0 → Metal translation
4. Patching around the Microsoft service dependencies that prevent offline launch (XAL, PlayFab, cohtml UI)

## What works

| Component | Status |
|---|---|
| ANGLE EGL + GLES 3.0 shader compilation via Metal | ✅ Working |
| Bedrock binary loading + JNI bridge | ✅ Working |
| XAL (Xbox Auth) telemetry init — 9-symbol stub | ✅ Bypassed |
| PlayFab init + JNI dispatch (137-slot GOT-fill) | ✅ Bypassed |
| cohtml UI empty-callback dispatch | ✅ Bypassed |
| `MinecraftGame::init && setSize` reached | ✅ Reached |
| ANGLE Metal Renderer on Apple M2 confirmed | ✅ Working |
| `glDrawElements` + `eglSwapBuffers` to CAMetalLayer | ✅ Working |
| Asset pipeline → visible textures | ❌ Not working |
| Visible Bedrock UI on screen | ❌ Black window |

## What doesn't work yet

Bedrock allocates ~886 GL texture IDs and issues thousands of draw calls per second, but only uploads data to ~24 small probe textures. The 5,000+ texture binds during draws are against empty textures, so all sampler reads return zero, all fragments come out black.

Investigation showed:
- 12,744 PNG files read from disk, 15,660 brarchive files read
- **Neither libpng nor renoir's image decoder is ever called** (verified with inline-trampoline counters)
- The asset bytes go in somewhere, but never reach the standard decode → upload path
- Bedrock voluntarily shuts down at ~14s (loading-screen "give up" timeout)

So Bedrock's render loop is alive, but its texture pipeline never completes. Getting past this point would need deeper reverse-engineering of Bedrock's custom content/pack system.

## What's potentially useful for the community

Even though this isn't a working launcher, it contains some reusable techniques you might not find documented elsewhere:

1. **`bedrockmac_patch_code`** — W^X-safe code patching for Apple Silicon. `mach_vm_protect(VM_PROT_COPY)` → `memcpy` → `mach_vm_protect(VM_PROT_EXECUTE)` → `sys_icache_invalidate`. Required for any inline patching on arm64 macOS.
2. **Walk-the-stack symbol stubbing** — A pattern for retiring Microsoft service walls by stubbing each function the stack chain reveals (`mov x0, #0; ret`). Used here to retire XAL.
3. **libPlayFab 137-slot GOT-fill** — pairip-runtime-populated GOT slots stay NULL when JNI_OnLoad is skipped. Diffing PLT references (`objdump -d | grep "add x16, x16, #0xNNN"`) against `R_AARCH64_JUMP_SLOT` relocations identifies the missing slots, which can be filled with a single no-op stub pointer.
4. **Inline-hook trampoline helper** — A simple 80-byte counter trampoline for internal libminecraftpe symbols. Useful for diagnosing where Bedrock's pipeline breaks. Caveat: only safe for prologues without PC-relative instructions (`cbz`, `b.cond`, `adrp`, etc.).
5. **`__cxa_throw` interceptor + dladdr terminate dumper** — Diagnostic infrastructure for finding the actual throw site of unhandled exceptions in stripped Android binaries.
6. **SDL3 NSWindow + CAMetalLayer attach without `SDL_VIDEO_METAL`** — See [`upstream/mcpelauncher-manifest/game-window/src/apple_metal_layer.mm`](upstream/mcpelauncher-manifest/game-window/src/apple_metal_layer.mm).
7. **Comprehensive env-var-gated diagnostic suite** — Tracers for HTTP URLs, throws, draws, framebuffer binding, texture upload variants, and decode counters.

## Important: this repo does NOT include Minecraft Bedrock

You need to bring your own legally-purchased copy. The launcher loads it at runtime. See `docs/SETUP.md` (TODO) for instructions on extracting an APK and setting up `gamedir/`.

## Build

(TODO — pull from upstream mcpelauncher-manifest build docs and adapt. The build is currently CMake-driven inside `build/manifest/`.)

## Status documents

- [`docs/STATUS.md`](docs/STATUS.md) — detailed per-session log of what walls were retired and how
- [`PROJECT-CONTEXT.md`](PROJECT-CONTEXT.md) — the original 3-tier project plan
- `SESSION-*.md` — earlier session notes preserved as research log

## License

GPL-3.0, matching the upstream `mcpelauncher-manifest` license. See [`LICENSE`](LICENSE).

## Credits

Built on top of years of [mcpelauncher-linux](https://github.com/minecraft-linux) community work. This fork's modifications are documented in `patches/` and inline `// BedrockMac:` comments throughout the source.

## Honest framing

This repository is **research and documentation of how far surgical patching takes you** with current Bedrock on Apple Silicon. It is not a finished launcher. Anyone looking to finish the work will need to solve Bedrock's asset pipeline gap, which is not a surgical-patch problem.
