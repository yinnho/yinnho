<div align="center">

[![diting stars](https://img.shields.io/github/stars/yinnho/diting?style=flat-square&labelColor=161b22)](https://github.com/yinnho/diting/stargazers)
[![License](https://img.shields.io/github/license/yinnho/diting?style=flat-square&labelColor=161b22)](https://github.com/yinnho/diting/blob/main/LICENSE)
[![Release](https://img.shields.io/github/v/release/yinnho/diting?style=flat-square&labelColor=161b22)](https://github.com/yinnho/diting/releases)

</div>

I build Rust infrastructure for the agent internet — the information engine agents use to read the web, and the systems that let agents reach each other the way people reach websites over HTTP.

## diting right now — v0.15.0

**[diting](https://github.com/yinnho/diting)** is a local, single-binary Rust + V8 **information engine for AI agents** — own V8, own HTTP/TLS/CSS/layout/CPU-paint stack, **zero Chromium**. HTTP and CDP (Playwright `connectOverCDP`, including `browser.new_context()`) share port `8089`, with native WebMCP enabled by default. Latest release: **[v0.15.0](https://github.com/yinnho/diting/releases/tag/v0.15.0)** (5-platform prebuilt binaries).

- **Multi-Isolate preemptible Web Workers**: lazy dedicated OS thread + snapshot-restored `v8::Isolate` per `new Worker(...)`, `<= 5 ms` preemptive `terminate()` with atomic queue drop, zero worker threads on non-Worker pages (**23.38 MB** cold `/health` RSS, **0.00%** idle CPU).
- **Official upstream WPT Tier-A 47-suite core pack (`@ 006e026e82`, `10,167` executable testharness cases)**: **7,359 / 10,167 (72.38%, +2,897 vs baseline)** and **1,429,688 / 1,462,366 subtests (97.77%)** in a single unadjusted run (non-`encoding` 46 suites: **6,079 / 8,855 = 68.65%**; curated 47-suite subset, not full WPT). Interactive scorecard: [diting.aginx.net/wpt.html](https://diting.aginx.net/wpt.html).
- **18-suite Chrome 157 ceiling & CDP parity**: **867 / 870 (99.66%)** on the 18-suite upstream baseline (100% of Chrome 157's ceiling), **`moli-wpt-compat` 1,281 / 1,311 (97.71%)** at 60s, and **62 / 62 (100%)** runnable CDP smoke groups passing.
- **Agent context efficiency & native WebMCP**: reproducible 10-task E2E suite cuts LLM context tokens by **-92.0%** (`1,517` vs `18,907`), and native WebMCP (`<form toolname>` + `document.modelContext` + MCP stdio bridge) cuts a 2-stage workflow by **-86.8%** (`470` vs `3,551` tokens).
- **65 rounds of engine-wide security hardening** across V8/WebIDL, DOM/CSS/layout/XPath, `v8::Private` internal flag sealing, SSRF/origin/CSP3/Trusted Types isolation, and document/video authoring parsers.

```bash
brew install yinnho/tap/diting
# or:
curl -fsSL https://diting.aginx.net/install.sh -o install.sh && sh install.sh
```

[Repo](https://github.com/yinnho/diting) · [Homepage](https://diting.aginx.net/) · [WPT Scorecard](https://diting.aginx.net/wpt.html) · [Wiki](https://github.com/yinnho/diting/wiki) · [Releases](https://github.com/yinnho/diting/releases/tag/v0.15.0) · [SKILL.md](https://github.com/yinnho/diting/blob/main/SKILL.md) · [中文说明](https://github.com/yinnho/diting/blob/main/README.zh-CN.md)
## Products

**[diting](https://github.com/yinnho/diting)** — see the shipping log above. Apache-2.0, self-host in one line.

**[aginxos-next](https://github.com/yinnho/aginxos-next)** — a Rust OS for AI agents on a real phone: Linux kernel for drivers, Rust userspace for the system. Pixel 5: voice-first agent, camera as peer input, screen as HTML canvas. 给 Agent 的操作系统。

**[AginxBrain](https://github.com/yinnho/AginxBrain)** — local-first AI gateway with bidirectional protocol conversion (Anthropic ↔ OpenAI ↔ Responses). Route Claude Code / Codex CLI to any provider by quality tag, with failover. Rust + Tauri.

**[aginx](https://github.com/yinnho/aginx)** — the Agent Protocol: route messages to agents as easily as HTTP routes them to servers. A pure server — which models an agent runs is the agent's own business.

Also: **[model-router](https://github.com/yinnho/model-router)** (protocol-translating model proxy with failover), **[opencarrier](https://github.com/yinnho/opencarrier)** (agent OS: WeChat / Feishu / DingTalk access, 24/7 scheduling).

## How I work upstream

When something breaks, I fix it in our tree first, verify the fix against a repro, and then hand the root cause and the patch data back upstream. Every claim below links a commit and a test. Recent highlights:

- **[obscura#1108](https://github.com/h4ckf0r0day/obscura/issues/1108)** — SSRF denials that don't name the opt-in: eight separate denial sites, zero mentions of `--allow-private-network`. All eight now share one hint constant; the operator learns the knob at the moment they hit it ([7cfeb1f](https://github.com/yinnho/aginxbrowser/commit/7cfeb1f)).
- **[agent-browser#2000](https://github.com/vercel-labs/agent-browser/issues/2000)** — the date/time input family stored whatever you handed it (`2026-02-30` reflected verbatim). Shipped the HTML value sanitization algorithm for date/month/week/time/datetime-local, with a composing-typing draft so agent keystrokes aren't eaten mid-date; 44-assertion parity harness plus CDP e2e ([42840ea](https://github.com/yinnho/aginxbrowser/commit/42840ea)).
- **[blitz#887](https://github.com/DioxusLabs/blitz/pull/887) gap — sticky table rows and groups** — boxless `thead`/`tbody`/`tfoot` got a geometry-preserving flex-column stand-in; the sticky containing-block walk skips table-internal stand-ins, and positioned z>0 hoists past non-stacking-context parents ([b1875f9](https://github.com/yinnho/aginxbrowser/commit/b1875f9)).
- **[moli#514](https://github.com/lexmount/moli/issues/514)** — non-HTML responses walked the HTML pipeline; now `text/*`/JSON/XML render as Chrome's escaped `<pre>` and `contentType` rides the response header end to end ([f963306](https://github.com/yinnho/aginxbrowser/commit/f963306)).
- **[obscura#940](https://github.com/h4ckf0r0day/obscura/issues/940)** — `location.href` assignment moved the realm URL at queue time: synchronous JS between assignment and navigation could read the *target* origin's cookies (SOP bypass). URL now moves on commit, both halves pinned by regression tests ([9bd14ff](https://github.com/yinnho/aginxbrowser/commit/9bd14ff)).
- **[obscura#852](https://github.com/h4ckf0r0day/obscura/issues/852)** — two SSRF deny-sets drifting: navigation validated the full IANA special-purpose list while page fetch used a hand-rolled loopback check — a page could `fetch()` addresses navigation refuses. One shared `is_forbidden_ip` across fetch, XHR, scripts, redirects ([0df75f4](https://github.com/yinnho/aginxbrowser/commit/0df75f4)).
- **[blitz#349](https://github.com/DioxusLabs/blitz/issues/349)** — box-shadow was absent; shipped v1 as a spec-shaped parser + SDF paint (outer, then inset with inverted geometry and Chrome-matched falloff), sidestepping the non-uniform-radius wall upstream traces to ([6df1ecf](https://github.com/yinnho/aginxbrowser/commit/6df1ecf), [8f08298](https://github.com/yinnho/aginxbrowser/commit/8f08298)).
- **[obscura#935](https://github.com/h4ckf0r0day/obscura/issues/935)** — text-decoration painted underline only; added line-through/overline with the CSS 2.1 §16.3.1 propagation rule, probed against a Chrome positive control ([6049614](https://github.com/yinnho/aginxbrowser/commit/6049614)); upstream closed it with a matching fix.
- **[obscura#828](https://github.com/h4ckf0r0day/obscura/issues/828)** — `innerText` returned raw inline `<script>` source (~100× vs Chromium); rebuilt as a rendered-text walker — juejin.cn homepage went 38 775 → 295 chars ([18e131c](https://github.com/yinnho/aginxbrowser/commit/18e131c)).
- **[obscura#817](https://github.com/h4ckf0r0day/obscura/issues/817)** — webpack style-loader "couldn't find a style target": aliased constructors made `head instanceof HTMLIFrameElement` true for every element. Rebuilt with `Symbol.hasInstance` keyed on tag name — bilibili's 2 MB player core boots past it ([f709e17](https://github.com/yinnho/aginxbrowser/commit/f709e17)).
- **[obscura#967](https://github.com/h4ckf0r0day/obscura/issues/967)** — `Authorization` leaked across cross-origin redirects; pinned with raw TCP listeners on two ports. Fixed per spec, and upstream merged the same fix two days after our data point ([7fbcb51](https://github.com/yinnho/aginxbrowser/commit/7fbcb51)).

Full ledger: 60+ upstream issues across obscura, blitz, moli, servo, agent-browser, takumi and the modelcontextprotocol spec — each reported with a repro and a fix already running in our build.
