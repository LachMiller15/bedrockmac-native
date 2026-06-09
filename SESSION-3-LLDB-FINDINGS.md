# Session 3 lldb findings — 2026-05-27

## What we learned from lldb

After lots of lldb session arguing about EXC_SYSCALL vs SIGSYS handling and arg
passing, we got useful data:

### Crash location, precisely

- **Thread #14 named `Rendering Pool(0)`** — not the main thread.
- The thread is inside our `MinecraftUtils::loadMinecraftLib::$_0::operator()` —
  i.e. our terminate-hook dumper that we install in libc++_shared.so.
- That means `std::terminate()` is being called by Bedrock's render-pool worker
  during MinecraftGame::init, NOT by the main thread.

### Call chain to terminate (with current ASLR base):

```
thread #14, Rendering Pool(0):
[0..1]  our terminate dumper                                  ← BedrockMac hook fires here
[2]     libminecraftpe+0x094e4c10                              ← ~nearest export: ApplicationExitInfo
[3..14] libminecraftpe+0x14122–0x141ABXXX (28 KiB cluster)    ← coroutine state machine
[15]    libminecraftpe+0x140754D8                              ← outermost frame, virtual method call
[16]    libminecraftpe+0x094e4fd8                              ← same neighborhood as [2]
[17..19] libminecraftpe+0x1561F858, +0x1561F56C, +0x156463C4   ← pthread thread entry chain
[20]    libsystem_pthread.dylib`_pthread_start                 ← thread start
```

### Disasm of the +0x14075XXX function

Function contains:
- `ldr x0, [x20, #96]` — load pointer at offset 96 of some object
- `ldr x8, [x0]; ldr x8, [x8, #48]; blr x8` — call virtual method index 6 (offset 48 = 6*8)
- `__stack_chk_fail@plt` at the function's tail — stack canary protection

The virtual call's target was something deep in libminecraftpe code that ends
in `std::terminate()`. Since RTTI for the callee is also stripped, we can't
identify the class.

### Other threads at crash time

All other Bedrock threads are idle (blocked in `pthread_cond_wait`):
- MINECRAFT MAIN THREAD: waiting on a condvar
- Streaming Pool(0..3), IO Thread, REST Thread, LevelDB(0), LevelDBCompaction(0),
  Gameface Layout(0): all waiting

So the main thread submitted some work to the render pool and is waiting for
it to complete. The render-pool worker started, ran the coroutine, hit the
terminate.

### What that strongly suggests

Bedrock's RenderDragon engine uses a coroutine-style render-thread state
machine. The state machine made an `await` for something (render context init,
resource creation, shader compile, asset stream-in) that needs a service we
don't fully provide. The service either:
- Returned an unexpected value (and the await reached an "impossible" state
  branch that calls `std::terminate()`), or
- Never replied (and the `await` saw a synchronously-completed future with no
  value, again hitting a terminate branch).

Without source/debug info we can't tell which. The strongest candidates given
what we've stubbed out:
- A render-pipeline init that needs PlayFab/MAESDK state we've zeroed out
- A graphics resource that needs ANGLE features ANGLE doesn't expose on macOS
- A texture / shader loader that wants to async-load from a service path

### lldb couldn't help further because

- libminecraftpe.so is stripped (no DWARF, no Mach-O symbols beyond JNI exports)
- libc++_shared.so is stripped (same)
- Bedrock's bundled libpairipcore.so is heavily obfuscated
- Running under lldb is non-deterministic (different timing produces different
  outcomes; sometimes terminate doesn't even fire under lldb)

To go further we'd need DWARF debug info for libminecraftpe.so, which Mojang
doesn't ship.

## Recommendation

The realistic next steps haven't changed since the Session 3 wrap-up:

1. **Pin to Bedrock 1.19.73** — upstream consensus is this is the last reliably
   working version on arm64 mcpelauncher. We'd need to install it on the
   Galaxy Tab and re-pull. Hours of work.
2. **Ship the SwiftUI shell now** — the launcher reaches a real ANGLE-on-Metal
   GL context; that's enough to start the Mac-app prototyping. The game not
   reaching main menu doesn't block the shell work.

Without source, "fix this specific crash" isn't tractable from outside.
