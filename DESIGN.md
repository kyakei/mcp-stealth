# STEALTH

**S**tealthy **T**raversal & **E**vasion **A**utomation for **L**ive **T**arget **H**unting

A framework-agnostic MCP server that drives a real, headful Chromium (and patched-Firefox / Camoufox as a fallback) over CDP, exposing every layer of the browsing stack — network capture, Burp-style request mutation, WebSocket injection, multi-context cookie isolation, captcha / Cloudflare bypass, IDOR enumeration via in-page fetch, JS surface discovery, human-like mouse synthesis — through a single MCP surface that any other agent (VIGIL, MIDOR, SALVO, VEIL, THORN, BountyForge, or an external framework) can call directly. The browser is the proxy, the recon engine, the auth oracle, and the exploit harness — all in one persistent session.

## Design Philosophy

1. **Headful first, JS evasion last.** Stealth begins at the browser binary, not at `Object.defineProperty(navigator, 'webdriver', ...)`. Chromium is launched with ~70 carefully selected flags (`--disable-blink-features=AutomationControlled`, `--blink-settings=primaryHoverType=2,primaryPointerType=4` for the touch/hover-mismatch fix, `--test-type` to suppress automation banner) before any in-page hooks fire. When Chromium fingerprinting fails (TLS JA3/JA4, font hashes, audio buffer entropy), the server transparently falls back to Camoufox — a Firefox build with binary-level patches to Marionette and the WebDriver protocol. **Burning a session to a bad browser fingerprint is more expensive than picking the right one up front.**
2. **Attach mode is the default.** A persistent, visible Chrome window on Xvfb is the operator's working browser. State (cookies, localStorage, IndexedDB, open tabs) survives across MCP calls. Human-in-the-loop steps (manual MFA, manual captcha challenge, manual link click) are first-class operations — the operator opens a tab themselves, STEALTH attaches to the existing window and starts driving from where the human left off.
3. **One session, every layer.** Network capture (via CDP `Network.*`), request mutation (`Fetch.requestPaused`), WebSocket frame capture and injection, cookie diffing (with HttpOnly visible), JS surface discovery, captcha submission, human-like mouse motion — all from the same browser process, the same cookie jar, the same TLS fingerprint. No external proxy chain. No HAR-to-Burp export to fuzz a single endpoint. No `requests.Session` that doesn't carry Chrome's TLS profile.
4. **Multi-runtime, multi-context, parallel-user.** Chromium and Camoufox are interchangeable backends behind `runtime: "chromium" | "camoufox"`. Named `BrowserContext`s give parallel cookie jars (alice / bob / mallory) without cross-contamination — IDOR/BOLA tests run in one MCP session with three contexts open simultaneously. Intercept rules and resource blocks are scoped per-context.
5. **Bypass deliberately, never blindly.** Every captcha solve has a cost (2captcha at ~$0.003/recaptcha-v2, ~$0.025/funcaptcha). Free paths exist (coordinate-click for CF Turnstile, JS-evasion for CF non-interactive, browser-side network solves for hCaptcha/Turnstile under the right fingerprint). STEALTH picks the cheapest path that works, logs the cost per solve, and exposes a balance check. **A solver that succeeds at $0.10 each is not a solver — it's a cost center.**
6. **The browser IS the proxy.** Operators expect Burp Suite for live request mutation. STEALTH provides `browser_intercept_*` — pause matching traffic, mutate headers/body/method/URL, forward or drop — driven from the same MCP that captures the network log, set cookies, and runs the auth flow. Burp's value is the in-flight mutation; STEALTH's value is the same mutation plus the rest of the browsing stack on the same line.

---

## Why This Matters

