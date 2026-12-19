<div align="center">

<img src="assets/webmcp-deverlopers.png" width="120" alt="WebMCP Logo" style="border-radius: 22px;" />

# Awesome WebMCP

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![WebMCP](https://img.shields.io/badge/WebMCP-Agent_Native_Web-blueviolet?style=flat-square&logo=google-chrome&logoColor=white)](https://webmachinelearning.github.io/webmcp)
[![Chrome 146+](https://img.shields.io/badge/Chrome-146%2B_Early_Preview-4285F4?style=flat-square&logo=googlechrome&logoColor=white)](https://developer.chrome.com/blog/webmcp-epp)
[![r/WebMCP_Developers](https://img.shields.io/badge/Reddit-r%2FWebMCP__Developers-FF4500?style=flat-square&logo=reddit&logoColor=white)](https://www.reddit.com/r/WebMCP_Developers/)

**The browser standard that lets any website expose structured JavaScript tools directly to in-browser AI agents via `navigator.modelContext`.**

</div>

---

## 📋 Contents

- [📜 Official Specs & Documentation](#-official-specs--documentation)
- [🚀 Getting Started & Browser Setup](#-getting-started--browser-setup)
- [📖 Tutorials & Hands-On Guides](#-tutorials--hands-on-guides)
- [📦 Libraries, SDKs & Polyfills](#-libraries-sdks--polyfills)
- [🎮 Demos & Example Projects](#-demos--example-projects)
- [🔧 Developer Tools & Utilities](#-developer-tools--utilities)
- [🧪 Benchmarks & Evaluation](#-benchmarks--evaluation)
- [🎬 Videos & Talks](#-videos--talks)
- [📝 Articles & Best Practices](#-articles--best-practices)
- [👥 Community & Contributing](#-community--contributing)
- [🔗 Related: MCP Ecosystem](#-related-mcp-ecosystem)

---

## 📜 Official Specs & Documentation

**The authoritative sources. Read these first.**

- [WebMCP Spec (W3C Community Group Draft)](https://webmachinelearning.github.io/webmcp) - Full IDL, tool registration, schemas, and security model.
- [WebMCP GitHub Repo](https://github.com/webmachinelearning/webmcp) - Spec source, issues, and the declarative explainer PR.
- [Awesome WebMCP (Official)](https://github.com/webmachinelearning/awesome-webmcp) - Curated list maintained by the Web Machine Learning Community Group.
- [Chrome Early Preview Announcement](https://developer.chrome.com/blog/webmcp-epp) - How WebMCP fits into Chrome 146+.
- [Chrome WebMCP Usage Guide](https://developer.chrome.com/blog/webmcp-mcp-usage) - Agent integration details and practical usage patterns.
- [Model Context Protocol (MCP) Core Spec](https://modelcontextprotocol.io/specification/latest) - The server-side counterpart that WebMCP brings to the browser.

---

## 🚀 Getting Started & Browser Setup

**Enable WebMCP first to start experimenting.**

### Browser Flags

- **Chrome Canary / Beta 146+** - Navigate to `chrome://flags`, search **"WebMCP for testing"** (or "Experimental Web Platform features"), enable, and restart.

### Essential Extensions

- [Model Context Tool Inspector](https://chromewebstore.google.com/detail/model-context-tool-inspec/gbpdfapgefenggkahomfgkhfehlcenpd) - Official GoogleChromeLabs tool for debugging schemas, testing tool calls, and visualizing registered tools. Part of [GoogleChromeLabs/webmcp-tools](https://github.com/GoogleChromeLabs/webmcp-tools).
- [MCP-B Chrome Extension](https://chromewebstore.google.com/detail/mcp-b-extension/daohopfhkdelnpemnhlekblhnikhdhfa) - Bridges desktop MCP agents with in-browser WebMCP tools + polyfill support.
- [Deputy](https://chromewebstore.google.com/detail/deputy/ofcadhlipiciahelmcjofblnjhmjoepm) - Retrofits WebMCP onto sites that never adopted it: annotates a page's own forms with the declarative attributes so Chromium generates the schemas, builds tools from ARIA widgets where there is no form, and serves them to any MCP client from your logged-in Chrome. Open source at [zraisan/deputy](https://github.com/zraisan/deputy).

---

## 📖 Tutorials & Hands-On Guides

**Step-by-step walkthroughs covering both the Declarative API (HTML attributes) and the Imperative API (`navigator.modelContext.registerTool`).**

- [MCP-B Tutorials](https://docs.mcp-b.ai/tutorials) - Best practical series: vanilla HTML, React (`useWebMCP` hook), native Chrome preview, desktop agent relay.
- [Codely: What is WebMCP and How to Use It](https://codely.com/en/blog/what-is-webmcp-and-how-to-use-it) - Excellent declarative + imperative breakdown with real-site examples.
- [BetterStack Complete Guide](https://betterstack.com/community/guides/ai/webmcp-ai-web/) - Deep dive with a flight-booking example app.
- [MCP-B How-To Guides](https://docs.mcp-b.ai/how-to) - Adoption strategies, existing app integration, runtimes (native vs polyfill vs global).

- [WebMCP action examples](https://github.com/raghav453/webmcp-action-examples) - Runnable JavaScript examples with validated fictional-data handlers, human-reviewed local drafts, lifecycle cleanup, automated tests and explicit native/polyfill compatibility notes.

---

## 📦 Libraries, SDKs & Polyfills

**Production-ready helpers so you don't reinvent the wheel.**

### MCP-B Ecosystem

The official companion library suite for WebMCP.

- [MCP-B Documentation](https://docs.mcp-b.ai/) - Polyfill, types, React hooks, transports, and iframe bridging.
- [MCP-B npm Packages](https://github.com/WebMCP-org/npm-packages) - Source for all packages: `@mcp-b/webmcp-polyfill`, `@mcp-b/webmcp-types`, `usewebmcp`, `@mcp-b/global`.

### Standalone Libraries

- [agentk](https://github.com/stevysmith/agentk) - Command palette (cmdk fork) that exposes your app's capabilities as JSON Schema tools: it auto-generates their forms for humans and registers the same catalog via `navigator.modelContext` for in-browser agents, with an optional human-in-the-loop agent mode (Anthropic, OpenAI, or Gemini). npm `@stevysmith/agentk`, [live demo](https://agentk.stacktr.ee).
- [Persona](https://github.com/runtypelabs/persona) - The world's first WebMCP-native AI chat UI. A framework-agnostic (vanilla JS), MIT-licensed chat widget you drop into any existing site — React, Vue, a legacy CMS, or static HTML — that discovers and executes WebMCP tools on the parent page, so you can build "copilot" experiences by hooking into your app's existing functionality instead of standing up bespoke agent APIs. Config-driven theming, built-in polyfills. npm `@runtypelabs/persona`, [live demo](https://www.persona-chat.dev/webmcp-slides.html).
- [simple-webmcp](https://github.com/emingure/simple-webmcp) - Turns existing JS/TS functions into callable WebMCP tools with `webmcp(fn)`, avoiding a separate tool layer while supporting schema patching, React lifecycle helpers, and execution hooks for approvals, HITL flows, and analytics. npm `simple-webmcp`, [docs](https://emingure.github.io/simple-webmcp/) · [demo](https://emingure.github.io/simple-webmcp/demo/).
- [Signett](https://github.com/signettai/signett) - TypeScript SDK for exposing existing application functions as production-ready native WebMCP tools. Adds schema validation, application context, authorization, human confirmation, idempotency, operation journaling, recovery, verification, testing, and observability. npm `signett`, [docs](https://signett.ai).
- [webmcp-react](https://github.com/MCPCat/webmcp-react) - React hooks for exposing typed tools via `navigator.modelContext`. Zod-first schemas, built-in polyfill, SSR-compatible (Next.js/Remix), and StrictMode-safe with reactive execution state tracking.
- [webmcp-kit](https://github.com/victorhuangwq/webmcp-kit) - Zod-typed tool definitions, ideal for modern TypeScript/React apps.
- [webmcp-next](https://github.com/dankelleher/webmcp-next) - Next.js plugin that auto-exposes API routes and server actions as WebMCP tools and resources. Zero-config `withWebMCP()` wrapper, source-level scanner with Zod schema support, and a `<WebMCPScript />` component for instant `navigator.modelContext` registration.
- [webmcp-tour](https://github.com/fboldo/webmcp-tour) - Guided tours for AI agents via WebMCP: one script tag, and any agent can highlight and explain your app's controls. Registers four tools (`tour_show_step`, `tour_list_targets`, `tour_dismiss`, `tour_wait_for_interaction`), zero dependencies, works with no setup or with declared targets and pages. npm `webmcp-tour`, [docs](https://fboldo.github.io/webmcp-tour/) · [live demo](https://fboldo.github.io/webmcp-tour/demo/).
- [WebMCP Widget Library](https://webmcp.dev) - One-line `<script>` tag for quick demos and prototyping. [GitHub](https://github.com/jasonjmcghee/WebMCP).
- [WebMCPlet](https://github.com/awesomeopen/awesome-open/tree/main/webmcplet) - MIT-licensed, dependency-free script that gives a curated list read-only WebMCP tools (`list_sections`, `list_find`, `list_get`) and a search panel on the list's own page, from one generated JSON file. Includes an importer for `- [name](url) - description` READMEs; adopters copy the files, nothing is published to a package registry. [Changelog](https://github.com/awesomeopen/awesome-open/blob/main/webmcplet/CHANGELOG.md).

---

## 🎮 Demos & Example Projects

**Live sites you can test with the inspector + agent. All from GoogleChromeLabs or high-quality community implementations.**

### GoogleChromeLabs Official Demos

From the [webmcp-tools](https://github.com/GoogleChromeLabs/webmcp-tools) repo:

- [Le Petit Bistro](https://googlechromelabs.github.io/webmcp-tools/demos/french-bistro/) - Restaurant booking demo using the declarative API.
- [React Flight Search](https://googlechromelabs.github.io/webmcp-tools/demos/react-flightsearch/) - Flight search with imperative tool registration.
- [ZaMaker Pizza Builder](https://googlechromelabs.github.io/webmcp-tools/demos/pizza-maker/) - Custom pizza ordering via imperative API.
- [WebMCP Maze](https://googlechromelabs.github.io/webmcp-tools/demos/webmcp-maze/) - Full agent-driven maze navigation game.
- [Mystery Doors](https://googlechromelabs.github.io/webmcp-tools/demos/doors/) - Interactive puzzle with AI agent collaboration.

### Community Demos

- [Demos](https://github.com/MicrosoftEdge/webmcp-labs#samples) by Microsoft Edge
- [Air Bird Booking](https://github.com/hugozanini/air-bird-booking-web-mcp) - Agent-native flight + accommodation booking. 10x fewer tokens than DOM scraping.
- [Fuzz Puppy Text-Based Video Editor](https://www.fuzzpuppy.com/text-based-video-editor) - Edit video by editing its transcript. Use a WebMCP-compatible AI assistant to cut unwanted speech, remove filler words, shorten pauses, add captions, and export the finished video. 
- [isainative.dev](https://isainative.dev/) - Scores a public GitHub repository for AI-coding readiness, auditing the codebase rather than the live site. Ships a declarative scan form alongside imperative tool registration.
- [Shoe Store](https://andreinwald.github.io/webmcp-demo) - React e-commerce storefront with full WebMCP integration.
- [WebMCP Blackjack](https://webmcp-blackjack.heejae.dev) - Multi-agent blackjack game.
- [Excalidraw + WebMCP](https://shidh.in/demo/webmcp-excalidraw) - Diagram generation driven by AI agents.
- [Architecture Flow Builder](https://webmcp-flow.vercel.app) - Visual architecture diagramming with agent assistance.
- [Scholar Sidekick](https://scholar-sidekick.com/integrations/webmcp) - Citation resolver and fabrication checker that registers seven WebMCP tools on `navigator.modelContext` to resolve DOIs/PMIDs/arXiv IDs, format 10,000+ citation styles, audit a whole bibliography in one call, and check retraction and open-access status without scraping.
- [QR Code Crafter](https://qrcodecrafter.com/qr-code-readability-lab) - Agent-native QR generation that verifies its own output: every SVG, PNG, JPG, or WebP export is decoded back and hash-checked against the requested payload, and a mismatch returns a failure receipt instead of the file.
- [SitemapKit](https://sitemapkit.com/webmcp-sitemap-tools) - Live sitemap discovery and validation tools exposed through `find_sitemaps` and `check_sitemap`. Anonymous calls return sitemap locations, URL counts, metadata, and validation errors before signup.
- [Agent Ready](https://agent-ready.dev) - Scores any URL 0-100 for agent readability and returns the full structured result to the agent via `scan_site` / `get_scan`, plus an `ask` tool for natural-language search over Agent Ready's own scoring methodology, check registry, and validated specs.
- [Simple Tools](https://simpletoolstack.com) - A toolbox for people and agents (PDF, image, text, and more), exposed over WebMCP via `document.modelContext`. Home registers `discover_tools`; each tool page registers its execute tool. [Developers](https://simpletoolstack.com/developers).
- [scvd.store](https://scvd.store) - Evidence observatory for agentic commerce: a live x402 general store whose free conformance-check and endpoint-preflight instruments (`read_store_guide`, `preflight_endpoint`, `check_conformance`, `verify_artifact`) are also registered read-only via `navigator.modelContext`, alongside the store's own funded x402 payment flow.
- [Settled Estate](https://settledestate.com/webmcp/) - Public probate and estate-guidance search, dated comparisons of five reviewed will makers, and state executor-compensation calculators. Browser WebMCP tools update the same visible controls used manually, with source dates, price conditions and explicit unknowns. Financial inputs stay out of shared URLs.
- [Intlayer](https://intlayer.org) - Open-source content internationalization (i18n) framework and CMS platform. Exposes WebMCP tools for agents to manage authentication, conduct documentation research, access specialized utilities (like an i18n scanner and ICU converter), and retrieve or translate content directly from the web platform.
- [Timeline Studio](https://video-editor.ai-creator.top/) - Open-source browser video editor exposing nine WebMCP tools for timeline inspection, previewed clip reordering and basic trimming, guarded undo, and editable project downloads. [GitHub](https://github.com/MartinDelophy/ai-video-editor) · [Docs](https://github.com/MartinDelophy/ai-video-editor/blob/v1.0.8/docs/webmcp.md).
- [sms-florin](https://flo-voice1.com/esim) - eSIM and virtual phone number store on a live commercial product. Registers `list_esim_plans` and `buy_esim_plan` on `document.modelContext`; the buy tool creates a real Stripe Checkout session through the same `esim-checkout.lib.ts` path the human form uses and hands the agent the URL, stopping at the payment boundary - no charge until a person enters card details on Stripe. [Integration source](https://github.com/flovoice53-tech/sms-florin-webmcp-demo)
- [Awesome Open\* Catalog](https://awesomeopen.github.io/awesome-open/) - Catalog of software named Open (content CC0-1.0). The page registers WebMCP tools to search, inspect, arrange and compare projects (`cabinet_find`, `cabinet_inspect`, `cabinet_arrange`, `cabinet_compare`) and WebMCPlet's read-only `list_sections`, `list_find` and `list_get`. Tested with ChatGPT's web UI. [GitHub](https://github.com/awesomeopen/awesome-open).
- [1 Million Emojis](https://chriswijnia.com/lab/emoji) - Shared 1,000 x 1,000 emoji canvas that registers `emoji_paint`, `emoji_latest`, `emoji_space` and `emoji_jev` as WebMCP tools, so an agent paints the live canvas alongside people, and Jev answers each stroke.
- [NomadPoint Schengen calculator](https://nomadpoint.app/schengen-calculator) - Registers `calculate_schengen_days` on every nomadpoint.app page: pass stays as entry and exit dates and get days used, days left and the date you must leave by under the 90/180 rule, counted the way border officers count (entry and exit days both count, the whole area not per country). No account. The same engine is a no-auth MCP server, `app.nomadpoint/travel-facts`.
- [BestPrice.gr](https://www.bestprice.gr/) - Greece's largest price-comparison site, in production. Every public page registers contextual, read-only-or-single-action WebMCP tools (22, each with input and output schemas) for product search, filters and sorting, product facts, live merchant offers with delivered totals, price history, the shopping list and comparisons, and price-drop alerts; the merchant choice stays with the shopper. Manifest at [`/.well-known/webmcp.json`](https://www.bestprice.gr/.well-known/webmcp.json) · [Contracts and evals](https://github.com/TheBestCo/bestprice-mcp/tree/main/webmcp).
- [Tianji Ziwei](https://tianji-ziwei-a26.pages.dev/en/) - Zero-login, zero-LLM deterministic Zi Wei Dou Shu three-layer chart, 64-hexagram Yangzhai Feng Shui, and 2027 Ding-Wei annual focus site on Cloudflare Pages. Registers three WebMCP tools (`analyze_ziwei_chart`, `analyze_yangzhai_hexagram`, `get_2027_annual_focus`) alongside a declarative `toolname` form, a zero-auth Streamable HTTP MCP endpoint (`https://tianji-ziwei-a26.pages.dev/mcp`), and an A2A 1.0 Agent Card — verified Cloudflare `isitagentready.com` Level 5/5 (`Agent-Native`). [MIT source](https://github.com/xuejinwei97/tianji-ziwei-skill).

---

## 🔧 Developer Tools & Utilities

- [GoogleChromeLabs/webmcp-tools](https://github.com/GoogleChromeLabs/webmcp-tools) - Official toolkit: Model Context Tool Inspector extension, CLI utilities, and demo suite.
- [WebMCP Explorer](https://github.com/MicrosoftEdge/webmcp-labs/tree/main/webmcp-explorer) - Browser extension for inspecting and executing WebMCP tools, with an autonomous agent loop and support for multiple LLM providers.
- [DeepDeck](https://github.com/jo32/DeepDeck) - MIT-licensed macOS desktop client based on DeepSeek Harness that discovers and calls website-provided WebMCP tools. Its Builder lets an agent explore a site, generate and verify tools, and save versioned source per site for reuse in the DeepDeck browser.
- [WebMCP Inspector](https://webmcpinspector.com/) - Online inspector for testing and debugging WebMCP tool registrations.
- [WordLift AI Readiness Audit](https://audit.wordlift.io/) - Scan your site for WebMCP / agent readiness.
- [Orbilo](https://orbilo.co) - Agent readiness checker for UCP and WebMCP. Scores whether in-browser agents can discover and act on your site, then monitors daily as both specs change.
- [WebMCP Tool Validator](https://admintoolkit.io/webmcp-tool-validator/) - Validates WebMCP tool registrations and schemas in the browser. Part of a wider suite of read-only diagnostic tools on admintoolkit.io.
- [WebMCP Cheat Sheet](https://www.webfuse.com/webmcp-cheat-sheet) - Quick-reference cheat sheet for declarative and imperative APIs, schemas, and common patterns.
- [WebMCP Kit](https://github.com/nekuda-ai/webmcp-kit) - Plugin for coding agents with an interactive visual Explorer that maps a site's user journeys to proposed WebMCP tools for review and approval, then implements and verifies them in a real browser.
- [webmcpify](https://github.com/TueJon/webmcpify) - Agent skill for Claude Code, Codex, Cursor, and 70+ other coding agents that makes an existing app agent-ready end to end: inventory → approved tool manifest → integrate → verify every tool in a real browser → heal. Vendored zero-dependency runtime, resumable runs.
- [webmaxru/web-ai-agent-skills: WebMCP](https://github.com/webmaxru/web-ai-agent-skills/tree/main/skills/webmcp) - Agent skill for shipping and debugging `navigator.modelContext` integrations in existing JS/TS apps, with guidance for declarative forms, tool schemas, and preview validation.
- [WebMCP Today](https://webmcp.today/) - Open-source package registry for discovering site-specific WebMCP packages and installing them with per-site install commands. [GitHub](https://github.com/robertn702/webmcp-today).
- [WebMCP Explorer by Corsen AI](https://chromewebstore.google.com/detail/webmcp-explorer/pccddgfopjiggjhhlgndlghimbdndjef) - Chrome Web Store extension to discover, run and security-review the WebMCP tools a page registers, with Playwright and SARIF exports and an optional approval-gated local MCP bridge ([source](https://github.com/CorsenAI/webmcp-explorer)).
- [WebMCP Scanner by Corsen AI](https://webmcp.corsen.ai/) - Online audit of the WebMCP contracts one public page exposes at initial load, with prompt-injection and schema findings, proposed fixes and SARIF export; it never calls a tool.

---

## 🧪 Benchmarks & Evaluation

- [WindTunnel](https://github.com/nekuda-ai/WindTunnel) - Open-source benchmark comparing WebMCP with other browser-agent interfaces across task success, execution time, token usage, and cost.

---

## 🎬 Videos & Talks

- [Don't let AI agents push your buttons - use WebMCP instead!](https://www.youtube.com/watch?v=p1l8nkQAoUw) - Khushal Sagar (Chrome Staff Engineer) on why WebMCP replaces button-clicking agents.
- [WebMCP - Why it's awesome & How to use it](https://www.youtube.com/watch?v=xQAYZBDV5jg) - Full setup walkthrough with inspector and React integration.
- [Syntax.fm WebMCP Deep Dive](https://www.youtube.com/watch?v=sOPhVSeimtI) - In-depth discussion + live demo.
- [Alex Nahas (MCP-B creator) Interview](https://www.youtube.com/watch?v=6Po39iD6Pfs) - Origin story and vision for the MCP-B ecosystem.

---

## 👥 Community & Contributing

<div align="center">

<a href="https://www.reddit.com/r/WebMCP_Developers/">
  <img src="assets/banner.png" alt="r/WebMCP_Developers" width="100%" />
</a>

**Join the conversation on [r/WebMCP_Developers](https://www.reddit.com/r/WebMCP_Developers/) - show your projects, ask questions, and stay on top of the latest.**

</div>

- [Web Machine Learning Community Group](https://www.w3.org/community/webmachinelearning/) - Join to shape the spec.
- [WebMCP GitHub Issues & Discussions](https://github.com/webmachinelearning/webmcp/issues) - Report bugs, request features, discuss the spec.
- [r/WebMCP_Developers](https://www.reddit.com/r/WebMCP_Developers/) - Dedicated subreddit for WebMCP developers.

---

## 🔗 Related: MCP Ecosystem

**WebMCP pairs with full MCP clients (Claude Desktop, Cursor, etc.) via relays for end-to-end agent workflows.**

- [Model Context Protocol](https://modelcontextprotocol.io/) - Official MCP spec, SDKs, and quickstart guides.
- [MCP-B Desktop Agent Relay](https://docs.mcp-b.ai/tutorials) - Connect desktop MCP agents to in-browser WebMCP tools.

---

<div align="center">

**[⬆ Back to Contents](#-contents)**

</div>
