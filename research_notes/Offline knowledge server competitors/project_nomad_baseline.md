# Project NOMAD: Baseline Feature Profile (as of 6 December 2026)

Scope note: the primary source is the local checkout at `/home/user/project-nomad_usplusaiV2`, a copy of upstream Crosstalk-Solutions/project-nomad at **v1.35.2**, released 24 Nov 2026 (`package.json`, `admin/docs/release-notes.md`). Local file citations are repo-relative paths. Upstream equivalents are at `https://github.com/Crosstalk-Solutions/project-nomad/blob/main/<path>`. This session's network allowed only github.com and the search tool. projectnomad.us, news.ycombinator.com, techhut.tv, andrew.ooo, readthemanual.co.uk and bridgers.agency would not resolve, so I could not fetch them. Claims from those sites come from search-result summaries and are marked as such. The GitHub API (`gh`) was also blocked, so repo stats come from the rendered GitHub web page.

## Feature inventory with specifics

### Takeaway
NOMAD is a Docker-orchestrated "Command Center" (AdonisJS/React web UI plus API on port 8080). It bundles six core capabilities:
- Kiwix library
- Ollama/OpenAI-compatible AI chat with a Qdrant RAG knowledge base
- Kolibri
- Protomaps offline maps
- CyberChef
- FlatNotes

Around these it adds an FDA drug reference, a hardware benchmark with a public leaderboard, a 12-app "Supply Depot" plus custom containers, gated "Creator Pack" video ZIMs, a 4-step setup wizard, opt-in auto-updates and an OpenAPI reference. Its curation is unusually deep: six tiered content categories, all 50 US states as map packs, and a RAG pipeline calibrated against an evaluation harness. Its content is US/English-centric.

### Cited Findings

**Architecture / positioning**
- Self-description: "a self-contained, offline-first knowledge and education server packed with critical tools, knowledge, and AI". Tagline: "Knowledge That Never Goes Offline" — `README.md`
- A management UI ("Command Center") and API orchestrate containerized tools via Docker, using the Docker-outside-of-Docker pattern (access to the Docker socket). All containers are prefixed `nomad_` — `README.md`, `FAQ.md`
- Stack: Node.js/TypeScript (AdonisJS), React (Vite + Inertia.js), MySQL and Redis (BullMQ jobs/cron) — `FAQ.md`
- Managed service containers: kiwix_server, ollama, qdrant, cyberchef, flatnotes, kolibri, plus the Supply Depot apps (ports 8400–8499) — `admin/constants/service_names.ts`
- The README explicitly positions NOMAD against lightweight rivals: "While many similar offline survival computers are designed to be run on bare-minimum, lightweight hardware, Project NOMAD is quite the opposite… we highly encourage the use of a beefy, GPU-backed device" — `README.md`

**Kiwix / ZIM Information Library and curated collections** (`collections/kiwix-categories.json`, spec_version 2026-03-15)
- There are 6 categories, each with Essential / Standard / Comprehensive tiers. Each tier includes the one below it. Sizes listed are for that tier's own additions:
  - **Medicine**
    - Essential (~315 MB): Medical Library (67 MB), NHS Medicines A–Z (16 MB), Military Medicine (62 MB), CDC Health Info (170 MB)
    - Standard (~3.5 GB): MedlinePlus (1.8 GB), FDA Drug Reference dataset (1.7 GB)
    - Comprehensive (~3.0 GB): Wikipedia Medicine maxi (1.78 GB), LibreTexts Medicine (1.1 GB), LibrePathology (95 MB)
  - **Survival & Preparedness**
    - Essential (~2.4 GB): Water Treatment, Food for Preppers, Library of Knots, and two Canadian Prepper video packs
    - Standard (~7.8 GB): Ready.gov (2.4 GB), Outdoors Q&A, Amateur Radio Q&A, Canadian Prepper Bug Out Concepts, Urban Prepper
    - Comprehensive (~4.8 GB): Post Disaster Resource Library, Hundred Rabbits, Project Gutenberg Military Science, CD3WD Appropriate Technology
  - **Education & Reference**
    - Essential: Wikibooks (3.4 GB)
    - Standard (~14.1 GB): TED-Ed (6.4 GB), Wikiversity, and LibreTexts Math, Physics, Chemistry and Biology
    - Comprehensive (~29 GB): Wikibooks with images, TED Conference (18.1 GB), and LibreTexts Humanities, Geosciences, Engineering and Business
  - **DIY & Repair**
    - Essential: Woodworking Q&A and Motor Vehicle Q&A (428 MB)
    - Standard: DIY & Home Improvement Q&A (2.0 GB)
    - Comprehensive: iFixit (3.4 GB)
  - **Agriculture & Food**
    - Essential: FOSS Cooking and Based.Cooking (45 MB)
    - Standard: Gardening Q&A, Cooking Q&A and Food for Preppers (1.2 GB)
    - Comprehensive: Learning Self-Reliance Homesteading (3.8 GB) and Gutenberg Agriculture (4.3 GB)
  - **Computing & Technology**
    - Essential: freeCodeCamp plus Python, JS, HTML and CSS docs (22 MB)
    - Standard: Arduino Q&A, Raspberry Pi Q&A, and Node, React and Git docs (539 MB)
    - Comprehensive: Electronics Q&A (4.1 GB), Robotics Q&A, and Docker and Linux docs
  - Source: `collections/kiwix-categories.json`
