# Deep Static Bundle Teardown (2026-12-05)

> Companion static-RE pass over the local production JS/WASM bundles captured in this repository. Back to [README.md](README.md) · [Field Atlas](https://github.com/JWally/dfp-redteam-index/blob/main/guides/DEEP_BUNDLE_TEARDOWNS.md).

# 04_recaptcha_v2 — Deep Static RE Teardown

## 1. Headline Discovery

This is not a thin "I'm not a robot" checkbox — it's an **848,858-byte** obfuscated control-flow-flattened bundle that ships its own **Web Worker**, **MessageChannel**-based async scheduler, **SHA-512 via `crypto.subtle`**, **UACH high-entropy probing**, **`enumerateDevices`** video-input detection, and a **`MutationObserver`**-driven telemetry flusher. The real headline: reCAPTCHA v2 is quietly running a **full browser-fingerprint + behavioral-signal pipeline** with a **`/recaptcha/api2/jserrorlogging`** error beacon and a **`signaler-pa.*.google.com/punctual`** telemetry channel — the "punctual" backend is the tell that this is Google's internal signal-collection infra, not just a challenge widget.

## 2. Exact Unpacked Mechanics

| Layer | Evidence (verbatim) |
|---|---|
| **Obfuscation** | Control-flow flattening via `switch(X>>k & mask)` dispatch; string table indexed by `n[0]`, `g[1]`, `v[2]`; arithmetic-opaque predicates like `(X\|88)==X`, `(X^43)&27==2` |
| **Async scheduler** | `MessageChannel` + `postMessage` fallback to `setTimeout` (`Du.setTi…`) — classic macrotask-yield trick |
| **Worker** | `new Worker(H[12](25,C),void 0)` — blob-URL worker, no `type:"module"` |
| **Crypto** | `crypto.subtle.digest("SHA-512", V)` wrapped in a `DataView` → `getUint32` reader |
| **Entropy / nonce** | `CS(Ok()*2147483648).toString(36) + YN(CS(Ok()*2147483648)^l[28](67)).toString(36)` — dual 31-bit random, base36 |
| **UACH probe** | `navigator.userAgentData.getHighEntropyValues`, guards on `brands.map` being a function; rejects with `Error("UACH unavailable")` |
| **UA sniffing** | Explicit branches for `"Edg"`, `"Silk"`, `["Chrome","CriOS","HeadlessChrome"]` |
| **Perf timing** | `new PerformanceObserver(...)` filtering `getEntries()` by name (`Xg`, `CI`) |
| **Device probe** | `navigator.mediaDevices.enumerateDevices()` → `.some(AS => AS.kind==="videoinput")`, gated on `isSecureContext` |
| **DOM watcher** | `new MutationObserver(...).observe(..., {attributes:!0, childList:!1, subtree:!0})` |
| **Visibility flush** | `document.visibilityState==="hidden"` → `V.D.flush()` |
| **SPDY/HTTP2 detect** | `chrome.loadTimes().wasFetchedViaSpdy`, `nextHopProtocol==="hq"\|\|"h2"` |
| **Canvas challenge** | `rc-canvas`, `rc-canvas-canvas`, `rc-canvas-image`, `rc-canonical-bounding-box` DOM templates |
| **Challenge taxonomy** | `"TileSelectionStreetSign"`, `"vehicle"`, `"/m/07yv9"`, `"/m/0k4j"`, `"USER_DEFINED_STRONGLABE…"` |
| **Pointer synth** | `pointerType=""`, `pointerId`, `timeStamp`, `altKey/shiftKey/metaKey` all forced to `x[1]` |
| **Hash constant** | `i5(zB, 2654435769)` — Knuth multiplicative hash (0x9E3779B1) on DOM path |
| **Endpoints** | `/recaptcha/api2/jserrorlogging`, `signaler-pa.{apis-tpczero.goog,clients6.google.com,apis.googleapis.com,youtube.com}/punctual`, `recaptcha.net/qr/`, `play.google.com/log` |

## 3. Killer Quirks & Novelties

- **`punctual` is the real backend.** Four production hosts + staging + preprod + a `corp.google.com` variant are all hardcoded. That's not a public API — that's Google's internal signal bus leaking into a customer-shipped bundle.
- **`HeadlessChrome` is a first-class UA branch.** They don't just detect it — they name it alongside `Chrome` and `CriOS` in the same `W([...])` call. Automation detection is baked into the UA classifier, not a separate heuristic.
- **`Error("UACH unavailable")` is a *rejection*, not a fallback.** If `userAgentData` is missing or `brands.map` isn't a function, the promise rejects — meaning the fingerprint pipeline treats missing UACH as a signal in itself.
- **`2654435769` (0x9E3779B1)** — Knuth's multiplicative constant — is used to hash DOM element paths (`tagName`, `id`, `className`, `type`, `name`, `depth>=4`). Cheap, collision-tolerant, and stable across renders.
- **`pointerType=""` is deliberately blanked** on synthesized pointer events — a tell that they're normalizing real vs. synthetic input by *erasing* the discriminator rather than reading it.
- **`visibilityState==="hidden"` triggers `flush()`** — telemetry is exfiltrated on tab-hide, which is exactly when a user is least likely to notice a beacon.
- **`MessageChannel` scheduler** with a linked-list `{mv, next}` queue — a hand-rolled microtask-ish pump that survives `setTimeout` throttling in background tabs.
- **`rc-canonical-bounding-box`** — the image-challenge grid geometry is precomputed and shipped as a class name, meaning tile coordinates are deterministic per challenge, not measured at runtime.

## 4. Builder Takeaway (Copy vs. Avoid)

**Copy:**
- The **`MessageChannel` + linked-list pump** for yielding without `setTimeout` throttling — clean, portable, ~15 lines.
- **Knuth-hash DOM paths** (`2654435769`) for stable element identity across re-renders — cheaper than `WeakMap` for telemetry keys.
- **`visibilityState`-triggered flush** — batch telemetry, ship on hide, minimize perceived latency.
- **`isSecureContext` gate before `mediaDevices`** — avoids throwing on insecure origins.
- **Dual-random base36 nonce** (`toString(36)` on two 31-bit draws) — compact, collision-resistant enough for request IDs.

**Avoid:**
- **Hardcoding internal backend hosts** (`*.corp.google.com`, `signaler-pa.*`) into a customer-shipped bundle — that's an information-disclosure gift to anyone with `curl`.
- **Rejecting on missing UACH** instead of degrading gracefully — breaks on Firefox/Safari and older Chromium, and turns a fingerprint gap into a hard failure.
- **`pointerType=""` blanking** — it's a fingerprinting tell in reverse; a determined adversary reads the *absence* as synthetic.
- **Control-flow flattening at 848KB** — the obfuscation tax is enormous; the same logic unflattened would be ~150KB. If you must obfuscate, do it at build time with a real tool, not hand-rolled `switch(X>>k&mask)` dispatch.
- **Shipping `HeadlessChrome` as a named UA branch** — it advertises exactly what you're detecting, and any patched UA string defeats it in one line.