| Capability | Why it's valuable | Real-world proof |
|---|---|---|
| Headful stealth Chromium with persistent attach | Most auth flows (SSO, MFA, OAuth, magic-link) require human-in-the-loop. A persistent visible browser lets the operator log in once and let the MCP take over for the next 200 authenticated calls. | Slack, Notion, GitHub, every enterprise SaaS uses SSO; pure headless can't complete MFA without expensive SMS or OTP integrations |
| Camoufox fallback (patched Firefox) | Cloudflare's managed challenge has measurably better pass rates against Firefox than Chromium because Firefox has fewer Marionette artifacts to detect. Camoufox patches the binary. | Verified: ro.co's CF interstitial blocks Chromium with stealth flags + JS evasion entirely, but Camoufox + Scrapling-pattern iframe click clears it in one attempt |
| Burp-style request intercept inside the MCP | No proxy chain, no certificate trust dance, no port-forwarding. Pause traffic by URL substring, mutate headers/body/method, forward — identical to Burp Repeater in workflow, 100× faster to wire up. | Live header injection demos worked first-try against `httpbin.org/headers` — added `X-Original-Ip: 1.2.3.4`, server echoed it back; this is exactly the surface needed for SSRF / header-injection bug hunting |
| WebSocket capture + injection | WS-only data leaks (GraphQL subscriptions, realtime channels, JWT-bearing handshakes) are invisible to passive HTTP capture. STEALTH proxies the page-side `WebSocket` constructor at init time, captures every frame, and lets the operator inject frames into open connections from the server side. | Captured page-out / server-echo / server-injected / server-echo round-trip on `wss://ws.postman-echo.com/raw` — proves both capture and inject paths |
| `browser_replay_http` for IDOR / BOLA | Log in once via the visible browser. Then fire N HTTP requests reusing the page's cookie jar and TLS stack via in-page `fetch()`. Same-origin: zero per-request page-load overhead, parallel pool, real Chrome TLS. Cross-origin: server-side fetch with context cookies. | `idRange: {from: 1, to: 5000, placeholder: "{id}"}` against `/api/user/{id}` enumerates 5k users with one MCP call; same primitive that drove every IDOR bounty in 2024-26 |
| Multi-context for parallel users | Two named contexts (alice, bob), each with its own cookie jar, log in as different users on the same target, replay the same authed request in each, compare responses — the IDOR/BOLA workhorse. | Demoed against `httpbin.org/cookies/set?user=alice&role=admin` vs `?user=bob&role=member` — `contexts_list` showed 3 isolated jars |
| `browser_js_files` recursive walk | The 58 JS chunks Shopify loads include dynamic-import chunks not in `<script src>`. Every API route, hardcoded key, internal hostname, business-logic constraint lives in these files. STEALTH catches them via network log + DOM + recursive `import "..."` walk. | 58 JS files captured on `shopify.com` including `chunk-FFM7ASLP`, `entry.client`, `PricingData`, `SiteData`, `humanSignal` — the surface no passive crawler sees |
| `browser_chain` for multi-step flows | Collapses N MCP round-trips into 1 server-side call. Login flows that would be 8 separate `browser_navigate` / `browser_type` / `browser_click` calls become one chain with a single state return. | Demoed: `navigate → waitFor → sleep → scroll → sleep → returnState` against HackerOne's Shopify scope page — 6 ops, one round-trip, full scope text returned |
| `browser_extract` markdown-clean reading | Pull only the relevant subtree (CSS selector) and render as clean markdown — skips nav/footer/cookie banner. Cuts tokens-per-page-read by 4-10×. | The same Shopify scope-list rendered as 1500 chars of clean markdown vs the 30k-char DOM snapshot of the same content |
| Human-like mouse (Bezier curves) | Behavioral anti-bot (Datadome, PerimeterX, reCAPTCHA v3 score) tracks mouse trajectory. Teleport clicks (Playwright's default) score badly. STEALTH offers `human: true` on every click, plus `browser_mouse_move` for warmup wandering. | Scrapling's `mouse.click(x, y, delay=randint(100, 200))` pattern, which STEALTH adopts, is the same pattern that clears CF managed challenges with no captcha |
| Free Cloudflare solver (`browser_solve_cloudflare`) | CF managed/interactive interstitials don't expose a public Turnstile sitekey, so 2captcha's Turnstile task doesn't apply. The free path is coordinate-clicking the iframe checkbox — works in 90% of cases when fingerprint is clean. | Cleared `ro.co`'s "Verify you are human" interstitial in 21 seconds, one attempt, $0.00 |
| Captcha solver with cost tracking | 2captcha-backed solver for reCAPTCHA v2/v2-invisible/v3, hCaptcha (regular + invisible), Turnstile, FunCaptcha, DataDome, mtcaptcha, friendly, AWS WAF. Each solve logs cost + duration. | 2captcha demo `recaptcha-v2`: 11.18s, $0.00299, token injected and accepted by Google's siteverify (`success: true`) |
| `browser_cookies_diff` | Snapshot the cookie jar before a flow, run the flow, diff. See exactly which cookies a login sets, including HttpOnly. | The diff after `httpbin.org/cookies/set?demo=value123&session=abc-xyz` returned `added: [demo, session]` with `httpOnly: false` for both |
| HAR export | Drop the captured network log straight into Burp Suite Pro / HTTP Toolkit / Caido for offline fuzzing. | Standard HAR 1.2 with response bodies included after the CDP body-capture fix |

---

## Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│             Any Consumer (Claude Code MCP, framework, CLI)            │
└──────────────────────────────┬────────────────────────────────────────┘
                               │  stdio (MCP) / HTTP / WS
┌──────────────────────────────▼────────────────────────────────────────┐
│                       STEALTH MCP Server                              │
│  HTTP+WS API on localhost:7331                                        │
│                                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐ │
│  │                       Runtime Selector                          │ │
│  │                                                                 │ │
│  │   ┌──────────────────────┐    ┌──────────────────────────────┐ │ │
│  │   │  Chromium runtime    │    │  Camoufox runtime (Firefox)  │ │ │
│  │   │  (Playwright + CDP)  │    │  (patched Firefox + Marionette│ │ │
│  │   │  ~70 stealth flags   │    │   binary-level WebDriver     │ │ │
│  │   │  playwright-extra +  │    │   patches; humanize=True for │ │ │
│  │   │  stealth plugin      │    │   mouse synthesis)           │ │ │
│  │   └──────────────────────┘    └──────────────────────────────┘ │ │
│  └─────────────────────────────────────────────────────────────────┘ │
│                               │                                       │
│  ┌────────────────────────────▼────────────────────────────────────┐ │
│  │                       Core Modules                              │ │
│  │                                                                 │ │
│  │  ┌─────────────────┐ ┌─────────────────┐ ┌──────────────────┐ │ │
│  │  │ attach-manager  │ │ browser-manager │ │ session-manager  │ │ │
│  │  │ (persistent     │ │ (headless pool, │ │ (per-session     │ │ │
│  │  │  visible Chrome │ │  ephemeral)     │ │  context + page) │ │ │
│  │  │  via CDP/9222)  │ │                 │ │                  │ │ │
│  │  └─────────────────┘ └─────────────────┘ └──────────────────┘ │ │
│  │                                                                 │ │
│  │  ┌─────────────────┐ ┌─────────────────┐ ┌──────────────────┐ │ │
│  │  │ network-logger  │ │ intercept       │ │ ws-capture       │ │ │
│  │  │ (CDP Network.*  │ │ (Fetch.request- │ │ (init-script WS  │ │ │
│  │  │  body capture)  │ │  Paused)        │ │  registry proxy) │ │ │
│  │  └─────────────────┘ └─────────────────┘ └──────────────────┘ │ │
│  │                                                                 │ │
│  │  ┌─────────────────┐ ┌─────────────────┐ ┌──────────────────┐ │ │
│  │  │ captcha-solver  │ │ cloudflare-     │ │ stealth-injector │ │ │
│  │  │ (2captcha:      │ │ solver (free    │ │ (hover, fonts,   │ │ │
│  │  │  9 captcha types│ │  iframe coord-  │ │  plugins, canvas │ │ │
│  │  │  inject token + │ │  click + retry; │ │  randomization)  │ │ │
│  │  │  fire callback) │ │  recursive)     │ │                  │ │ │
│  │  └─────────────────┘ └─────────────────┘ └──────────────────┘ │ │
│  │                                                                 │ │
│  │  ┌─────────────────┐ ┌─────────────────┐ ┌──────────────────┐ │ │
│  │  │ human-mouse     │ │ http-replay     │ │ js-discovery     │ │ │
│  │  │ (Bezier + jitter│ │ (in-page fetch  │ │ (network + DOM   │ │ │
│  │  │  + overshoot-   │ │  for same-orig; │ │  scrape + opt.   │ │ │
│  │  │  correct)       │ │  server-side    │ │  recursive walk) │ │ │
│  │  │                 │ │  for cross-orig)│ │                  │ │ │
│  │  └─────────────────┘ └─────────────────┘ └──────────────────┘ │ │
│  │                                                                 │ │
│  │  ┌─────────────────┐ ┌─────────────────┐ ┌──────────────────┐ │ │
│  │  │ chain-runner    │ │ extract         │ │ find-similar     │ │ │
│  │  │ (multi-step     │ │ (markdown +     │ │ (DOM structural  │ │ │
│  │  │  server-side)   │ │  selector +     │ │  similarity from │ │ │
│  │  │                 │ │  sanitize)      │ │  one anchor)     │ │ │
│  │  └─────────────────┘ └─────────────────┘ └──────────────────┘ │ │
│  │                                                                 │ │
│  │  ┌─────────────────┐ ┌─────────────────┐ ┌──────────────────┐ │ │
│  │  │ crawl           │ │ block-resources │ │ config-manager   │ │ │
│  │  │ (in-browser BFS │ │ (route abort:   │ │ (env + file +    │ │ │
│  │  │  + JS render)   │ │  resourceTypes  │ │  CLI cascade)    │ │ │
│  │  │                 │ │  + ad-domains)  │ │                  │ │ │
│  │  └─────────────────┘ └─────────────────┘ └──────────────────┘ │ │
│  └─────────────────────────────────────────────────────────────────┘ │
│                                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐ │
│  │                  Tool Layer (50+ MCP tools)                     │ │
│  │                                                                 │ │
│  │  Lifecycle:  health attach detach attach_status                 │ │
│  │  Nav:        navigate wait_for list_tabs select_tab             │ │
│  │  Read:       page_text extract eval_js dom_snapshot screenshot  │ │
│  │              form_snapshot find_similar js_files                │ │
│  │  Interact:   click_text click_selector type keyboard_type       │ │
│  │              mouse_move                                         │ │
│  │  Network:    network_query network_entry network_clear          │ │
│  │              har_export replay_http                             │ │
│  │  Cookies:    cookies_get_attached cookies_delete                │ │
│  │              cookies_snapshot cookies_diff cookies_load_file    │ │
│  │              cookies_export_file cookies_get                    │ │
│  │  Contexts:   contexts_list context_create context_close         │ │
│  │              context_navigate context_cookies                   │ │
│  │  Intercept:  intercept_enable intercept_status intercept_forward│ │
│  │              intercept_drop intercept_disable                   │ │
│  │  WS:         ws_list ws_detail ws_frames ws_send                │ │
│  │  Captcha:    captcha_balance captcha_detect solve_captcha       │ │
│  │              cloudflare_detect solve_cloudflare                 │ │
│  │  Extraction: extract_tokens                                     │ │
│  │  Power:      chain crawl block_resources                        │ │
│  └─────────────────────────────────────────────────────────────────┘ │
└──────────────────────┬───────────────────────────┬────────────────────┘
                       │                           │
        ┌──────────────▼────────────────┐  ┌───────▼──────────────────┐
        │  Browser instances             │  │  External services        │
        │  - Visible Chromium on Xvfb    │  │  - 2captcha API           │
        │    (display :0, CDP :9222)    │  │  - Custom proxy / IP pool │
        │  - Camoufox subprocess (FF)    │  │  - Notify webhook         │
        │    (spawned on demand)         │  │                           │
        └────────────────────────────────┘  └───────────────────────────┘
```

### Data Flow

```
Operator: browser_attach({url: "https://target.example"})
      │
      ▼
┌────────────────┐       ┌──────────────────┐       ┌───────────────────┐
│ HTTP route     │──────►│ AttachManager     │──────►│ Chrome process    │
│ POST /v2/attach│       │ - spawn or reuse  │       │ (Xvfb display :0, │
│                │       │ - CDP connect     │       │  CDP port 9222)   │
└────────────────┘       │ - install stealth │       │                   │
                         │   init script     │       │  page navigated   │
                         └────────┬──────────┘       └───────────────────┘
                                  │
                                  ▼
                         ┌──────────────────┐
                         │ network-logger    │  ──► every request +
                         │ (CDP Network.*    │      response captured
                         │  events bind)     │      with body
                         └──────────────────┘

Operator: browser_intercept_enable({direction: "request", urlContains: "/api/transfer"})
      │
      ▼
┌────────────────┐       ┌──────────────────┐       ┌───────────────────┐
│ /v2/intercept  │──────►│ Intercept module │──────►│ Fetch.enable +    │
│   enable       │       │ - install rule   │       │ Fetch.request-    │
│                │       │ - pending queue  │       │ Paused listener   │
└────────────────┘       └──────────────────┘       └───────────────────┘
                                  │                          │
                                  │                          ▼
                                  │             Operator triggers request
                                  │                          │
                                  │           ┌──────────────▼──────────┐
                                  │           │ Paused; assigned UUID   │
                                  │           │ Pushed to pending queue │
                                  │           └──────────────┬──────────┘
                                  │                          │
Operator: browser_intercept_status                           │
   - sees pending request with id, url, body                 │
                                                             │
Operator: browser_intercept_forward({id, body: <mutated>})   │
   ┌────────────────┐       ┌──────────────────┐      ┌──────▼────────┐
   │ /v2/intercept/ │──────►│ Intercept module │─────►│ Fetch.continue│
   │   forward      │       │ - apply overrides │      │ With override │
   │                │       │ - clear from queue│      │ body/headers/ │
   └────────────────┘       └──────────────────┘      │ method/url    │
                                                       └───────────────┘

Operator: browser_replay_http({url: "https://api.target/user/{id}",
                                idRange: {from: 1, to: 5000}})
      │
      ▼
┌────────────────┐       ┌──────────────────┐
│ /v2/replay     │──────►│ http-replay       │
└────────────────┘       │ - same-origin?    │
                         │   YES: in-page    │──► page.evaluate(`Promise.all(
                         │     fetch pool    │      urls.map(u => fetch(u)))`)
                         │   NO: server-side │      cookies automatic
                         │     fetch with    │      real-Chrome TLS
                         │     context jar   │      parallel pool of `concurrency`
                         └──────────────────┘

Operator: browser_solve_captcha (no args)
      │
      ▼
┌────────────────┐       ┌──────────────────┐       ┌──────────────────┐
│ /v2/captcha    │──────►│ captcha-solver   │──────►│ DOM scan for     │
│  solve         │       │ 1. detect        │       │  recaptcha/      │
│                │       │ 2. extract       │       │  hcaptcha/        │
└────────────────┘       │    sitekey       │       │  turnstile/...   │
                         │ 3. submit task   │       └──────────────────┘
                         │    to 2captcha   │
                         │ 4. poll          │
                         │ 5. inject token  │       ┌──────────────────┐
                         │ 6. fire callback │──────►│ Page now holds   │
                         └──────────────────┘       │ g-recaptcha-resp │
                                                    │ token; form ready│
                                                    │ to submit        │
                                                    └──────────────────┘
```

---

## Tool Catalog

50+ MCP tools, all prefixed `browser_` when called via the MCP wrapper.

### Lifecycle

| Tool | Description |
|---|---|
| `browser_health` | `GET /v2/health`. Returns `{running, version, uptime, memory, sessions, browser.instances}`. Smoke-test the server before any other call. |
| `browser_attach` | Spawn (or reconnect to) the persistent visible Chrome on Xvfb. Optional `url` (navigate immediately), `sourceSessionId` (import cookies from a headless session). Returns `{running, cdpPort, display, pid, currentUrl}`. Idempotent — calling twice reuses the existing connection. |
| `browser_detach` | Stop Playwright driving Chrome. Does NOT close the browser window — operator-friendly: human can keep using the tab. |
| `browser_attach_status` | `{running, browserWSEndpoint, currentUrl, ...}`. Useful for confirming whether a prior session is still alive. |

### Navigation & Tabs

| Tool | Description |
|---|---|
| `browser_navigate` | Drive the active tab to a URL. `waitUntil` ∈ {`load`, `domcontentloaded`, `networkidle`, `commit`}. Returns final URL + title. |
| `browser_wait_for` | Block until `text` appears in body innerText OR `selector` matches. Replaces shell-sleep-after-navigate. |
| `browser_list_tabs` | All open tabs in the attached Chrome `{id, url, title, primary}`. |
| `browser_select_tab` | Focus the first tab whose URL contains `urlSubstring`. |

### Page Reading

| Tool | Description |
|---|---|
| `browser_page_text` | Trim-friendly innerText + title + url (`limit` 100-30000, default 8000). The fast-and-cheap read. |
| `browser_extract` | The smart read. CSS-selector-scoped extraction, multiple output formats (`text`/`html`/`markdown`), main-content auto-detection (falls back to `<main>`/`<article>`/`[role=main]`/`<body>`), prompt-injection sanitization (strips CSS-hidden, aria-hidden, `<template>`, `<script>`, `<style>`, `<noscript>`, comments, zero-width unicode). 4-10× token reduction vs page_text. |
| `browser_form_snapshot` | All form inputs + buttons `{tag, name, id, type, placeholder, valLen, visible, disabled}`. Discover the form before typing. |
| `browser_eval_js` | Run arbitrary JS, return result. Expression or block with `return`. Optional `arg` passed as `__arg`. The escape hatch for everything not covered by named tools. |
| `browser_dom_snapshot` | Full serialized HTML, optionally written to disk. Report-evidence-grade artifact. |
| `browser_screenshot` | PNG capture. Element-scoped (`selector`), `fullPage`, `path` (auto-suppresses base64 when path is set so full-page PNGs don't blow MCP reply budgets). |
| `browser_find_similar` | Given one anchor (CSS selector), return structurally-similar DOM elements: same tag, overlapping class/attr, similar parent/depth/child-shape. "Give me all the product cards / user rows / nav links" without writing N selectors. Default `minScore: 0.55`. |
| `browser_js_files` | Find every JS file the site loads. Sources: (1) captured network log — every `.js`/`.mjs` URL or javascript-content-type response (catches dynamic chunks, lazy `import()`, webpack splits, service workers); (2) live DOM — `<script src>`, `<link rel=preload as=script>`, inline `<script type=module>` `import` literals; (3) optional recursive — fetch each JS file and grep its `import` / dynamic-import / `//# sourceMappingURL=` references, resolve relative, repeat to `recurse` depth. Pass `crawl: {maxPages, maxDepth}` to BFS the site first. **The full client-side surface in one call.** |

### Page Interaction

| Tool | Description |
|---|---|
| `browser_click_text` | Click the first element whose visible text contains the string. Simpler than CSS. `human: true` → curved Bezier approach + mouse-down hold + occasional overshoot-correct instead of teleport-click. Use against behavioral anti-bot. |
| `browser_click_selector` | Click by CSS selector. Same `human: true` option. |
| `browser_type` | Standard typing — sets `value` + dispatches `input`/`change`. Use first. |
| `browser_keyboard_type` | Raw CDP keystrokes. Use when `browser_type` fails (React-controlled inputs that ignore programmatic value sets). |
| `browser_mouse_move` | Move cursor to (x, y) along a cubic-Bezier path with eased timing, per-step micro-jitter, and an occasional overshoot-and-correct at the end. Position tracked per-tab between calls. Use to warm up cursor behavior before sensitive actions (CF Turnstile, reCAPTCHA v3 score). |

### Network Capture

| Tool | Description |
|---|---|
| `browser_network_query` | Metadata listing of captured requests. Filter by URL substring, method, status, ISO timestamp, limit (max 1000). Returns the entry IDs to feed `network_entry`. |
| `browser_network_entry` | Full request + response (headers + bodies) for one entry by id. |
| `browser_network_clear` | Wipe the capture log. Returns count cleared. Use between test cases for clean diffs. |
| `browser_har_export` | HAR 1.2 JSON with response bodies. Import into Burp / HTTP Toolkit / Caido / DevTools for offline fuzzing. |
| `browser_replay_http` | **The IDOR/BOLA tool.** Fire raw HTTP request(s) reusing the attached session — "browser for auth, fast HTTP for bulk." Same-origin → in-page `fetch()` (cookies automatic, real-Chrome TLS, parallel pool, zero per-request page-load). Cross-origin → server-side fetch with context cookies. Targets: single `url`, explicit `urls[]`, or template `idRange: {from, to, placeholder}`. Caps: `maxResponses ≤ 20000`, `concurrency ≤ 50`, `bodyLimit ≤ 100000`. |

### Cookies

| Tool | Description |
|---|---|
| `browser_cookies_get_attached` | Read all cookies from the attached Chrome. **Includes HttpOnly** (unlike `document.cookie`). Optional substring filter on `domain`, exact match on `name`. |
| `browser_cookies_delete` | Targeted delete. At least one of `{domain, name, path}` required — required-arg guard prevents whole-jar wipes. |
| `browser_cookies_snapshot` | Save current jar under `name` for later diffing. In-memory (lost on server restart). Use `cookies_export_file` for persistence. |
| `browser_cookies_diff` | `{before, after}` snapshot pair → `{added, removed, changed}`. **See exactly which cookies a login/flow sets.** |
| `browser_cookies_load_file` | Load cookies into a context from JSON (array or `{cookies: [...]}`) OR env format (`# domain=`, `# path=`, `# secure`, `# httpOnly` directive lines + `name=value` pairs). |
| `browser_cookies_export_file` | Round-trippable env-format export, filtered by domain. |
| `browser_cookies_get` | Headless-session cookie read (session mode only). |

### Multi-Context (parallel cookie jars)

| Tool | Description |
|---|---|
| `browser_contexts_list` | All contexts on the attached browser — default + named. Each shows pages, cookie count, created. |
| `browser_context_create` | Fresh BrowserContext with its own cookie jar. In attached Chrome this opens a separate window. Use to run user-A + user-B side-by-side with zero cookie bleed (the IDOR/BOLA pattern). `name` cannot be `"default"`. |
| `browser_context_close` | Close a named context. Default is unaffected. |
| `browser_context_navigate` | Navigate within a named context's first page. |
| `browser_context_cookies` | Read cookies from a specific context, with the same filter args as `cookies_get_attached`. |

### Burp-style Intercept

| Tool | Description |
|---|---|
| `browser_intercept_enable` | Install a pause rule. `direction` ∈ {`request`, `response`, `both`}. Matching: `urlContains`, `urlRegex`, `method`. **Default-context only** — if you're working in a named context, intercept won't see those requests. |
| `browser_intercept_status` | Current rule + list of paused items waiting for forward/drop. Each item has UUID, phase, url, method, request headers (and response headers / status when paused on response). |
| `browser_intercept_forward` | Release with optional mutation. Request phase: override `method`/`url`/`headers`/`body`. Response phase: override `status`/`headers`/`body`. |
| `browser_intercept_drop` | Abort. Client sees `ERR_BLOCKED_BY_CLIENT`. |
| `browser_intercept_disable` | Uninstall the rule. Any pending items auto-forward. |

### WebSocket capture + injection

| Tool | Description |
|---|---|
| `browser_ws_list` | All captured WS connections — url, handshake (request + response headers), frame count, open/closed state, started/closed timestamps. |
| `browser_ws_detail` | Handshake headers + every captured frame for a single connection by id. |
| `browser_ws_frames` | Flat cross-connection frame query. Filter by `connectionId`, `direction` ∈ {`in`, `out`}, substring `contains`, `limit`. |
| `browser_ws_send` | **Inject** a frame on every open WS whose url contains the substring. Implementation: init-script proxy at page load keeps every WS in a registry; `page.evaluate` calls `WebSocket.send()` on each match. Replay / mutation / subscription hijack tests. |

### Captcha (2captcha-backed)

| Tool | Description |
|---|---|
| `browser_captcha_balance` | 2captcha account balance in USD. Check before bulk runs. ~333 reCAPTCHA v2 solves per $1. |
| `browser_captcha_detect` | Scan attached tab for captcha. Returns `{type, sitekey?, iframeUrl?, action?, evidence[]}`. `type: "unknown"` = none. Detects: `recaptcha_v2`, `recaptcha_v2_invisible`, `recaptcha_v3`, `hcaptcha`, `hcaptcha_invisible`, `turnstile`, `datadome`, `mtcaptcha`, `friendly`, `aws_waf`, `funcaptcha`. |
| `browser_solve_captcha` | Solve + inject. With no args, auto-detects type + sitekey + pageUrl. Override any field. Returns `{type, sitekey, taskId, token, injected, cost, durationMs}`. Cost-aware (logs $ per solve). Set `inject: false` to get the token without page mutation. |

### Cloudflare bypass

| Tool | Description |
|---|---|
| `browser_cloudflare_detect` | Classify any CF challenge on the page. Returns `{challenge: "non-interactive"\|"managed"\|"interactive"\|"embedded"\|null, evidence[]}`. `null` = no CF wall. |
| `browser_solve_cloudflare` | **FREE** — clear CF interstitial via coordinate-click. Non-interactive → waits it out. Managed/interactive/embedded → coordinate-clicks the Turnstile iframe checkbox at `(iframe.x + randint(26, 28), iframe.y + randint(25, 27))` with mouse-hold `delay: randint(100, 200)`ms, waits, retries recursively. Falls back to `browser_solve_captcha(type: "turnstile")` if CF escalates to a hard puzzle. |

### Token extraction

| Tool | Description |
|---|---|
| `browser_extract_tokens` | Scan localStorage, window globals, page source for Slack `xox*` tokens + `boot_data.api_token`. Returns all 8 keys (`xoxc`, `xoxs`, `xoxb`, `xoxd`, `xoxp`, `bootDataApiToken`) plus `otherXoxTokens[]` and a `source` map. Designed for the Slack-token-leak class. |

### Power tools

| Tool | Description |
|---|---|
| `browser_chain` | **Multi-step server-side runner.** Sequence of ops in one MCP call → collapses ~10 round-trips into 1. Step types: `navigate` / `waitFor` / `type` / `keyboardType` / `click` / `clickText` / `press` / `eval` / `scroll` / `sleep` / `screenshot` / `returnState`. Default: failed step aborts; `continueOnError: true` pushes through. Always ends with a state snapshot. |
| `browser_crawl` | **In-browser BFS crawl.** Renders JS — catches SPA routes, lazy-loaded links, JS-injected forms that BBOT's passive crawl misses. Returns per-page `{url, depth, status, title, links[], forms[], scripts[]}` + de-duped aggregate `{urls[], forms[], scripts[]}`. Caps: `maxPages ≤ 200`, `maxDepth ≤ 5`, `sameDomain: true` default. Optional `robotsRespect`, `includeSitemap`. |
| `browser_block_resources` | **Speed + de-noise.** Toggle a context-level route that aborts noisy resource types (font, image, media, beacon, object, imageset, texttrack, csp_report, stylesheet) and/or ~120 ad/analytics domains (`ads: true`). Heavy page 8s → 2s typical. **Turn OFF before screenshots** (blocked images render blank). |

---

## Stealth Strategy

Stealth is a stack, not a switch. STEALTH applies five distinct layers, each catching a different class of detector.

### Layer 1 — Binary selection

| Browser | When to use | Why |
|---|---|---|
| Chromium (Playwright + 70 flags) | Default; works against most targets; provides full CDP for network/intercept/WS | Largest tool surface (CDP), best documentation, fastest |
| Camoufox (patched Firefox) | When Chromium fingerprint trips CF managed / Datadome / Akamai | Marionette and WebDriver patched at the binary level — escapes Chromium-specific detectors that look for CDP traces |
| Headless Chromium (`headless: true`) | Background-only flows, no UI evidence needed | Smaller resource footprint; but trips many fingerprint checks unless paired with Xvfb |

### Layer 2 — Chromium launch flags (~70 selected)

Critical anti-detection flags:

| Flag | What it defeats |
|---|---|
| `--disable-blink-features=AutomationControlled` | The single most-tested signal: `navigator.webdriver` |
| `--blink-settings=primaryHoverType=2,availableHoverTypes=2,primaryPointerType=4,availablePointerTypes=4` | `matchMedia('(hover:hover)')` returning false on headless (real touch+pointer signaled, hover supported) |
| `--test-type` | Suppresses the "Chrome is being controlled by automated test software" infobar |
| (no `--enable-automation`) | Removes the automation banner + a small set of automation-only Chromium internals |
| (no `--enable-blink-features=AutomationControlled` — explicitly stripped from Playwright defaults) | Same as above, belt-and-suspenders |
| `--disable-features=ThirdPartyStoragePartitioning,Translate,LensOverlay,PaintHolding,...` | Bunch of features that change fingerprint or interfere with realistic browsing behavior |
| `--user-data-dir=<persistent path>` | Cookies, localStorage, fonts cache persist across runs — real user fingerprint |
| `--lang=en-US`, `--accept-lang=en-US` | Consistent language signal across navigator.language, Accept-Language header, font choices |
| `--font-render-hinting=none` | Consistent canvas rendering across machines |

Full flag set in `src/core/chrome-flags.ts`.

### Layer 3 — playwright-extra + puppeteer-extra-plugin-stealth

Drop-in plugin covers ~17 evasions automatically: `navigator.webdriver`, `chrome.runtime`, CDP runtime detection, WebGL vendor/renderer, iframe contentWindow, media codecs, navigator.permissions, navigator.plugins, navigator.languages mismatch checks.

### Layer 4 — Custom stealth-injector (in-page init script)

Additive layer for things the plugin doesn't cover:

| Surface | Mitigation |
|---|---|
| `screen.availWidth`, `screen.availHeight` | Match viewport for the chosen device profile |
| Font detection probes (`document.fonts.check`) | Inject a realistic font list based on platform |
| Audio context entropy (`AudioContext` fingerprint) | Add small per-session jitter to the audio buffer hash |
| Canvas fingerprint | Optional canvas noise (operator-toggled, off by default to preserve content fidelity) |
| WebRTC IP leak | Pin WebRTC to proxy IP when proxy is configured |
| `Notification.permission`, `navigator.permissions.query` | Match plugin's mitigation, refresh on context switch |

### Layer 5 — Behavioral

| Vector | Mitigation |
|---|---|
| Teleport clicks | `human: true` on every click → cubic-Bezier curved path, eased timing, micro-jitter, overshoot-correct |
| No mouse movement between clicks | `browser_mouse_move` warmup — 3-5 unrelated curves before any sensitive action |
| Linear typing | `browser_type` with per-key `delay` randomization |
| No scroll | `chain` includes `scroll: {to: "bottom"}` between reads |
| Instant form fills | Per-character delay (15-30ms typical) on keyboard_type |
| Time-of-day anomalies | Operator-controllable — match expected target timezone via context locale + timezoneId |

### Stealth Validation

After every attach, STEALTH can be self-tested via `browser_eval_js` against `bot.sannysoft.com` / `pixelscan.net` / `bot-detector.rebrowser.net`. Validated signals on the current implementation:

```js
{
  webdriver: false,         // ← critical
  hoverHover: true,         // ← matchMedia('(hover:hover)') working
  plugins: 5,               // ← non-zero count
  ua: "Chrome/144.0.0.0",   // ← real Chrome UA
  vendor: "Google Inc.",
  platform: "Linux x86_64"
}
```

---

## Anti-bot Bypass Catalog

Every captcha type the solver supports, with cost, typical solve time, and any special requirements.

| Type | Cost (USD) | Solve time | Proxy required? | Notes |
|---|---|---|---|---|
| `recaptcha_v2` (checkbox) | ~$0.003 | ~10-15s | No | Most common. Token injected into `#g-recaptcha-response` + walk `___grecaptcha_cfg.clients` to fire callback. |
| `recaptcha_v2_invisible` | ~$0.003 | ~10-15s | No | Same flow, no checkbox to click; token injection alone is enough. |
| `recaptcha_v3` | ~$0.003 | ~10-15s | No | Pass `action` arg. Token usually wired into a form field the page's own code submits. |
| `recaptcha_v2_enterprise` | ~$0.003 | ~10-15s | No | Auto-detected via iframe src indicating `enterprise: true`. Solver uses `RecaptchaV2EnterpriseTaskProxyless` task type and passes `apiDomain: "recaptcha.net"` if applicable. |
| `hcaptcha` (checkbox) | ~$0.003 | ~10-15s | No | Token + walk `data-callback` named function. |
| `hcaptcha_invisible` | ~$0.003 | ~10-15s | No | Same flow without UI. |
| `turnstile` | ~$0.003 | ~10-30s | No | Cloudflare's standalone widget (NOT the interstitial — see CF section). Pass `action`/`cdata` if the page uses them. |
| `funcaptcha` (Arkose Labs) | ~$0.025-0.05 | 30-90s | No | Used by OTX, LinkedIn, Roblox. Sitekey = `data-pkey`. Pass `userAgent` for better solve rate. Most expensive but bypasses one of the hardest captchas. |
| `mtcaptcha` | ~$0.003 | ~10-15s | No | Niche but cheap. |
| `friendly` | ~$0.003 | ~10-15s | No | Niche but cheap. |
| `datadome` | ~$0.002 | 10-30s | **YES** | Cookie is IP-bound — proxy mandatory. Auto-fills `captchaUrl` from iframe. After solve, parses returned `Set-Cookie`-format string, calls `context.addCookies()`, reloads. |
| `aws_waf` | ~$0.025 | 30-60s | No | Explicit args required (no clean DOM signal — `captchaUrl`, `sitekey`, `pageUrl`, `apiKey` must be provided). |

### Cost-control settings

- Default `maxWaitSeconds: 180`, `pollIntervalMs: 5000`. First poll waits 15s (typical solve time).
- Set `inject: false` to skip page mutation (just get the token for raw HTTP replay).
- Check `browser_captcha_balance` before bulk runs.

### Workflow — auto-bypass a login page

```
attach(url=login URL)
  → wait_for(text="recaptcha")
  → solve_captcha()            # auto-detect + inject
  → click_text("Login")        # token already in field
```

### Workflow — DataDome interstitial

```
attach(url=target)
  → wait_for(text="captcha-delivery")
  → solve_captcha({
      proxy: {type, address, port, login, password},
      userAgent: "<your UA>"
    })
  # auto-grabs captchaUrl, requests DataDome cookie via your proxy IP,
  # sets cookie, reloads the page
```

---

## Cloudflare Bypass Strategy

CF challenges fall into four categories. Each has a different cheapest path.

| Challenge type | Page signal | Cheapest path | 2nd choice | Notes |
|---|---|---|---|---|
| **Non-interactive** | `cType: 'non-interactive'` in inline script | `browser_solve_cloudflare` — waits + retries; FREE | — | Pure JS-only check; passing fingerprint clears it without any user action |
| **Managed** | `cType: 'managed'` | `browser_solve_cloudflare` — coordinate-click the iframe checkbox (Scrapling pattern); FREE | `browser_solve_captcha(type: "turnstile")` if the cypher escalates ($0.003) | Iframe lives at `https://challenges.cloudflare.com/cdn-cgi/challenge-platform/...`. Click at `(iframe.x + 26-28, iframe.y + 25-27)` with mouse-hold delay 100-200ms. Recursive retry if challenge re-arms |
| **Interactive** | `cType: 'interactive'` | Same as managed; FREE | Same as managed | Operator may need to be present (rotation puzzle, image grid) |
| **Embedded** | `challenges.cloudflare.com/turnstile/v` script tag found in page | `browser_solve_captcha(type: "turnstile")` with sitekey from `data-sitekey` | `browser_solve_cloudflare` iframe-click | This is a site-embedded Turnstile widget (NOT a CF interstitial). Sitekey is public — 2captcha works |

### When Camoufox is needed

`browser_solve_cloudflare` works against ~90% of CF managed challenges from a clean residential IP. The 10% it fails on are typically:
- Chromium-specific fingerprint detectors (CF has tuning that penalizes Chromium harder than Firefox)
- Persistent challenge loops where the orchestrator re-arms despite a passing iframe click
- High-threat-score IPs (hosting ASNs, known VPN exit nodes, scanner ranges)

For Chromium-fingerprint failures, switching `runtime: "camoufox"` clears the wall. **Validated**: ro.co's `cf_chl_opt.cType: 'managed'` interstitial loops indefinitely on Chromium (verified across 3 attempts with fresh profile + new Chrome PID + mouse warmup), but clears in one attempt with Camoufox + iframe-click. The Scrapling-pattern click at `(iframe.x + 27, iframe.y + 26, delay: 100-200ms)` is the canonical implementation.

### Cloudflare solver pseudocode (`cloudflare-solver.ts`)

```
solve(page, depth=0):
  if depth > 4: return false
  ctype = detect(page.content())
  if ctype is null: return true
  if ctype == "non-interactive":
    while page still shows challenge:
      sleep(1000)
    return true
  iframe = page.frame(url=/^https?:\/\/challenges\.cloudflare\.com\/cdn-cgi\/challenge-platform\/.*$/)
  for _ in range(20):
    if iframe is null or not visible: page.wait(500); continue
    box = iframe.frame_element().bounding_box()
    break
  if box is null:
    if page no longer shows challenge: return true
    else: return false
  cx, cy = box.x + randint(26, 28), box.y + randint(25, 27)
  page.mouse.click(cx, cy, delay=randint(100, 200), button="left")
  for _ in range(150):
    if page no longer shows challenge: break
    page.wait(100)
  if page no longer shows challenge: return true
  return solve(page, depth + 1)   # recursive retry
```

---

## Data Persistence

STEALTH is largely session-bound — most state lives in the Chrome process itself (cookies, localStorage, IndexedDB) or in the network-logger's in-memory ring buffer. The on-disk surface is small and operator-controllable.

### File / directory layout

```
stealth-data/
├── server.log              (rotating, structured JSON)
├── snapshots/              (named cookie snapshots, in-memory by default; written here when --persist-snapshots)
│   └── {snapshot-name}.json
├── exports/                (HAR / cookie export targets — written when operator calls export)
│   ├── *.har
│   └── *.cookies.env
├── evidence/               (operator-driven; screenshots and DOM snapshots when path= is provided)
│   ├── *.png
│   └── *.html
└── camoufox-profile/       (persistent Camoufox user-data-dir when runtime=camoufox + persistent=true)
    └── ...
```

### In-memory state (per attach session)

| Store | Type | Purpose |
|---|---|---|
| `networkLog` | ring buffer (default 5000 entries) | All captured requests + responses. Cleared via `network_clear` |
| `wsConnections` | Map<id, WSConnection> | All captured WebSocket connections with frames |
| `cookieSnapshots` | Map<name, Cookie[]> | Named jar snapshots for diffing |
| `interceptQueue` | Map<uuid, PausedRequest> | Currently-paused requests waiting for forward/drop |
| `contexts` | Map<name, BrowserContext> | Named BrowserContexts (default + alice / bob / ...) |
| `blockedRoutes` | Map<contextName, Route> | Per-context resource-block rules |
| `attachManager` | singleton | Current Chrome process handle, CDP connection, init scripts |

### Configuration cascade

CLI args > env vars > config file (`config/default.json`) > built-in defaults.

```
config/default.json
├── browser
│   ├── engine: chromium | firefox | webkit
│   ├── headless: bool
│   ├── executablePath: string
│   ├── args: string[]                  # extra flags merged with STEALTH_CHROME_ARGS
│   └── pool: {min, max, idleTimeout, acquireTimeout}
├── attach
│   ├── chromeBin: string
│   ├── userDataDir: string
│   ├── xvfb: bool
│   └── displayNum: int
├── network
│   ├── logCapacity: int                # ring buffer size
│   └── bodyCaptureMaxKB: int
├── captcha
│   ├── twocaptchaApiKey: string        # from env: TWOCAPTCHA_API_KEY
│   ├── defaultMaxWaitSeconds: int
│   └── defaultPollIntervalMs: int
├── stealth
│   ├── enableHoverFix: bool
│   ├── enableCanvasNoise: bool
│   └── enableAudioJitter: bool
└── camoufox
    ├── enabled: bool
    ├── binPath: string                 # camoufox launcher
    └── persistentProfile: bool
```

---

## Severity & Cost Telemetry

STEALTH logs cost-relevant events so operators can budget anti-bot spend.

| Event | Logged fields | Purpose |
|---|---|---|
| `solve_captcha.success` | `type`, `sitekey`, `taskId`, `cost_usd`, `duration_ms`, `injected` | Track $ burned per captcha type per session |
| `solve_captcha.failure` | `type`, `sitekey`, `cost_usd` (some 2captcha tasks charge even on failure), `error` | Detect provider drift, sitekey breakage |
| `solve_cloudflare.success` | `challenge`, `attempts`, `duration_ms`, `cost_usd: 0` | Confirm the free path is working |
| `solve_cloudflare.failure` | `challenge`, `attempts`, `last_error` | Signal to switch runtime to Camoufox or use 2captcha turnstile |
| `intercept.request_mutated` | `url`, `original_headers`, `override_headers`, `bytes_in`, `bytes_out` | Audit trail for mutations during testing |
| `replay_http.batch_complete` | `count`, `via_browser`, `avg_ms`, `success_rate`, `total_bytes` | IDOR enumeration throughput tracking |
| `attach.spawn` | `pid`, `cdp_port`, `display`, `user_data_dir` | Browser process lifecycle |

### Cost summary view

`browser_health` / a future `browser_session_stats` returns:

```json
{
  "session_uptime_s": 7486,
  "captcha_spend_usd": 0.00598,
  "captcha_solves": {
    "recaptcha_v2": {"count": 2, "cost_usd": 0.00598, "avg_duration_ms": 11034}
  },
  "cloudflare_solves": {
    "managed": {"count": 1, "attempts": 1, "avg_duration_ms": 21324, "cost_usd": 0}
  },
  "intercept_events": {"forwarded": 1, "dropped": 0, "mutated": 1},
  "replay_http_requests": 7,
  "network_log_size": 568
}
```

---

## Integration with Other MCPs

| MCP | How it integrates with STEALTH |
|---|---|
| **VIGIL** | STEALTH's `browser_js_files` (recursive walk) feeds VIGIL's JS monitor with the dynamic-chunk inventory that passive crawlers miss. VIGIL detects a new JS file → STEALTH fetches it via `replay_http`, runs `extract_tokens` and 200+ secret patterns. VIGIL detects a security-header drift → STEALTH navigates to the affected endpoint and verifies the live response. |
| **bbot** | bbot finds subdomains passively; STEALTH validates them with real-Chrome HTTP, captures their login pages, and discovers their JS-only API endpoints. |
| **MIDOR** | When STEALTH's network capture surfaces a `/api/resource/{id}` pattern, MIDOR generates the ID-range enumeration and hands the URL template back to STEALTH for `replay_http` execution. Same session, same cookies, same TLS fingerprint. |
| **SALVO** | STEALTH detects a form (via `form_snapshot`), surfaces the parameter inventory to SALVO; SALVO generates payloads; STEALTH delivers them via `replay_http` or `intercept_forward` mutations. The browser is the delivery surface. |
| **VEIL** | When STEALTH's `replay_http` hits a WAF block, VEIL provides obfuscation/encoding alternatives; STEALTH re-fires with the mutated payload from the same authenticated session. |
| **THORN** | THORN extracts mobile API endpoints from decompiled apps; STEALTH probes them with the real session cookies it captured via human login, identifying SSRF, IDOR, BOLA, and broken-auth on the mobile backend. |
| **TEMPO** | STEALTH's `replay_http` baseline RPS measurements feed TEMPO's race-condition timing. TEMPO orchestrates the single-packet attack; STEALTH delivers it via the authenticated session. |
| **SIGIL** | When STEALTH captures an OAuth redirect or SAML POST via the network log, SIGIL parses the protocol artifacts (state, nonce, JWT, SAML assertion) for protocol-level fuzzing. STEALTH then replays mutated artifacts back through `intercept_forward`. |
| **NIMBUS** | STEALTH's `extract_tokens` + JS secret scanning surfaces cloud credentials; NIMBUS validates the keys (read-only IAM probes) and maps the cloud blast radius. |
| **ORBIT** | STEALTH captures DApp frontend interactions (WS frames to RPC nodes, contract addresses extracted from JS); ORBIT audits the on-chain components STEALTH identifies. |
| **Intel MCP** | Before STEALTH burns a 2captcha solve on a target, it checks Intel MCP for known-easy paths (existing valid session, prior solve token reuse, alternative URL that doesn't gate). |

### Integration examples

**bbot → STEALTH login + cookie capture:**

```python
subdomains = bbot.subdomain_enum(domain="target.example")
for sub in subdomains:
    stealth.browser_navigate(url=f"https://{sub}/login")
    # operator logs in manually
    stealth.browser_wait_for(text="Dashboard")
    cookies = stealth.browser_cookies_get_attached(domain=sub)
    intel.store_credentials(domain=sub, cookies=cookies)
```

**VIGIL JS-diff → STEALTH dynamic chunk fetch:**

```python
changes = vigil.vigil_js_diff(domain="target.example", since="24h")
for change in changes:
    if change["change_type"] == "new_endpoint":
        results = stealth.browser_replay_http(
            urls=[change["diff_json"]["new_endpoint"]],
            concurrency=1
        )
        # results[0].body now contains the live response for the
        # newly-discovered endpoint, fetched with the authenticated session
```

**STEALTH IDOR sweep → MIDOR analysis:**

```python
stealth.browser_attach(url="https://target.example/login")
# operator logs in
results = stealth.browser_replay_http(
    url="https://api.target.example/user/{id}",
    idRange={"from": 1, "to": 5000},
    concurrency=20,
    bodyLimit=2000
)
midor.analyze_idor_responses(results, baseline_user_id=42)
```

**STEALTH WS capture → SIGIL token fuzzing:**

```python
stealth.browser_attach(url="https://app.target.example")
# operator logs in
ws_list = stealth.browser_ws_list()
graphql_ws = next(c for c in ws_list if "graphql" in c["url"])
frames = stealth.browser_ws_detail(id=graphql_ws["id"])
auth_frames = [f for f in frames if "Bearer" in f["payload"]]
sigil.fuzz_jwt_claims(auth_frames[0]["payload"])
```

**VIGIL takeover candidate → STEALTH proof of takeover:**

```python
candidates = vigil.vigil_takeover(mode="candidates")
for c in candidates:
    if c["confidence"] == "confirmed":
        # Navigate the visible browser to the dangling subdomain
        stealth.browser_navigate(url=f"https://{c['subdomain']}")
        stealth.browser_screenshot(path=f"/tmp/{c['subdomain']}-pre.png")
        # — operator can now register the dangling resource manually,
        #   then re-screenshot to prove takeover content control —
```

---

## Dependencies

### Core (required)

| Dependency | Purpose |
|---|---|
| Node.js 20+ | Runtime |
| TypeScript 5+ | Source language |
| `playwright` | Browser automation |
| `playwright-extra` | Plugin system on top of Playwright |
| `puppeteer-extra-plugin-stealth` | ~17 evasion patches (used via playwright-extra) |
| `express` | HTTP API on :7331 |
| `ws` | WebSocket API + MCP stdio bridge |
| `uuid` | Request / context / intercept-item identifiers |
| Chromium (system) | Browser binary — launched via Playwright |
| `xvfb` (system, Linux) | Virtual display for headful stealth on headless servers |

### Optional (capability extensions)

| Dependency | Purpose |
|---|---|
| Camoufox (Python launcher + patched FF binary) | Firefox runtime fallback for CF / fingerprint failures. Install: `pip install camoufox[geoip]` + `python -m camoufox fetch` (~700MB) |
| 2captcha account | Captcha solving. Set `TWOCAPTCHA_API_KEY` env var |
| Residential proxy | DataDome solves; high-threat-score IP avoidance |
| `gzip` (system) | HAR compression at export |
| `cheerio` or DOM-parsing lib | (Not strictly needed — Playwright's eval is sufficient for most parsing) |

### MCP wrapper

`mcp/index.js` is a stdio-to-HTTP bridge: speaks MCP on stdin/stdout, translates each tool call to a `POST localhost:7331/v2/...`. `DEFAULT_TIMEOUT_MS = 240000` (enterprise reCAPTCHA / FunCaptcha solves can take 60s+).

---

## MCP Registration

```python
"stealth": {
    "command": ["node", "/path/to/stealth-browser/mcp/index.js"],
    "env": {
        "STEALTH_SERVER_URL": "http://localhost:7331",
        "STEALTH_CHROME_BIN": "/usr/bin/chromium",
        "STEALTH_USER_DATA_DIR": "/tmp/stealth-chrome-profile",
        "STEALTH_DISPLAY": ":0",
        "STEALTH_XVFB": "true",
        "STEALTH_DEFAULT_RUNTIME": "chromium",
        "STEALTH_CAMOUFOX_PATH": "/home/user/.cache/camoufox/camoufox-bin",
        "STEALTH_NETWORK_RING_SIZE": "5000",
        "STEALTH_BODY_CAPTURE_MAX_KB": "1024",
        "STEALTH_LOG_LEVEL": "info",
        "STEALTH_DEFAULT_TIMEOUT_MS": "240000",
        "TWOCAPTCHA_API_KEY": "",
        "STEALTH_PROXY_URL": "",
        "STEALTH_ENABLE_CANVAS_NOISE": "false",
        "STEALTH_ENABLE_AUDIO_JITTER": "true",
        "STEALTH_ENABLE_HOVER_FIX": "true",
        "STEALTH_HUMAN_MOUSE_DEFAULT": "false",
        "STEALTH_INTERCEPT_BODY_MAX_KB": "10240",
        "STEALTH_HAR_INCLUDE_RESPONSE_BODIES": "true",
        "STEALTH_ATTACH_AUTO_RESPAWN": "true"
    }
}
```

| Env variable | Purpose | Default |
|---|---|---|
| `STEALTH_SERVER_URL` | HTTP server endpoint the MCP wrapper talks to | `http://localhost:7331` |
| `STEALTH_CHROME_BIN` | Path to system Chrome/Chromium binary | autodetect |
| `STEALTH_USER_DATA_DIR` | Persistent profile dir for attached Chrome | `/tmp/stealth-chrome-profile` |
| `STEALTH_DISPLAY` | X display for Xvfb (Linux headful stealth) | `:0` |
| `STEALTH_XVFB` | Launch Xvfb if not already running | `true` |
| `STEALTH_DEFAULT_RUNTIME` | `chromium` or `camoufox` for new attaches | `chromium` |
| `STEALTH_CAMOUFOX_PATH` | Path to Camoufox patched Firefox binary | `${HOME}/.cache/camoufox/camoufox-bin` |
| `STEALTH_NETWORK_RING_SIZE` | Max entries in the network log ring buffer per session | `5000` |
| `STEALTH_BODY_CAPTURE_MAX_KB` | Per-response body size cap for capture | `1024` |
| `STEALTH_LOG_LEVEL` | `trace` / `debug` / `info` / `warn` / `error` | `info` |
| `STEALTH_DEFAULT_TIMEOUT_MS` | Default MCP-call timeout | `240000` |
| `TWOCAPTCHA_API_KEY` | Captcha solver API key | Empty (solver disabled) |
| `STEALTH_PROXY_URL` | Default proxy for new contexts (DataDome solves, etc.) | Empty |
| `STEALTH_ENABLE_CANVAS_NOISE` | Add per-session noise to canvas fingerprint | `false` |
| `STEALTH_ENABLE_AUDIO_JITTER` | Add audio-context buffer entropy | `true` |
| `STEALTH_ENABLE_HOVER_FIX` | Apply `--blink-settings=primaryHoverType=2...` | `true` |
| `STEALTH_HUMAN_MOUSE_DEFAULT` | `human: true` on every click by default | `false` |
| `STEALTH_INTERCEPT_BODY_MAX_KB` | Max body size for intercept buffering | `10240` |
| `STEALTH_HAR_INCLUDE_RESPONSE_BODIES` | Include response bodies in HAR export | `true` |
| `STEALTH_ATTACH_AUTO_RESPAWN` | Auto-respawn Chrome if process dies between calls | `true` |

---

## Build Estimate

| Component | Time | Complexity | Notes |
|---|---|---|---|
| Core HTTP/WS server + MCP wrapper + tool routing | 2-3 days | Medium | Express + WebSocket, MCP stdio bridge, request validation |
| Attach manager (spawn / reuse / CDP / Xvfb) | 3-4 days | Medium-High | Process lifecycle, CDP reconnection, Xvfb interplay, profile management |
| Browser manager (headless pool, session lifecycle) | 2-3 days | Medium | Pool acquisition / release, healthcheck, idle cleanup |
| Stealth flag set + playwright-extra integration | 2 days | Low-Medium | ~70 flags, plugin wiring, hover-fix validation |
| Stealth injector (in-page evasion) | 2-3 days | Medium | Canvas noise, audio jitter, font list spoof, WebRTC pinning |
| Network logger (CDP Network.* binding + ring buffer + body capture) | 3-4 days | Medium-High | Body buffer race conditions, MIME-type-aware capture, large-body truncation |
| Intercept module (Fetch.requestPaused + pending queue) | 3-4 days | Medium-High | Pause/forward/drop state machine, mutation marshalling, response-phase support |
| WS capture + injection (init-script proxy) | 2-3 days | Medium | Proxy at page load, frame mirroring to server, injection via `page.evaluate` |
| Captcha solver (2captcha integration, 9+ types) | 4-5 days | Medium-High | Provider API client, polling, token injection per captcha family, callback walking |
| Cloudflare solver (free iframe-click + recursive retry) | 2-3 days | Medium | Challenge-type detection, iframe bounding box via Playwright frame API, recursion + retry |
| Human mouse (Bezier + jitter + overshoot) | 2 days | Low-Medium | Curve generation, per-step easing, overshoot probability |
| HTTP replay (in-page + cross-origin paths) | 2-3 days | Medium | Same-origin detection, parallel fetch pool, cross-origin server-side fetch with cookie injection |
| JS file discovery (network + DOM + recursive walk) | 2-3 days | Medium | Network log filter, DOM script-tag walk, recursive `import` regex extraction |
| Chain runner (multi-step server-side) | 1-2 days | Low-Medium | Step dispatch table, error handling, returnState marshalling |
| Crawl (in-browser BFS) | 2-3 days | Medium | Queue management, per-page timeout, link extraction, robots.txt parsing |
| Extract (selector-scoped + markdown render + sanitize) | 1-2 days | Low-Medium | Selector resolution, format conversion, prompt-injection sanitization |
| Find-similar (structural similarity scoring) | 1-2 days | Medium | Tag + class + attr + parent + depth scoring algorithm |
| Block-resources (route abort + ad-domain list) | 1 day | Low | Route handler, domain suffix matching, per-context scoping |
| Cookie management (snapshot, diff, export, load) | 2 days | Low-Medium | Snapshot serialization, diff algorithm, env-format parser |
| Token extraction (Slack + future expansion) | 1-2 days | Low | localStorage + window walk + page-source regex |
| Camoufox runtime (subprocess wrapper + Playwright FF) | 3-4 days | Medium-High | Spawn Camoufox via Python sidecar, Playwright Firefox protocol differences, sync/async bridge |
| MCP tool registration (50+ tools) | 1-2 days | Low | Schema definitions, request validation, response shaping |
| Integration tests (per-tool smoke) | 4-5 days | Medium | Local target (httpbin, postman-echo), captcha demo pages, CF-protected target |
| Stealth validation (bot.sannysoft, pixelscan integrations) | 1-2 days | Low | Automated self-test harness against known detectors |
| Cost telemetry + session stats | 1 day | Low | Event log, summary endpoint |
| **Total** | **~9-11 weeks** | | |

### Phased Build Strategy

| Phase | Scope | Time | Standalone usable? |
|---|---|---|---|
| **Phase 1** | Core HTTP server + MCP wrapper + attach manager + ~70 stealth flags + navigate/wait/click/type/screenshot/eval/page_text | 2.5 weeks | Yes — basic stealth browser usable for manual recon |
| **Phase 2** | Network logger + HAR export + cookies (snapshot/diff/get) + multi-context + form_snapshot + extract | 2 weeks | Yes — auth recon + IDOR-light workflows |
| **Phase 3** | Intercept (Burp-style) + WS capture + ws_send + replay_http + chain + find_similar + crawl + block_resources | 2.5 weeks | Yes — full request-mutation + IDOR enumeration + structural recon |
| **Phase 4** | Captcha solver (9+ types) + Cloudflare solver (free path) + human mouse + extract_tokens + js_files (with recursive walk) | 2 weeks | Yes — captcha + CF bypass + secret discovery |
| **Phase 5** | Camoufox runtime + cost telemetry + stealth validation harness + advanced stealth-injector (canvas, audio, WebRTC) | 1.5 weeks | Yes — production-grade stealth + provider fallback |

---

## Open Questions

1. **Camoufox lifecycle inside the Node server.** Camoufox ships as a Python launcher + patched Firefox binary. Driving Camoufox from Node TypeScript means either (a) spawning a Python sidecar that handles browser lifecycle and exposing a thin RPC, or (b) using Playwright Firefox API directly with Camoufox's binary path. Option (a) is more aligned with Camoufox's design (it ships geoip, fingerprint randomization, and humanize logic in Python). Option (b) keeps the server homogeneous. *Recommendation: Start with (a) for v1 — a Python sidecar exposed via local HTTP. Migrate to (b) in a future phase if the sidecar overhead becomes painful. The validated proof-of-concept (PoC in `/home/super/bugbooty/tools/stealth-browser/camoufox/`) uses sidecar.*

2. **CDP vs Marionette feature parity.** Chromium runtime uses CDP for network capture, intercept, and WS proxying. Firefox/Camoufox uses Marionette — which doesn't have CDP's equivalents for `Fetch.requestPaused` or `Network.responseReceivedExtraInfo`. Playwright papers over some of this. Should STEALTH (a) silently degrade CDP-only features on Camoufox, (b) reject CDP-only calls with a clear error, or (c) implement Marionette-equivalent paths where possible? *Recommendation: (b) for v1 — clear error like "browser_intercept_enable requires runtime=chromium". (c) for Phase 5+ as time permits. The matrix of "which tool works on which runtime" should be in `/v2/health`.*

3. **Network log capacity and body-size policy.** A heavy page (Shopify, GitHub) can produce 500+ requests with bodies. Default `STEALTH_NETWORK_RING_SIZE = 5000` and `STEALTH_BODY_CAPTURE_MAX_KB = 1024` are sensible but operator preference varies. *Recommendation: Per-request override via a future `network_capture_config` tool. Body capture should default to OFF for `Content-Type: image/*` and `application/octet-stream` to avoid memory blowup on file-heavy pages.*

4. **Intercept on non-default contexts.** Playwright's `route()` is per-context. Current implementation restricts intercept to default context. Should named-context intercept be added? *Recommendation: Yes, in Phase 3. The API would gain a `context: "alice"` field on `intercept_enable`. Use case: intercept on user-A's session while user-B's session runs cleanly.*

5. **Captcha cost ceiling per session.** Operators occasionally run flows that solve 10+ captchas accidentally (e.g., a CF managed challenge that doesn't actually require a click, but `solve_captcha` is called anyway). *Recommendation: Add `STEALTH_CAPTCHA_SESSION_BUDGET_USD` env var. Solver checks running spend before each call and refuses if budget would be exceeded. Operator overrides via explicit `force_over_budget: true` per call.*

6. **Camoufox profile reuse.** Camoufox's anti-fingerprint relies partly on rotating identity per session (random hardwareConcurrency, screen size, fonts). Should STEALTH persist Camoufox profiles, rotate them, or always start fresh? *Recommendation: Three modes — `ephemeral` (default; new identity per attach), `persistent` (one profile pinned, builds reputation), `rotating` (one of N pinned profiles, round-robin). Operator-selected.*

7. **MCP wrapper timeout policy.** `DEFAULT_TIMEOUT_MS = 240000` accommodates enterprise reCAPTCHA / FunCaptcha. But routine calls finish in <2s. A long-running `solve_captcha` blocks the MCP channel for that entire window. *Recommendation: Operator-side cancellation via a future `cancel_pending` tool that takes a request UUID. Also, `solve_captcha` should optionally return immediately with a `taskId` that the operator can poll via `solve_captcha_status({taskId})`.*

8. **Stealth flag drift across Chromium versions.** Chromium bumps version every 4 weeks. The ~70 stealth flags occasionally break (renamed, removed, behavior change). *Recommendation: Run a weekly CI job that launches a clean Chromium with the flag set and validates against `bot.sannysoft.com` + `pixelscan.net`. Open a PR automatically when a flag stops working. Pin tested Chromium version per release until validated.*

9. **WebSocket capture overhead.** The init-script WS proxy intercepts every `WebSocket` constructor call on every page. On WS-heavy pages (Slack, Discord, GitHub Actions live logs) this can produce 1000+ frames/minute. *Recommendation: Add per-session WS-capture-enabled flag (default ON). Operator can disable with `STEALTH_WS_CAPTURE=false` or via a tool. Also add `STEALTH_WS_FRAME_BUFFER_PER_CONN = 10000` cap.*

10. **HAR export with multi-context.** HAR is a per-page format. When operator has alice + bob contexts open, `har_export` currently dumps the default context only. *Recommendation: Add `context` param to `har_export`. Default = default context. Operator can request `context: "alice"` or `context: "all"` (concatenated).*

11. **Stealth on macOS / Windows hosts.** Server is Linux + Xvfb-first. Xvfb is Linux-only. macOS operators want headful stealth on their actual display. *Recommendation: On non-Linux, skip Xvfb and use the real display. Document that the operator must not steal mouse focus during human-mouse calls. (Practically: the Camoufox demo's "I moved the mouse, my bad" interaction confirmed the operator pitfall.)*

12. **Auth0 / SSO universal-login flows.** Some targets (validated: ro.co) gate signup through Auth0 universal-login that only supports login, not signup-with-password — registration happens in a multi-step quiz funnel that requires real-world data the operator may not be willing/able to fabricate. STEALTH's job stops at "render the form, fill what the operator wants filled." *Recommendation: Add a `--pause-at-form` mode to `chain` for human-in-the-loop: the chain fills as far as the operator-supplied data allows, then idles, surfacing the next required field. Operator decides whether to push further.*

13. **Cookie diffing semantics.** `cookies_diff` returns `added` / `removed` / `changed`. But a cookie's `expires` field changing from 0 (session) to a future timestamp (persistent) is functionally significant — should that be `changed`? Currently it is. *Recommendation: Add a `semantic: bool` flag — when true, ignore expires/maxAge changes that don't change value/path/domain/httpOnly/secure/sameSite. Default false to preserve current behavior.*

14. **Replay_http rate limiting.** `concurrency: 50` can blast a target with 5000+ requests/minute and trigger WAF/rate-limit. Operator should set this consciously. *Recommendation: Add `STEALTH_REPLAY_HTTP_MAX_CONCURRENCY` (default 50) and `STEALTH_REPLAY_HTTP_DEFAULT_DELAY_MS` (default 0) env caps. Default `concurrency` should drop to 10. Warn at 20+.*

15. **Persistence of intercept rules across attach restarts.** When Chrome dies and respawns (`STEALTH_ATTACH_AUTO_RESPAWN=true`), intercept rules currently don't persist. *Recommendation: Optional — serialize intercept rules to `stealth-data/intercept-rules.json` on every change, restore on respawn. Default OFF since most operators want a clean slate after Chrome dies.*

16. **Notification on captcha solve / intercept events.** Should STEALTH push events to a webhook (Slack/Discord) for high-cost operations? *Recommendation: Out of scope for v1. If operators want this, it can be a future `event-stream` MCP tool that yields server-sent-events. Pairs naturally with VIGIL's notification infrastructure.*

17. **Test harness against captcha demo pages.** The codebase needs regression tests against captcha solvers. But demo pages (2captcha.com/demo/*) are external and occasionally change DOM. *Recommendation: Maintain a local snapshot of canonical demo pages in `test/fixtures/`. Run primary tests against live demo pages (CI-only, $-cost budgeted), regression tests against fixtures. Skip live-demo tests by default.*

18. **Cloudflare interstitial sitekey extraction.** The free `solve_cloudflare` works via iframe coordinate-click. The paid 2captcha turnstile path works only when a sitekey is publicly available. CF interstitials hide the sitekey inside the orchestrator script (`/cdn-cgi/challenge-platform/h/*/orchestrate/chl_page/v1`). Should STEALTH attempt to extract the sitekey by hooking `turnstile.render` before the orchestrator runs? *Recommendation: Phase 4+. Hooking `turnstile.render` from an `addInitScript` (Playwright) or `evaluateOnNewDocument` (CDP) captures the sitekey + action + cdata as the orchestrator calls render. Then 2captcha's turnstile task can solve. Useful when iframe-click recursion hits the max-depth fallback.*

19. **Operator-facing safety: form auto-fill across financial / medical targets.** STEALTH's tooling can drive any form. Operators may inadvertently submit fabricated PII to regulated services (banks, healthcare, ID verification) where automation crosses into fraud territory. *Recommendation: A future `STEALTH_KYC_GUARD=true` mode that detects KYC-style forms (SSN field, DOB + ID upload field, financial-institution domain patterns) and pauses with a confirmation prompt before submission. Operator can disable per-call. Not a moralism; a sharp-tool safeguard.*

20. **MCP-to-MCP intercept handoff.** When VIGIL detects a change worth verifying live, STEALTH currently has to be called as a separate MCP. Should there be a direct STEALTH-to-VIGIL "share state" channel? *Recommendation: Out of scope for v1 — that's coordination infra. For now, the integration is via the consumer (Claude Code) wiring both MCPs into the same conversation.*

---

## Appendix A: Validated Demo Runs

These are real, reproduced runs from the development environment, with the exact tool outputs that proved each capability. All against authorized targets (httpbin, postman-echo, public demo pages, in-scope bounty programs, or the operator's own test targets).

### A.1 — Stealth fingerprint validation

```js
// browser_eval_js on a fresh attach:
{
  webdriver: false,         // critical — passes #1 detector
  hoverHover: true,         // matchMedia('(hover:hover)') returns true on Linux
  plugins: 5,               // non-zero count (mimetypes registered)
  ua: "Mozilla/5.0 (X11; Linux x86_64) ... Chrome/144.0.0.0 ...",
  vendor: "Google Inc.",
  platform: "Linux x86_64"
}
```

### A.2 — Burp-style intercept with header injection

```
intercept_enable({direction: "request", urlContains: "httpbin.org/headers"})
  → page fires fetch('/headers')
  → intercept_status returns paused request UUID
  → intercept_forward({id, headers: {..., "x-injected-by": "stealth-poc", "x-original-ip": "1.2.3.4"}})
  → httpbin echo response shows both injected headers in the response body
```

### A.3 — WebSocket capture + server-side injection

```
Page opens wss://ws.postman-echo.com/raw
Page sends {"op": "hello", "from": "page-js"}     ← captured: direction=out, frame 1
Server echoes back the hello                      ← captured: direction=in, frame 2
ws_send({urlContains: "postman-echo", payload: '{"op":"inject"}'})
                                                  ← captured: direction=out, frame 3
Server echoes back the inject                     ← captured: direction=in, frame 4
```

### A.4 — Multi-context cookie isolation

```
context_create("alice") → window opens
context_create("bob") → window opens
context_navigate("alice", "https://httpbin.org/cookies/set?user=alice&role=admin")
context_navigate("bob",   "https://httpbin.org/cookies/set?user=bob&role=member")
context_cookies("alice", domain: "httpbin.org") → [{user: alice, role: admin}]
context_cookies("bob",   domain: "httpbin.org") → [{user: bob, role: member}]
context_cookies("default", domain: "httpbin.org") → unchanged (3rd jar)
```

### A.5 — Captcha solve (2captcha reCAPTCHA v2)

```
Target: https://2captcha.com/demo/recaptcha-v2
sitekey: 6LfD3PIbAAAAAJs_eEHvoOl75_83eXSqpPSRFJ_u
solve_captcha() (no args, full auto-detect)
  → taskId 82679927215, cost $0.00299, duration 10845ms, injected: true
  → 633-char token landed in #g-recaptcha-response
  → click_text("Check")
  → page response: "Captcha is passed successfully!"
                   {success: true, challenge_ts: "...", hostname: "2captcha.com"}
```

### A.6 — Cloudflare free solver (Camoufox)

```
Target: https://ro.co (managed CF challenge)
runtime: camoufox
solve_cloudflare()
  → cf_detected, challenge: "managed"
  → cf_click, x: 837.98, y: 581.45
  → cf_solved (one attempt, 21 seconds, $0.00)
  → real ro.co page now rendered (title: "Ro - Weight loss, better sex, ...")
```

### A.7 — JS files recursive discovery

```
Target: https://www.shopify.com
js_files() (no recursion)
  → count: 58
  → 57 from cdn.shopify.com (dynamic chunks: chunk-FFM7ASLP, entry.client, PricingData, SiteData, humanSignal, deviceSignal, ...)
  → 1 from googletagmanager.com
  → sources: network + preload + html
```

### A.8 — Chain (6 ops in one round-trip)

```
chain({steps: [
  {navigate: {url: "https://hackerone.com/shopify/policy_scopes"}},
  {waitFor: {text: "Scope", timeout: 15000}},
  {sleep: {ms: 1500}},
  {scroll: {to: "bottom"}},
  {sleep: {ms: 800}},
  {returnState: {url: true, title: true, text: true, textLimit: 3000}}
]})
  → 6 steps complete in 4903ms, single MCP call
  → state.text: full Shopify in-scope asset list (29 assets) returned inline
```

### A.9 — replay_http for bulk requests

```
Target: https://www.shopify.com server-side path
replay_http({urls: [...], forceServerSide: true, concurrency: 4})
  → 200 OK on /free-trial, 381,422 bytes
  → 200 OK on /about, 474,230 bytes
  → captured set-cookie: _shopify_essential_, _shopify_s, _shopify_y, ... (Cloudflare-injected)
```

---

## Appendix B: Comparable Tools & Differentiation

| Tool | What it does | How STEALTH differs |
|---|---|---|
| **Burp Suite Pro** | HTTP proxy + repeater + intruder + scanner | STEALTH is in-process — no certificate trust, no proxy chain, no port forwarding. Burp wins for serious fuzzing (Intruder is a real engine); STEALTH wins for live-session-bound mutation, IDOR enumeration with cookies, and parallel multi-user flows. **Complementary**: HAR export bridges the two. |
| **Caido** | Modern Burp alternative | Same axis as Burp. STEALTH's request_replay covers Caido's Replay use case from within an authenticated browser session. |
| **Playwright (vanilla)** | Browser automation library | STEALTH is Playwright + stealth flags + MCP wrapper + captcha + CF solver + intercept + WS proxy + IDOR replay. Playwright alone gives you driving; STEALTH gives you the entire ecosystem around driving. |
| **playwright-extra + stealth plugin** | Stealth evasions on top of Playwright | STEALTH uses this internally as Layer 3. Without the MCP wrapper and the rest of the stack, it's just browser automation. |
| **Camoufox** | Patched Firefox for anti-detection | STEALTH integrates Camoufox as a fallback runtime. Camoufox alone is a browser; STEALTH gives it the tool layer. |
| **Scrapling** | Web scraping with stealth | Scrapling's CF iframe-click pattern is the canonical implementation STEALTH adopted for `solve_cloudflare`. Scrapling is scraping-focused (response object, selector API); STEALTH is recon/exploit-focused (network capture, intercept, IDOR, WS). |
| **Selenium / undetected-chromedriver** | Browser automation with bot evasion | Older generation of stealth tooling. STEALTH's flag set + playwright-extra plugin set is more current. |
| **DrissionPage** | Hybrid HTTP + browser automation | Closest in philosophy to STEALTH's "browser for auth, HTTP for bulk." STEALTH adds intercept, WS capture, and MCP integration. |
| **2captcha standalone clients** | Captcha solving | STEALTH integrates 2captcha but adds token injection, callback firing, and cost telemetry. The integration is the value. |
| **FlareSolverr** | CF bypass proxy | Single-purpose: clear CF, return HTML/cookies. STEALTH does that as one of 50+ tools, plus drives the post-CF session. FlareSolverr is a building block STEALTH replaces. |
| **MITMProxy** | TLS-aware MITM proxy | Different model — STEALTH is in-browser, MITMProxy is on-wire. MITMProxy wins for traffic STEALTH can't see (native mobile apps, embedded systems). |

---

## Appendix C: Common Workflows

### C.1 — Auth flow recon (what cookies does login set?)

```
attach → navigate(login URL) → cookies_snapshot("pre")
  → operator does login (or chain drives it) → wait_for(text="Dashboard")
  → cookies_diff("pre") → har_export
```

### C.2 — IDOR / BOLA across two users

```
context_create("alice") → context_navigate("alice", login URL) → operator logs in
context_create("bob")   → context_navigate("bob",   login URL) → operator logs in
  → in alice context, capture an authed request via network_query
  → replay that exact request inside bob's context (replay_http
     with context-scoped fetch) → compare responses
```

### C.3 — Live request mutation (no Burp needed)

```
intercept_enable(direction="request", urlContains="/api/transfer", method="POST")
  → operator clicks "Send" → intercept_status to find pending id
  → intercept_forward(id, body=<mutated JSON>) → observe response
```

### C.4 — WebSocket subscription hijack

```
ws_list → pick the GraphQL/realtime ws
  → ws_send(urlContains="/graphql-ws", payload='{"type":"subscribe","payload":{...}}')
  → ws_frames(direction="in", contains="data") to read leaked events
```

### C.5 — Stealing HttpOnly session cookie evidence

```
cookies_get_attached(domain=".target.com") → look for session cookie value
  → extract_tokens for OAuth/Slack bearers as a bonus pass
```

### C.6 — Fingerprint + token capture for offline replay

```
har_export → save to disk → import into Burp/Repeater for fuzzing,
  then come back here for visual confirm via screenshot.
```

### C.7 — Captcha auto-bypass on a login page

```
attach(url=login URL) → wait_for(text="recaptcha")
  → solve_captcha()                     # auto-detect + inject
  → click_text("Login") / form_submit   # token already in field
```

### C.8 — DataDome interstitial

```
attach(url=target) → wait_for(text="captcha-delivery")
  → solve_captcha({proxy:{type,address,port,login,password}, userAgent:"<your UA>"})
  # auto-grabs captchaUrl, requests DataDome cookie via your proxy IP,
  # sets cookie, reloads
```

### C.9 — Bulk IDOR enumeration

```
attach → operator logs in → wait_for("Dashboard")
  → replay_http({url: "https://target/api/user/{id}",
                 idRange: {from: 1, to: 5000},
                 concurrency: 20,
                 bodyLimit: 2000})
  → results[].body inspected for response divergence (size, status, key presence)
```

### C.10 — CF-walled target via Camoufox

```
attach({runtime: "camoufox", url: "https://target.example"})
  → solve_cloudflare()                  # iframe coord-click, FREE
  → wait_for(text="<real page marker>")
  → continue with rest of recon
```

---

## Appendix D: Notes & Gotchas

- **`browser_type` vs `browser_keyboard_type`**: try `browser_type` first. If a React/Vue input ignores the programmatic value (validation doesn't fire, submit button stays disabled), switch to `browser_keyboard_type`.
- **Screenshots on full page**: always pass `path: "/tmp/foo.png"` — without it, base64 inflates the MCP response and may truncate.
- **Snapshots are in-memory**: cookie snapshots vanish on server restart. Use `cookies_export_file` for persistence.
- **Intercept is default-context only (v1)**: if working in a named context, intercept won't see those requests. Phase 3 adds per-context intercept.
- **`network_query` / `har` are append-only logs**: clear with `network_clear` between test cases for clean diffs.
- **`block_resources` must be OFF before screenshots**: blocked images render blank.
- **`xvfb-run` is required for stealth headful on Linux servers**: pure headless trips many fingerprint checks (audio context, font detection, hover queries).
- **Camoufox + persistent profile**: identity becomes pinned. Don't carry one profile across multiple targets unless you intend the identity to be shared.
- **2captcha balance can disappear silently**: bulk runs without `captcha_balance` precheck can stall mid-flow. Always check before a batch.
- **CF managed challenge from a high-threat IP**: even Camoufox + iframe-click can fail. Switch to a residential proxy before assuming the solver is broken.
