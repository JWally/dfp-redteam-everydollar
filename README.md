# EveryDollar (reCAPTCHA v2) — The Anti-Bot Stack That Doesn't Fingerprint You (Much)

EveryDollar's login is Auth0 Universal Login with reCAPTCHA v2 bolted on, and there is **no dedicated device-fingerprint vendor anywhere in the stack** — the canvas/webgl/`getContext` markers that look like a fraud SDK are actually **rrweb session replay** and Mixpanel's `$device_id`. The sharpest takeaway: reCAPTCHA v2's 829 KB engine is a *behavioral* gate, not a device-intel SDK — but our second, deeper pass through the raw bundles corrected the "minimal surface" story: the engine **does** probe `navigator.userAgentData.getHighEntropyValues`, **does** enumerate media devices for a camera-presence check, **does** string-match `HeadlessChrome` in the UA, and **does** run a client-side `crypto.subtle.digest("SHA-512", …)` step. It still doesn't mint the token — that's server-issued — but the collection surface is wider than the first read suggested. We dissected the engine and rendered the widget live; our automated clicks were **rejected, no token obtained**.

---

## At a Glance

| Field | Value |
|---|---|
| **Read payload** | ⚪ No client payload exists — Auth0 session is server-issued |
| **Tamper with payload** | 🔴 Nothing client-side to modify |
| **Mint token** | 🔴 Auth0 session + reCAPTCHA token are both server-issued |
| **Verdict (decision tested)** | 🔴 Automated clicks rejected — no token, no reload fired, login did not progress |
| **Proof model** | Server-issued: interaction scoring of the checkbox click + image challenge; `g-recaptcha-response` exists only after server acceptance |
| **Reviewed grade** | N/A — dissection study, no cryptographic reconstruction needed |
| **Scope** | Read-only, clean-Chrome headed observation of the unauthenticated login flow; no credentials submitted, no token solved |
| **Atlas** | [dfp-redteam-index](https://github.com/JWally/dfp-redteam-index) · [dossier 05 — In-House Platform Stacks](https://github.com/JWally/dfp-redteam-index/blob/main/dossiers/05-in-house-platform-stacks.md) · [INTEGRATION_AND_API_SHAPES](https://github.com/JWally/dfp-redteam-index/blob/main/guides/INTEGRATION_AND_API_SHAPES.md) · [QUIRKS_AND_NOVELTIES](https://github.com/JWally/dfp-redteam-index/blob/main/guides/QUIRKS_AND_NOVELTIES.md) · [PROOF_MODELS_AND_CRYPTO](https://github.com/JWally/dfp-redteam-index/blob/main/guides/PROOF_MODELS_AND_CRYPTO.md) |

---

## How It Works & Integrates

The stack is a clean, boring, server-decided chain:

| Layer | Product | Evidence |
|---|---|---|
| **Auth** | **Auth0 Universal Login** | `app.everydollar.com/oauth2/authorization/auth0` → `id.ramseysolutions.com/authorize` (client `kidx6B6kIervhsCKFlP0foAb4mIQ28Es`, scope email/offline_access/openid/profile) → `u/login/identifier` |
| **Anti-bot at login** | **reCAPTCHA v2** (Auth0-embedded) | `recaptcha.net/anchored?k=6LdxSscbAAAAAFBBnuQrtgdKy7vw8FTT8YJZQzZh` on `id.ramseysolutions.com`; `recaptcha.net/api.js?render=explicit` |
| **Monitoring** | Datadog + Sentry + **Bugsnag** | `DD` (ddforward/application.id/browser-intake); full Sentry browser SDK in `esm-CbCTeibG.js`; **Bugsnag** SDK in `EDSIcon-Yl690hIk.js` (`notify.bugsnag.com`, `notify.bugsnag.smartbear.com`) |
| **Analytics** | Segment + Optimizely + Mixpanel + Meta/Pinterest/LinkedIn/Nextdoor pixels | `cdn.segment.com`, `cdn.optimizely.com`, `gtm.ramseysolutions.com` |
| **Session replay** | **rrweb** | canvas/webgl/getContext + `rr_dataURL` hooks in `initTheme-7ig_FEmI.js`; also UACH, `FontFace` patch, pointer pressure/tilt capture |
| **Payments** | **Stripe** | `strp_sb_…` publishable key in `EDSIcon-Yl690hIk.js` |
| **App API** | Auth0 JWT + CSRF | `X-CSRF-TOKEN`, 401 → `/app/oauth2/authorization/auth0` |
| **Edge** | CloudFront + Apache | `via: CloudFront`, `server: Apache` |

**The wire format is the widget iframe dance, not a sensor blob:**

```
reCAPTCHA widget → api2/anchor (checkbox iframe) → api2/bframe (challenge iframe)
   click checkbox → api2/reload (get challenge JSON) OR passive pass (no challenge)
   solve image → api2/userverify (submit proof) → g-recaptcha-response token
   verify token server-side (auditing/g-recaptcha-response → /siteverify)
```

**What the server API exposes vs. withholds.** `api2/reload` hands back the challenge JSON (image + instructions); `api2/userverify` hands back the token *only after* the server accepts the interaction. What it withholds is the entire scoring model — there is no client-visible reason for a failed click, and no client code whose decryption yields a token. The token is **granted**, not computed. The client *does* run a `crypto.subtle.digest("SHA-512", …)` step (challenge/response binding), but that hash is an input to the server's decision, not the token itself.

---

## How We Took It Apart

The chokepoint was the engine itself, not a cipher boundary — because there isn't one.

- **Engine capture:** saved the full 829 KB `recaptcha__en.js` (version `bSuJ2xBC8cHT21`) from gstatic and mapped the live widget flows (`anchor`/`bframe`/`reload`/`userverify`) on the site's sitekey, read-only.
- **Signal surface counted** statically from the engine (table below), then re-verified line-by-line in the second pass — which is where the UACH, `enumerateDevices`, `HeadlessChrome`, and SHA-512 findings surfaced.
- **Explicit iframe-detection check found** — one of the few *structural* checks in the whole engine:

```js
A().parent != A() ? true : A().frameElement != null
```

This flags a widget page that is **not top-level** (framed/embedded) or that has a `frameElement` — the widget must live in a clean top-level page. It kills the trivial "embed the widget in a page you control" trick.

- **Prototype-integrity anti-hook** in the engine: `Object.getPrototypeOf` / `getOwnPropertyDescriptor` / `isPrototypeOf` are bound via `Wv.call(n9, Object)` and checked (`if(!x.isPrototypeOf(z)&&a===Obj…`) — reCAPTCHA defends its own `Object` primitives against monkey-patching.
- **`Proxy`-based listener wrapper** (`if(n.proxy){P=n;break a}if((n.proxy=…`) — hook-resilience for its own event listeners, not a fingerprint.
- **Telemetry channel:** `navigator.sendBeacon(V.V.toString(), C)` with an `Image`-pixel fallback (`(!a&&Du.Image&&((new Image).src=V.V,a=!0)`) — beacon + pixel, no XHR.

**What broke:** our automated clicks. **What stayed opaque:** a solved token — and that's by design. There is no client payload to read or tamper; the proof is server-issued.

---

## Signals, Tells & Live Behavior

Exact engine collection counts from `recaptcha__en.js`, with the second-pass corrections folded in:

| Signal | Count | Purpose |
|---|---|---|
| `navigator` | 18 | UA/platform/API availability |
| `canvas` | 21 | challenge canvas render; minimal fingerprint use |
| `screen` | 19 | viewport/dimensions |
| `performance` | 14 | timing (keystroke/click latencies) |
| `visibility` | 16 | page visibility state; `visibilitychange` with `{once:true}` + `document.hidden` gates a challenge-timing await |
| `frame` / `parent` / `top` | 14 / 21 / 60 | frame-integrity check |
| `platform`, `deviceMemory`, `localStorage` | a few | environment basics |
| **`userAgentData.getHighEntropyValues`** | **1** | **UACH probe** — brands/platform/model hints; rejects with `Error("UACH unavailable…")` if absent |
| **`mediaDevices.enumerateDevices`** | **1** | **camera-presence check** — `g.some(AS => AS.kind === "vid…")` |
| **`crypto.subtle.digest("SHA-512", …)`** | **1** | client-side hash of a challenge buffer (binding, not token minting) |
| **`HeadlessChrome` UA string-match** | **1** | `W(["Chrome","CriOS","HeadlessChrome"])` — UA-level headless tell |

**Corrected from the first read:** the engine is **not** "no WebGL/audio/fonts/WebRTC" in the flat sense. It has **no `navigator.webdriver` check** and **no WebGL/audio/fonts** — but it *does* touch `mediaDevices.enumerateDevices` (no ICE/STUN, so "no WebRTC" holds at the peer-connection level), *does* read UACH, and *does* string-match `HeadlessChrome`. The moat is still interaction scoring, but the surface is wider than "minimal."

**The get-through attempt (honest result):**

| Attempt | Result |
|---|---|
| headless checkbox click | iframe not renderable / no click registered |
| clean-Chrome headed, human-ish mouse path + click | checkbox rendered, **no token, no reload fired** — interaction not accepted |
| direct `/u/login/password` URL | Auth0 state-token check bounced us back to identifier |

**No solved token obtained.** The checkbox's interaction scoring rejected our automated-but-smooth clicks. Getting a token requires (a) genuinely human interaction, (b) solving the image challenge (the ML/CV problem), or (c) a solver service — all outside client-code exploitation.

**Cross-vendor tell matrix (from the dissection):**

| Vendor | Client fingerprint | Client can mint proof? |
|---|---|---|
| reCAPTCHA v2 | **moderate** (UACH + enumerateDevices + HeadlessChrome UA; no webdriver/webgl/audio) | **No** — token from server challenge/interaction scoring |
| Kasada | VM + PoW + fingerprint | `cd` presence-checked (we bypassed it) |
| Forter | CFG-flattened sensor, encrypted blob | No (token encrypted) |
| Stytch/Castle/etc. | full fingerprint | Yes (all cracked) |

---

## Quirks & Novelties

- **The token is a receipt, not a computation.** Nothing in the client can forge `g-recaptcha-response`; it is issued by `api2/userverify` *after* server acceptance. Cleanest "server is the authority" model in the corpus — even with the SHA-512 binding step, the hash is an input, not the proof.
- **Behavioral scoring over device fingerprinting.** The absence of `navigator.webdriver`/WebGL/audio means the moat is interaction, not a signal table — a fundamentally different posture than the device-intel SDKs. The UACH + `enumerateDevices` + `HeadlessChrome` probes are the *only* device-ish tells, and they're cheap sanity checks, not a persistent identity.
- **Explicit frame-integrity check** (`parent != A() ? true : frameElement != null`) blocks the trivial embedding trick.
- **Prototype-integrity anti-hook** on `Object` primitives — the engine defends itself against monkey-patching, which is rare in this corpus.
- **Single 829 KB self-contained engine file** — no per-tenant bundle fetch, easy to version-pin (`bSuJ2xBC8cHT21`) and diff across releases.
- **The "fingerprint" markers in the app bundles are a red herring — but a richer one than we first said.** `fingerprint` → Auth0/Sentry error context + rrweb element fingerprints; `device_id` → Mixpanel's `$device_id`; `evs.apex.everydollar.com` → Segment analytics CDN, not a risk service. rrweb touches the same canvas/webgl signals a DFP would, **plus** `navigator.userAgentData.getHighEntropyValues`, a `FontFace` monkey-patch (font-load capture), and pointer `pressure`/`tiltX`/`twist` capture — biometric-grade replay data, purely for session replay.
- **Three error-monitoring vendors, not two.** Datadog + Sentry + **Bugsnag** (`EDSIcon-Yl690hIk.js`). The Bugsnag SDK also spawns a `new Worker(URL.createObjectURL(new Blob([…])))` with a CSP `TrustedScriptURL` fallback, and carries a `crypto.subtle.digest` helper for session/event hashing — real cross-realm machinery, but error-monitoring, not fraud.
- **Sentry's SDK is doing anti-tamper, not just DSN reporting.** `esm-CbCTeibG.js` filters `chrome-extension://`/`moz-extension://` frames, serializes `isTrusted` on events, uses `sendBeacon` transport, probes a hidden iframe's `contentWindow.URL`, and detects Angular Zone.js `MutationObserver` monkey-patching (`t.Zone && … Ce(new t.MutationObserver(v),'originalInstance')`). Real extension/Zone-hook detection — just Sentry's, not a fraud SDK's.
- **Red herrings we cleared in the second pass:** Bugsnag's `RTCPeerConnection`/`RTCDataChannel`/`FontFaceSet`/`PaymentRequest` global-existence list (error context, not a WebRTC probe); React's `navigator.connection.downlink` scheduler heuristic; rrweb's `contentWindow` cross-realm `Array.from` grab and `[native code]` check (its own wrapping, not a bot probe); `localhost:8080` dev config; `segmentBffProxyEnabled` feature flags; Sentry's `Proxy`-based `/api/v2/${t}` tunnel builder.

---

## Strengths, Weaknesses & Builder Takeaway

**Copy:**
- **Grant-the-token model:** make the proof a server-issued receipt that only exists after server acceptance, verified at a `/siteverify`-style endpoint. This is the right shape.
- **Score interaction, don't just enumerate device fields.** Where abuse is behavioral, behavioral signal is more durable than a fingerprint that can be replayed.
- **Frame-integrity check** on any embedded proof widget — cheap and blocks the obvious embedding trick.
- **Prototype-integrity anti-hook** on the primitives your proof depends on — cheap, and it raises the bar on monkey-patching.
- **Keep the collection surface minimal.** Collect only what the decision actually consumes — UACH + `enumerateDevices` + a UA string-match is a defensible floor.

**Avoid:**
- **Treating a bearer token as a request binding** — if you copy this pattern, bind the token to the request (nonce + signed body) so it can't be lifted and replayed within its validity window.
- **Over-collecting device signals "because the SDK did"** — reCAPTCHA v2 deliberately skips WebGL/audio/fonts, and that's a feature, not a gap.
- **Depending on an opaque third-party score with no server-side recomputation** — if you need a hard boundary, pair behavioral scoring with a verifiable proof (a PoW) rather than scoring alone.
- **Behavioral scoring is opaque and fragile** — accessibility tools and unusual-but-human input both risk rejection with no client-visible reason.

---

---

## Deep Static Bundle Teardown — `recaptcha__en.js` Client Probe Surface

### 1. Headline Discovery

This is not a thin "I'm not a robot" checkbox — it's an **848,858-byte** obfuscated control-flow-flattened bundle that ships its own **Web Worker**, **MessageChannel**-based async scheduler, **SHA-512 via `crypto.subtle`**, **UACH high-entropy probing**, **`enumerateDevices`** video-input detection, and a **`MutationObserver`**-driven telemetry flusher. The real headline: reCAPTCHA v2 is quietly running a **full browser-fingerprint + behavioral-signal pipeline** with a **`/recaptcha/api2/jserrorlogging`** error beacon and a **`signaler-pa.*.google.com/punctual`** telemetry channel — the "punctual" backend is the tell that this is Google's internal signal-collection infra, not just a challenge widget.

### 2. Exact Unpacked Mechanics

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

### 3. Killer Quirks & Novelties

- **`punctual` is the real backend.** Four production hosts + staging + preprod + a `corp.google.com` variant are all hardcoded. That's not a public API — that's Google's internal signal bus leaking into a customer-shipped bundle.
- **`HeadlessChrome` is a first-class UA branch.** They don't just detect it — they name it alongside `Chrome` and `CriOS` in the same `W([...])` call. Automation detection is baked into the UA classifier, not a separate heuristic.
- **`Error("UACH unavailable")` is a *rejection*, not a fallback.** If `userAgentData` is missing or `brands.map` isn't a function, the promise rejects — meaning the fingerprint pipeline treats missing UACH as a signal in itself.
- **`2654435769` (0x9E3779B1)** — Knuth's multiplicative constant — is used to hash DOM element paths (`tagName`, `id`, `className`, `type`, `name`, `depth>=4`). Cheap, collision-tolerant, and stable across renders.
- **`pointerType=""` is deliberately blanked** on synthesized pointer events — a tell that they're normalizing real vs. synthetic input by *erasing* the discriminator rather than reading it.
- **`visibilityState==="hidden"` triggers `flush()`** — telemetry is exfiltrated on tab-hide, which is exactly when a user is least likely to notice a beacon.
- **`MessageChannel` scheduler** with a linked-list `{mv, next}` queue — a hand-rolled microtask-ish pump that survives `setTimeout` throttling in background tabs.
- **`rc-canonical-bounding-box`** — the image-challenge grid geometry is precomputed and shipped as a class name, meaning tile coordinates are deterministic per challenge, not measured at runtime.

### 4. Builder Takeaway (Copy vs. Avoid)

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

## Demo, Artifacts & Files

**Writeups:**
- [`EVERYDOLLAR_ASSESSMENT_2026_10_31.md`](EVERYDOLLAR_ASSESSMENT_2026_10_31.md) — the stack assessment
- [`RECAPTCHA_DISSECTION_2026_10_31.md`](RECAPTCHA_DISSECTION_2026_10_31.md) — the engine dissection + get-through attempt

**Artifacts:**

| File | What |
|---|---|
| `assets/recaptcha__en.js` | the 829 KB engine (saved from gstatic, v `bSuJ2xBC8cHT21`) |
| `assets/*.js` | app bundles (rrweb, segment, auth0 refs) |
| `scripts/ed-probe.mjs`, `ed-login.mjs`, `ed-app.mjs` | capture probes |
| `scripts/rc-harness.mjs`, `rc-capture*.mjs`, `rc-challenge.mjs`, `rc-solve-attempt.mjs` | reCAPTCHA capture/interaction probes |
| `artifacts/probe1.json`, `app-flow.json`, `auth0-flow.json`, `rc-capture.json` | request/flow captures |
| `artifacts/rc-harness.json`, `rc-attempt.json`, `rc-challenge.json` | reCAPTCHA flow captures |
| `artifacts/reCAPTCHA-sitekey` | `6LdxSscbAAAAAFBBnuQrtgdKy7vw8FTT8YJZQzZh` (Auth0 login) |

**Reproduce:**

```bash
node scripts/ed-probe.mjs      # capture the Auth0 + reCAPTCHA login flow
node scripts/rc-harness.mjs    # render the widget, capture anchor/bframe
node scripts/rc-solve-attempt.mjs  # the (rejected) automated click attempt
```

---

## Scope & Caveats

- **Read-only, clean-Chrome headed** study of the live sitekey; no solved token was obtained and none was sought beyond documenting the failure path.
- The engine was **saved and dissected statically**; the interaction-scoring model behind `userverify` was **not** reverse-engineered (it is server-side).
- We observed the login flow + reCAPTCHA; we did **not** submit credentials, solve reCAPTCHA, or obtain a session. `/siteverify` untouched.
- The rrweb/Segment/Mixpanel streams are analytics/replay, not the gate — identified and excluded from the "fingerprint" reading. That's a separate privacy discussion, not a "defeat the device proof" one.
- Grade **N/A**: this is a dissection of a proof model, not a cryptographic reconstruction; the decision tested (automated click) stands at **rejected**.

> *"EveryDollar's security is Auth0 Universal Login + reCAPTCHA v2 — no dedicated device-fingerprint vendor. The canvas/webgl/device markers in the bundles are rrweb session replay and Mixpanel device_id, not fraud SDKs. The engine does probe UACH, enumerate media devices, and string-match HeadlessChrome — but it still doesn't mint the token; that's server-issued. The anti-bot gate is a server-verified reCAPTCHA at login; the app is Auth0-token-gated. Clean stack, server-decided, nothing client-mintable."*
- **Deep static RE companion (2026-12-05):** [`DEEP_STATIC_RE_2026_12_05.md`](DEEP_STATIC_RE_2026_12_05.md)
