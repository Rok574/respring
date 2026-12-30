# respring

Respring your iPhone from Safari. A pure web page that pressures iOS hard enough
that the renderer / WindowServer gives out and SpringBoard restarts.

> **Original author:** [neonmodder123](https://github.com/neonmodder123) — idea, the
> throw-fast allocation trick, and the original single-iframe build.
> Licensed under the [MIT License](https://opensource.org/license/mit/).
> **Modifying without credit is a violation of the license.**

---

## Files

| File | What it does |
|---|---|
| `index.html` | **Recommended.** Shows a **Start** button. Nothing runs until you tap it. Includes a 15 s cooldown so a post-crash reload can't loop. |
| `autostart.html` | Fires the churn **immediately on page load**. Faster, but if Safari reloads the tab after the crash it will re-trigger — only use it if you're watching the tab. |

Both run the same core mechanism; they differ only in how the pool is kicked off.

---

## Usage

1. Open the page in Safari on iOS (17.0+).
2. Tap **Start**.
3. The screen glitches, the tab dies, and if your device/version cooperates —
   SpringBoard resprings.

After a respring, close the tab. If you reopen within the cooldown window the
button is disabled and a countdown is shown.

### Supported

- **iOS 17.0+** (latest included).
- If nothing happens: your iOS version may not be supported, or the pressure
  wasn't enough on your hardware — see **Tuning** below.

---

## How it works

The mechanism is deliberately counter-intuitive, and it is **easy to "fix" it
into not working**:

```js
for (let k = 0; k < ALLOCS_PER_TICK; k++) {
  let x = new Uint8Array(1024 * 1024 * 20);   // 20 MB
  try { crypto.getRandomValues(x); } catch (e) {}
}
