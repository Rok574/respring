# respring

Respring your iPhone from Safari using a pure web page that overloads iOS renderer, memory, and GPU limits until SpringBoard restarts.

> **Original author:** [neonmodder123](https://github.com/neonmodder123)
> **License:** [MIT](https://opensource.org/license/mit/). Modifying without credit violates the license.

## Files

| File | Description |
|---|---|
| `index.html` | **Recommended.** Shows a **Start** button. Runs nothing until tapped. |
| `autostart.html` | Starts immediately on page load. |

Both share the same mechanism, tuning, and a 15 second `localStorage` cooldown to stop reload loops.

## Usage

1. Open in Safari on iOS 17.0+.
2. Tap **Start** (or just open `autostart.html`).
3. Tab crashes; if your iOS version cooperates, SpringBoard resprings.
4. Close the tab after it resprings. Reopening within 15 seconds stays locked with a countdown.

## How It Works

### Core Trick: Allocate Big, Never Touch

Every iframe and worker runs this loop:

```js
for (let k = 0; k < ALLOCS_PER_TICK; k++) {
  let x = new Uint8Array(1024 * 1024 * 20); // 20 MB
  try { crypto.getRandomValues(x); } catch (e) {}
}
```

- `new Uint8Array(20 MB)` reserves a 20 MB zero-filled virtual region (OS pages cost nothing until written).
- `crypto.getRandomValues()` has a 65,536-byte (64 KB) spec limit and throws `QuotaExceededError` **before touching memory**.
- The `catch` swallows the error, so the 20 MB is created and dropped without ever being filled or read.

This makes each `setInterval(..., 0)` tick (clamped to 4 ms, ~250/sec) an alloc/free storm (`mmap` / `munmap`, GC tracking, VM bookkeeping) rather than a data-fill loop.

**Do not "fix" it:** Chunking `getRandomValues` to 64 KB so it actually generates random bytes forces the engine to write 20 MB per allocation. The loop slows down massively and you get lag instead of a crash.

### Pressure Vectors

1. **Iframe pool (`POOL = 6`):** Six 1x1 px iframes spawned 10 ms apart, each running its own allocation loop.
2. **Workers (`WORKERS = 4`):** Four parallel background threads running the same loop.
3. **WebGL storm (`WEBGL_COUNT = 6`):** Six tiny canvases drawing spinning triangles via `requestAnimationFrame` to hit GPU memory and iOS WebGL context limits (~16/process).
4. **Audio (`AUDIO_COUNT = 0`):** Disabled on purpose. Creating `AudioContext` on iOS takes over the audio session and makes Safari throttle or suspend the page, killing the crash.

### Dead Weight: 500 Blur Layers

The inner iframe creates 500 divs with `backdrop-filter: blur(100px)`, `translate3d(100000px, ...)`, and `rotateY(90deg)` inside a 1x1 px iframe. Because `100vw x 100vh` resolves to 1 px and the layers are off-screen and edge-on, the compositor culls them. They cost one-time style/layout work at startup and do not contribute to the crash. Kept for parity with the original; tuning them does nothing.

### Why It Resprings

Allocation rate outpaces GC while threads and GPU contexts fight for resources. A limit is hit (jetsam memory limit in WebContent, GPU context/memory exhaustion, or kernel VM overhead). iOS kills the failing process, or the failure cascades into a SpringBoard restart. A web page cannot call SpringBoard directly; "iOS 17.0+" reflects versions where this cascade reaches SpringBoard.

## Tuning

Knobs at the top of `<script>` in both files:

| Constant | Default | Effect |
|---|---|---|
| `POOL` | `6` | Concurrent churn iframes. |
| `ALLOC_MB` | `20` | Allocation size per tick (MB). |
| `ALLOCS_PER_TICK` | `4` | Allocations per tick (iframes + workers). |
| `STAGGER_MS` | `10` | Delay between spawning iframes (`0` = all at once). |
| `WORKERS` | `4` | Parallel worker threads. |
| `WEBGL_COUNT` | `6` | WebGL contexts. |
| `AUDIO_COUNT` | `0` | Keep `0` on iOS. |
| `COOLDOWN_MS` | `15000` | Reload-loop cooldown window. |

- **Only lags:** increase `WORKERS` (6), `WEBGL_COUNT` (8), or `POOL` (8).
- **Tab reloads without respringing:** lower `ALLOCS_PER_TICK` to `1` or `2` so pressure stays system-level.
- **Freezes early:** lower `ALLOC_MB` (12) or `POOL` (4).

## Reload Loop Guard

Crash -> Safari reloads tab -> auto-run -> infinite loop. Both files write a timestamp to `localStorage` (`webrespring:ts`) right before starting, locking the page for `COOLDOWN_MS`. `index.html` also requires a tap every load. To reset immediately, clear site data or wait 15 seconds.

## Caveats

No direct SpringBoard API exists for web pages. On unsupported iOS versions or devices, you only get "a problem occurred with this webpage" (tab crash) with no respring. That is the limit without a native exploit.