- The Wikipedia selector (`collections/wikipedia.json`, spec 2026-08-02) offers six options. Only one is active at a time:
  - None
  - Quick Reference: top 100k articles, mini (331 MB, 2026-06)
  - Popular Articles: nopic (2.2 GB)
  - Complete Compact: all-mini (12.5 GB)
  - Complete No Images: 52.7 GB
  - Complete Full: maxi (124 GB, 2026-02)
  - Sources: `collections/wikipedia.json`, `admin/docs/getting-started.md`
- The Kiwix Library browser can browse the remote Kiwix catalog in any language, added in v1.35.0 on 29 Sep 2026 — `admin/docs/release-notes.md`
- Curated ZIM URLs are re-validated weekly in CI — `.github/workflows/validate-collection-urls.yml`, `admin/docs/release-notes.md` (#1217)
- Community add-ons are documented third-party ZIM packs: about 180 US military field manuals (~2 GB) and W3Schools (~700 MB) — `admin/docs/community-add-ons.md`
- Planned categories not yet shipped include Children & Family, Trades & Vocational and others — `collections/CATEGORIES-TODO.md`

**AI Assistant (chat + RAG knowledge base)**
- Backends: Ollama, installed on the host by default, or any URL to a remote Ollama or OpenAI-compatible server such as LM Studio or llama.cpp. Model download from the UI works only with Ollama — `README.md`, `admin/app/services/ollama_service.ts` (uses the `openai` SDK)
- GPU: the installer sets up the NVIDIA Container Toolkit automatically and claims "10-20x" faster responses with a GPU — `admin/docs/getting-started.md`, `install/install_nomad.sh`
- AMD handling: v1.35.0 added AMD/ROCm CPU-fallback detection
- Intel handling: v1.35.2 reports Intel GPUs as unsupported for AI
- Source for both: `admin/docs/release-notes.md`
- Embedding model: `nomic-embed-text:v1.5`
- Defaults: context 8192 tokens, top-K 5, Qdrant cosine candidate threshold 0.3
- Source: `admin/constants/ollama.ts`
- Ingestion file types:
  - Images (jpg, jpeg, png, gif, bmp, tiff, webp), OCR'd with tesseract.js
  - PDF, via pdf-parse with a pdf2pic→OCR fallback
  - DOCX, via mammoth
  - EPUB, via custom OPF/XHTML parsing
  - txt, md, rtf
  - ZIM, including ZIM batch extraction
  - Sources: `admin/app/utils/fs.ts` (determineFileType), `admin/app/services/rag_service.ts`, `admin/app/services/zim_extraction_service.ts`
- Chunking: about 1,500 tokens per chunk with 150 tokens of overlap (chonkie TokenChunker) — `admin/app/services/rag_service.ts`
- Hybrid reranking: keywords from each chunk (and ZIM article titles) are stored as payload for keyword matching. Dense search fetches 3× the limit, then results are reranked on keyword overlap, and a diversity step follows — `admin/app/services/rag_service.ts`
- Query rewriting: an LLM call constrained to at most 160 tokens. A lightweight model can be assigned to ancillary tasks such as titles, chips and query rewrite — `admin/constants/ollama.ts`, release notes v1.35.0 (#1244, #1259)
- Relevance floor: a post-rerank floor with a default of 0.62. It was calibrated on a 99-question golden set: recall@5 0.991, precision@5 0.524. Below the floor, no context is injected at all. UI presets: Off / Lenient 0.55 / Balanced 0.62 / Strict 0.66 — `admin/constants/ollama.ts`
- Opt-in relevance check: an LLM judge for off-topic retrieval (`rag.relevanceCheck`, off by default; #1365). It exists because the cosine floor still lets about 67% of off-topic questions retrieve something once distractor prose is in the corpus — `admin/constants/ollama.ts`, `admin/app/utils/relevance_judge.ts`
- Citations: source document and date are shown under RAG answers (v1.35.0, #1287) — `admin/docs/release-notes.md`
- Other chat features:
  - RAG can be toggled per chat
  - Knowledge-base collections/subjects, with a per-file active toggle
  - Local vision (image) attachments
  - Four sampler "response style" profiles
  - Per-model "thinking" toggle, off by default
  - `nomad.md` custom instructions
  - Context-window budgeting
  - KV-cache-friendly tail placement of retrieved context
  - A RAG evaluation harness (`node ace eval:retrieval`)
  - Sources: `admin/docs/release-notes.md` (v1.34–1.35), `admin/constants/ollama.ts`, `admin/app/services/eval_*`
- The AI features are fully optional — `FAQ.md`

**Kolibri (Education Platform)**
- Provides Khan Academy courses, progress tracking and multi-user support. Installed via the Supply Depot or the wizard — `README.md`, `admin/docs/supply-depot-apps.md`

**Offline maps**
- Protomaps PMTiles, attributed "Protomaps © OpenStreetMap" — `admin/app/services/map_service.ts`
- Curated US state packs: all 50 states in 9 Census-division collections, topographic PMTiles versioned 2025-12, about 19.7 GB in total. Examples: California 1.1 GB, Alaska 684 MB, Hawaii 28 MB. Hosted in the GitHub repo Crosstalk-Solutions/project-nomad-maps — `collections/maps.json`
- Custom country extracts: built with the `pmtiles extract` CLI, with a user-selectable zoom range of 0–15 (default max 15) and a dry-run size estimate (10-minute timeout as of v1.35.2) — `admin/constants/map_regions.ts`, `admin/app/services/countries_service.ts`, release notes
- World basemap: z0–5 (~15 MB), layered beneath regional extracts — `admin/constants/map_regions.ts`
- Markers and pins:
  - Pin notes were added in v1.34
  - v1.35.0 added full marker management: visibility, search and sort, icon and colour, coordinate navigation
  - Source: `admin/docs/release-notes.md`, `admin/inertia/components/maps/*`
- Map assets are served with CORS for other apps to read (v1.35.2)
- **No place-name/geocoding search.** The repo has no geocoder (no Nominatim or Photon references in `admin/app` or `admin/inertia`). The "search" in marker management searches the user's own markers only — grep of `admin/`, release-notes #1291
- Routes: I found no routing or route-drawing feature in the code or release notes. See Gaps.

**CyberChef and FlatNotes**
- CyberChef provides encryption, encoding, hashing and data analysis. FlatNotes provides local markdown notes — `README.md`

**Drug reference and conditions/remedies**
- An offline, searchable openFDA drug-label database, added in v1.34.0 (#1040). It includes an interaction view, condition→OTC lookup and remedies. The download is about 1.7 GB, which indexes to about 8–10 GB. Users must acknowledge a medical disclaimer per browser — `admin/docs/drug-reference.md`, `admin/app/services/drug_reference_service.ts`
- Bundled data: 36 conditions (`collections/conditions.json`), 20 home remedies (`collections/home_remedies.json`) and 18 natural remedies (`collections/natural_remedies.json`, e.g. Aloe Vera)

**Hardware benchmark and leaderboard**
- Uses sysbench for CPU, memory and disk, plus an AI test. The "NOMAD Score v2" is a weighted geometric mean, `1000 × Π(raw/ref)^w`, with the AI reference locked at 13.2. Since v1.34 the sysbench image is its own multi-arch build (amd64 and arm64) — `admin/app/services/benchmark_service.ts`
- Users can opt in to submit results, optionally anonymously, to benchmark.projectnomad.us under a "Builder Tag" identity (e.g. "Tactical-Llama-1234"). Only full runs that include AI data can be submitted — `admin/app/services/benchmark_service.ts`, `admin/docs/faq.md`
- Live CPU, temperature and disk telemetry is shown locally over SSE during runs — `admin/app/services/benchmark_telemetry.ts`

**Supply Depot app catalog and custom containers** (`admin/docs/supply-depot-apps.md`, `admin/constants/service_names.ts`)
- Curated apps:
  - Stirling PDF
  - File Browser
  - Calibre-Web
  - IT Tools
  - Excalidraw
  - Homebox
  - Vaultwarden
  - Jellyfin
  - Meshtastic Web
  - MeshCore Web
  - Kolibri
  - Translated Library
- The Meshtastic daemon card was retired (#1049)
- The Manage menu per app offers:
  - Docs
  - Edit (ports, volumes, env vars, CPU/memory limits)
  - Logs and Stats
  - Update with automatic rollback
  - Remove
  - A custom "Open" URL
- Custom app: run any Docker image with ports, volumes, env vars and limits. A live pre-flight check warns about port conflicts, untrusted registries and `:latest` tags, and blocks unsafe configurations. Host-path binds are hardened — `admin/docs/supply-depot-apps.md`, `admin/app/services/custom_app_guard.ts`
- Dashboard link tiles can point to services NOMAD does not manage (v1.35.0) — release notes

**Creator Packs (gated video ZIMs)**
- Three packs as of 2026-07:
  - Project NOMAD: 5 videos, 178 MB
  - Crosstalk Solutions (Chris Sherwood): 30 videos, 2.9 GB
  - The Modern Rogue (Brian Brushwood): 37 videos, 5.2 GB
  - Source: `collections/creator-packs.json`
- How the gating works: ZIMs are fetched from an "entitlement Worker" (a Cloudflare Workers origin) using a bearer key injected at release time. Forks built from source have no key, so the UI hides install buttons. Video ZIMs skip KB embedding — `admin/app/services/creator_pack_service.ts`
- Content is under a separate, draft "NOMAD Creator Pack License 1.0" (personal, non-commercial, non-transferable; "DRAFT — pending legal review"), not Apache 2.0 — `collections/creator-pack-license.md`
- Shipped in v1.34.0 (4 Aug 2026, #1106), together with "gated downloads for self-hosted curated content" (#1172) — `admin/docs/release-notes.md`

**Setup wizard**
- "Easy Setup" has 4 steps: Capabilities (Library, AI, Education, Maps, Data Tools, Notes) → Maps regions → Content tiers → review. Streamlined in v1.34 with hardware-aware model recommendations — `admin/docs/getting-started.md`, release notes #1110

**Auto-updates**
- Covers three independent streams: core, apps and content. All are opt-in and off by default.
- Core and apps:
  - Updates run only within a user-chosen time window, after a configurable cool-off
  - Minor and patch versions only; majors always stay manual
  - Pre-flight checks for disk space and idle queues
  - App updates require both a master switch and a per-app toggle, and back off on repeated failure
- Content updates have their own overnight window and a bandwidth cap
- An Early Access (RC) channel is available
- A dry-run command (`node ace auto-update:dry-run`) exists for testing
- Sources: `admin/docs/updates.md`, `README.md`, `admin/app/services/auto_update_service.ts`, `app_auto_update_service.ts`, `content_auto_update_service.ts`

**Translation proxy (Translated Library)**
- Offline machine translation of Kiwix articles, added in v1.35.0 (#1292). It is a Supply Depot app (`install/nomad-translate`, a Python proxy) using the **Bergamot** engine.
- 50 languages, with no Chinese; FR/ES/DE by default. Each language takes about 45–140 MB.
- Claimed to be about 1,600× faster than translating with the LLM, and needs no GPU. It requires AVX, with graceful failure since v1.35.2.
- It does not translate tables, infoboxes or search.
- Sources: `admin/docs/supply-depot-apps.md`, `install/nomad-translate/proxy.py`

**OpenAPI docs**
- An auto-generated OpenAPI 3.1 spec at `/api/openapi.json` and an interactive Scalar UI at `/reference`, both derived from VineJS validators (v1.34.0, #1128). REST is under `/api/` with an async job/poll pattern — `admin/docs/api-reference.md`

**UI language**
- English only "as of March 2026", with multi-language support on the roadmap — `FAQ.md`

### Inferences
- NOMAD's differentiation versus lighter offline servers (Internet-in-a-Box, Kiwix hotspot and similar) is in the AI/RAG layer, the curated tiered collections, the app catalog, and lifecycle management (updates, rollback, benchmark). Its RAG pipeline is unusually engineered for this category: eval harness, calibrated floor, reranker, LLM relevance judge.
- The main functional gaps a competitor could exploit:
  - Map place-name search and routing
  - Non-US curated maps (only via custom extracts)
  - Non-English UI and curation
  - Authentication
  - ARM support
- Creator Packs mark a first move toward gated or monetizable content. They sit in tension with the FAQ statement that there are no "premium" features (see the Creator Packs gap below).

### Gaps
- **Whether Creator Packs are paid.** The code shows entitlement gating but no price or payment flow, and `FAQ.md` says there are no plans for paid tiers. I could not verify on projectnomad.us whether packs are purchased, Patreon-linked or free with an official build.
- **Map routes.** I found no evidence of route drawing or navigation. The brief's mention of "routes" could not be confirmed in code.
- **Local copy fidelity.** This copy ("usplusaiV2") may differ from upstream. Its git history is shallow, starting 29 Sep 2026.

## Install/hardware requirements, OS, auth, telemetry, license

### Takeaway
NOMAD is installed with a one-line bash script on Debian-based x86-64 Linux (Ubuntu 26.04 LTS recommended), with WSL2 as a community-supported path. The base stack is light (about 5 GB of disk, under 1 GB of RAM), but AI needs about 25 GB and ideally 32 GB of RAM plus an RTX 3060-class GPU. It has no authentication and no built-in telemetry, and is licensed under Apache 2.0.

### Cited Findings
- Install: `curl … install_nomad.sh && sudo bash install_nomad.sh`, then browse to `http://<ip>:8080`. An advanced Docker Compose template is also offered — `README.md`, `install/management_compose.yaml`
- Supported OS: Debian-based Linux (Ubuntu 26.04 LTS recommended; 24.04 LTS and Debian 12 also supported). The installer refuses non-Debian systems and warns on anything other than x86_64. Windows is via a community-supported WSL2 guide. macOS and other distros are unsupported. ARM is not official, though community forks exist and ARM is "on our roadmap" — `README.md`, `FAQ.md`, `install/install_nomad.sh`
- Minimum specs: 2 GHz dual-core CPU, 4 GB RAM (the stack without AI runs in under 1 GB), at least 5 GB of disk (10 GB recommended). Internet is needed only at install — `README.md`
- With AI: about 25 GB installed. Optimal specs are a Ryzen 7 / Core i7, 32 GB RAM, an RTX 3060 or better, and an SSD with 250 GB or more. The hardware guide covers three price points from $150 to $1,000+ — `README.md`
- Content storage: full Wikipedia with images alone is about 124 GB, and all 50 state maps are about 19.7 GB — `collections/wikipedia.json`, `collections/maps.json`
- No authentication by design. The project advises network-level controls and recommends never exposing NOMAD to the internet. Optional auth is only a roadmap suggestion — `README.md`
- "ZERO built-in telemetry." The only outbound call is a connectivity check (1.1.1.1 cdn-cgi/trace, falling back to the GitHub API and the NOMAD API), which can be overridden. Benchmark leaderboard submission is opt-in — `README.md`, `admin/app/services/benchmark_service.ts`
- License: Apache-2.0, copyright Crosstalk Solutions, LLC. Creator Pack content is licensed separately — `LICENSE`, `package.json`, `collections/creator-pack-license.md`
- "Completely free… no plans to introduce 'premium' features or paid tiers." No hardware is sold — `FAQ.md`
- Port customization covers only core services, as of March 2026 — `FAQ.md`

### Inferences
- The hardware floor is low for the knowledge-library use case but high for the AI use case. Raspberry Pi–class competitors win on power budget and portability.

### Gaps
- I could not fetch the hardware guide (projectnomad.us/hardware) to give its specific builds.

## Traction, release cadence, community and reception

### Takeaway
NOMAD is one of the most-starred projects in its category. It has about 45k GitHub stars and 4.7k forks (Dec 2026) after going viral in March 2026, when it hit #1 on GitHub Trending. It ships releases roughly every 2–6 weeks, with RC pre-releases. Reception praises the polish and the one-installer experience. Recurring criticisms are no authentication, a US/English focus, heavy hardware requirements, Docker rigidity and stale content.

### Cited Findings
- **GitHub stats:**
  - **45.0k stars, 4.7k forks, 290 watchers, 892 commits on main**
  - 107 issues and 136 PRs in the tab counts (open/closed not labelled)
  - Description: "offline-first knowledge and education server. Wikipedia, thousands of books, courses, maps, and optional local AI…"
  - Source: [GitHub repo page](https://github.com/Crosstalk-Solutions/project-nomad), fetched 6 Dec 2026
- Star growth:
  - 2,294 stars in a single day, reaching #1 on GitHub Trending on 21 Mar 2026
  - About 5.3k stars in March, about 16.4k later, and about 34.4k stars / 3.4k forks reported by 20 Jul 2026
  - Source: search-result summaries of [aiforautomation.io](https://aiforautomation.io/news/2026-03-21-project-nomad-offline-survival-computer-ai-5k-github-stars) and [bridgers.agency](https://bridgers.agency/en/blog/project-nomad-offline-ai-server). These are secondary sources and could not be fetched directly.
- Contributors:
  - The GitHub contributors graph did not render — [GitHub contributors](https://github.com/Crosstalk-Solutions/project-nomad/graphs/contributors)
  - The release notes credit **57 unique @handles** across v1.0–v1.35.2. Core maintainers appear to be @chriscrosstalk and @jakeaturner, based on credits frequency — `admin/docs/release-notes.md`
- Release history:
  - v1.0.0 on 11 Jul 2025
  - 47 version headings through v1.35.2 on 24 Nov 2026
  - 2026 cadence: v1.25 (Feb 12), 1.26 (Feb 19), 1.27 (Mar 4), 1.28 (Mar 5), 1.29 (Mar 11), 1.30 (Mar 20), 1.31 (Apr 3), 1.32 (May 20), 1.33 (Jun 23), 1.34 (Aug 4), 1.34.1 (Sep 2), 1.35.0 (Sep 29), 1.35.1 (Oct 5), 1.35.2 (Nov 24)
  - Sources: `admin/docs/release-notes.md`, [GitHub releases](https://github.com/Crosstalk-Solutions/project-nomad/releases)
- Pre-releases: RCs precede minor releases (e.g. v1.35.0-rc.1 and rc.2; v1.34.0-rc.1 through rc.4) — [GitHub releases](https://github.com/Crosstalk-Solutions/project-nomad/releases)
- CI: GitHub Actions build the admin on PRs; build the primary, sidecar-updater, disk-collector and translate-proxy images; run semantic release; and validate collection URLs weekly — `.github/workflows/*.yml`
- Community channels:
  - Website: projectnomad.us
  - Discord (shared with the Crosstalk Solutions community, discord.com/invite/crosstalksolutions)
  - GitHub Discussions
  - A public upvote roadmap at roadmap.projectnomad.us, with user authentication as a tracked request
  - Benchmark leaderboard at benchmark.projectnomad.us
  - Sources: `README.md`, `FAQ.md`
- Creator: Chris Sherwood, of the Crosstalk Solutions YouTube channel (networking/UniFi). One secondary blog cites about 475K subscribers, which may be stale — search summary of [Sherafgan Khan](https://sherafy.com/project-nomad-offline-knowledge-ai-server/) / [bridgers.agency](https://bridgers.agency/en/blog/project-nomad-offline-ai-server)
- Press and coverage (headlines and summaries only, not fetched):
  - ZDNet (30 Mar 2026): "This 'survival computer' has everything you need offline – including AI" (via [pulse.bot mirror](https://www.pulse.bot/ai/news/no-internet-this-survival-computer-has-everything-you-need-offline-including-ai-2532f1c5-3654-4791-8b1a-453f0396df97/))
  - [PC Gamer](https://www.pcgamer.com/hardware/gaming-laptops/i-turned-my-gaming-laptop-into-a-pc-gamer-bug-out-kit): "I turned my gaming laptop into a PC Gamer bug out kit"
  - [Cybernews](https://cybernews.com/security/apocalypse-ready-knowledge-server-project-nomad/): "tech YouTuber releases free off-grid tool"
  - [TechHut](https://techhut.tv/project-nomad-offline-knowledge-server)
  - [TechEBlog](https://www.techeblog.com/project-nomad-offline-cyberdeck-internet/), covering a fold-down cyberdeck build
  - [DEV Community](https://dev.to/arshkharbanda2010/project-nomad-the-open-source-offline-survival-computer-that-runs-without-the-internet-20c7)
  - [Hacker News thread](https://news.ycombinator.com/item?id=47476821)
  - The search tool's summary also notes that the projectnomad.us homepage title carried a "Black Friday — Grid-down gear on sale through Cyber Monday" banner, suggesting an affiliate or gear store. This is unverified — [projectnomad.us search result](https://projectnomad.us/)
- Praise:
  - TechHut: "a single installer, a nice dashboard, and a curated collection of offline knowledge tools all working together"
  - Offline Wikipedia is full pages with working links
  - r/selfhosted reportedly embraced it (135+ upvotes; "polished, AI-capable, actually usable", per a secondary blog)
  - Sources: search summaries of [TechHut](https://techhut.tv/project-nomad-offline-knowledge-server) and [andrew.ooo](https://andrew.ooo/posts/project-nomad-offline-survival-computer/)
- Criticisms:
  - No built-in authentication: anyone on the LAN can access it
  - Content staleness: TechHut noted some content "is from the early 2000s"
  - Maps are US-only and Wikipedia is English-only, "not useful to people elsewhere" (HN)
  - Hardcoded Docker network names and ports block reverse-proxy setups (HN)
  - Setup is "cumbersome" for non-technical users
  - It requires beefy hardware, and without an NVIDIA GPU the AI is "painfully slow or unusable"
  - Skepticism about maintaining Docker infrastructure in a crisis and about "useless clutter" content
  - Raspberry Pi AI is impractical; one reviewer pointed Pi users to Internet-in-a-Box
  - Sources: search summaries of the [HN thread](https://news.ycombinator.com/item?id=47476821), [TechHut](https://techhut.tv/project-nomad-offline-knowledge-server), [readthemanual.co.uk](https://readthemanual.co.uk/project-nomad-self-hosted-internet-in-a-box/), [Sherafgan Khan](https://sherafy.com/project-nomad-offline-knowledge-ai-server/)
- Community forks and mirrors exist: an ARM fork, a Codeberg mirror, a "project-nomad-desktop" Python port and a SourceForge mirror — [Codeberg](https://codeberg.org/Akaia_Collective/project-nomad), [sysadmindoc](https://sysadmindoc.github.io/projects/project-nomad-desktop/), [SourceForge](https://sourceforge.net/mirror/project-nomad/profile/)

### Inferences
- Several criticisms have since been partly addressed in code:
  - Non-English Kiwix catalog browsing (v1.35.0)
  - Translation proxy (v1.35.0)
  - Custom country map extracts
  - Custom "Open" URLs and CORS for reverse-proxy users
- Authentication, a non-English UI and ARM remain open.
- Traction is driven by the creator's YouTube audience and viral press in March 2026, more than by organic sysadmin adoption. The volunteer-maintainer framing in the FAQ contrasts with a 57-credit contributor base.

### Gaps
- I could not get the exact contributor count, Discord member count, YouTube view counts for the launch videos, or install numbers. The GitHub graphs did not render, and the API, projectnomad.us and Discord were unreachable.
- I fetched no Reddit threads directly. Reddit sentiment comes from a secondary blog.
- I could not confirm the original launch date of the project or the first YouTube video date (v1.0.0 is 11 Jul 2025 per the release notes).
- The star-count history comes from secondary blogs, so its exact intermediate dates are uncertain.
