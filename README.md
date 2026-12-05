# EveryDollar (reCAPTCHA v2) — The Anti-Bot Stack That Doesn't Fingerprint You

EveryDollar's login is Auth0 Universal Login with reCAPTCHA v2 bolted on, and there is **no dedicated device-fingerprint vendor anywhere in the stack** — the canvas/webgl/`getContext` markers that look like a fraud SDK are actually **rrweb session replay** and Mixpanel's `$device_id`. The sharpest takeaway: reCAPTCHA v2's 829 KB engine collects *less* than every device-intel SDK in this corpus (no `webdriver`, no WebGL, no audio, no fonts, no WebRTC) and defends with **interaction scoring + an image challenge** instead — the token is a server-issued receipt, not a client computation. We dissected the engine and rendered the widget live; our automated clicks were **rejected, no token obtained**.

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
| **Monitoring** | Datadog + Sentry | `DD` (ddforward/application.id/browser-intake), Sentry DSN |
| **Analytics** | Segment + Optimizely + Mixpanel + Meta/Pinterest/LinkedIn/Nextdoor pixels | `cdn.segment.com`, `cdn.optimizely.com`, `gtm.ramseysolutions.com` |
| **Session replay** | **rrweb** | canvas/webgl/getContext + `rr_dataURL` hooks in the app bundle |
| **App API** | Auth0 JWT + CSRF | `X-CSRF-TOKEN`, 401 → `/app/oauth2/authorization/auth0` |
| **Edge** | CloudFront + Apache | `via: CloudFront`, `server: Apache` |

**The wire format is the widget iframe dance, not a sensor blob:**

```
reCAPTCHA widget → api2/anchor (checkbox iframe) → api2/bframe (challenge iframe)
   click checkbox → api2/reload (get challenge JSON) OR passive pass (no challenge)
   solve image → api2/userverify (submit proof) → g-recaptcha-response token
   verify token server-side (auditing/g-recaptcha-response → /siteverify)
```

**What the server API exposes vs. withholds.** `api2/reload` hands back the challenge JSON (image + instructions); `api2/userverify` hands back the token *only after* the server accepts the interaction. What it withholds is the entire scoring model — there is no client-visible reason for a failed click, and no client code whose decryption yields a token. The token is **granted**, not computed.

---

## How We Took It Apart

The chokepoint was the engine itself, not a cipher boundary — because there isn't one.

- **Engine capture:** saved the full 829 KB `recaptcha__en.js` (version `bSuJ2xBC8cHT21`) from gstatic and mapped the live widget flows (`anchor`/`bframe`/`reload`/`userverify`) on the site's sitekey, read-only.
- **Signal surface counted** statically from the engine (table below).
- **Explicit iframe-detection check found** — one of the few *structural* checks in the whole engine:

```js
A().parent != A() ? true : A().frameElement != null
```

This flags a widget page that is **not top-level** (framed/embedded) or that has a `frameElement` — the widget must live in a clean top-level page. It kills the trivial "embed the widget in a page you control" trick.

**What broke:** our automated clicks. **What stayed opaque:** a solved token — and that's by design. There is no client payload to read or tamper; the proof is server-issued.

---

## Signals, Tells & Live Behavior

Exact engine collection counts from `recaptcha__en.js`:

| Signal | Count | Purpose |
|---|---|---|
| `navigator` | 18 | UA/platform/API availability |
| `canvas` | 21 | challenge canvas render; minimal fingerprint use |
| `screen` | 19 | viewport/dimensions |
| `performance` | 14 | timing (keystroke/click latencies) |
| `visibility` | 16 | page visibility state |
| `frame` / `parent` / `top` | 14 / 21 / 60 | frame-integrity check |
| `platform`, `deviceMemory`, `localStorage` | a few | environment basics |

**Notably absent: no `webdriver` check, no WebGL, no audio, no fonts, no WebRTC.** This is the deliberate contrast with every device-intel SDK in the corpus — reCAPTCHA v2 does not fingerprint the device; it scores the interaction. The `navigator`/`screen` reads feed challenge presentation and basic sanity checks, not a persistent device identity.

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
| reCAPTCHA v2 | **minimal** (no webdriver/webgl/audio) | **No** — token from server challenge/interaction scoring |
| Kasada | VM + PoW + fingerprint | `cd` presence-checked (we bypassed it) |
| Forter | CFG-flattened sensor, encrypted blob | No (token encrypted) |
| Stytch/Castle/etc. | full fingerprint | Yes (all cracked) |

---

## Quirks & Novelties

- **The token is a receipt, not a computation.** Nothing in the client can forge `g-recaptcha-response`; it is issued by `api2/userverify` *after* server acceptance. Cleanest "server is the authority" model in the corpus.
- **Behavioral scoring over device fingerprinting.** The absence of `webdriver`/WebGL/audio/fonts collection means the moat is interaction, not a signal table — a fundamentally different posture than the device-intel SDKs.
- **Explicit frame-integrity check** (`parent != A() ? true : frameElement != null`) blocks the trivial embedding trick.
- **Single 829 KB self-contained engine file** — no per-tenant bundle fetch, easy to version-pin (`bSuJ2xBC8cHT21`) and diff across releases.
- **Minimal surface = minimal leakage:** far fewer collectible fields means less for a builder to accidentally over-collect when copying the pattern.
- **The "fingerprint" markers in the app bundles are a red herring.** `fingerprint` → Auth0/Sentry error context + rrweb element fingerprints; `device_id` → Mixpanel's `$device_id`; `evs.apex.everydollar.com` → Segment analytics CDN, not a risk service. rrweb touches the same canvas/webgl signals a DFP would, purely for session replay.

---

## Strengths, Weaknesses & Builder Takeaway

**Copy:**
- **Grant-the-token model:** make the proof a server-issued receipt that only exists after server acceptance, verified at a `/siteverify`-style endpoint. This is the right shape.
- **Score interaction, don't just enumerate device fields.** Where abuse is behavioral, behavioral signal is more durable than a fingerprint that can be replayed.
- **Frame-integrity check** on any embedded proof widget — cheap and blocks the obvious embedding trick.
- **Keep the collection surface minimal.** Collect only what the decision actually consumes.

**Avoid:**
- **Treating a bearer token as a request binding** — if you copy this pattern, bind the token to the request (nonce + signed body) so it can't be lifted and replayed within its validity window.
- **Over-collecting device signals "because the SDK did"** — reCAPTCHA v2 deliberately doesn't, and that's a feature, not a gap.
- **Depending on an opaque third-party score with no server-side recomputation** — if you need a hard boundary, pair behavioral scoring with a verifiable proof (a PoW) rather than scoring alone.
- **Behavioral scoring is opaque and fragile** — accessibility tools and unusual-but-human input both risk rejection with no client-visible reason.

---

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

> *"EveryDollar's security is Auth0 Universal Login + reCAPTCHA v2 — no dedicated device-fingerprint vendor. The canvas/webgl/device markers in the bundles are rrweb session replay and Mixpanel device_id, not fraud SDKs. The anti-bot gate is a server-verified reCAPTCHA at login; the app is Auth0-token-gated. Clean stack, server-decided, nothing client-mintable."*
