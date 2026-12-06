# Self-hosted home-server platforms and local AI/RAG apps that overlap with Project NOMAD

Research date: 2026-12-06. Method notes: the GitHub API (gh/curl) was blocked in this session. Star counts come from WebFetch of the github.com HTML pages, captured 2026-12-06. apps.umbrel.com and docs.openwebui.com were also unreachable (DNS blocked by the session network policy), so their claims rest on search snippets and on GitHub mirrors of the docs. Release dates were mostly not visible in the GitHub captures.

NOMAD reference baseline, as given in the assignment: a Docker-orchestrating "Command Center" web UI that installs and updates Kiwix, Ollama + Qdrant AI chat (document upload, RAG, citations), Kolibri, offline maps, CyberChef and FlatNotes. It also has a one-click catalog with custom Docker containers, a hardware benchmark and opt-in scheduled auto-updates. It has no authentication.

## Group 1: Home-server OS / app-store platforms (catalog, custom Docker, updates, auth, offline, hardware, knowledge apps, license, pricing, popularity)

### Takeaway
Generic app-store platforms (umbrelOS, CasaOS/ZimaOS, Runtipi, Cosmos, YunoHost, StartOS, TrueNAS) beat NOMAD on catalog breadth (hundreds of apps) and on auth and multi-user support. NOMAD's integrated knowledge stack is a different matter. Kiwix packages exist only on YunoHost, TrueNAS and Unraid in what I found. None of the platforms bundles curated ZIM/maps/Kolibri content downloads, a RAG chat wired to local content, or a hardware benchmark. Umbrel is the closest consumer-appliance analogue: polished UI, sold hardware, an Ollama app and an MCP server.

### Cited Findings

**umbrelOS (Umbrel)**
- 12.7k GitHub stars, 834 forks. License: PolyForm Noncommercial 1.0.0. Personal and nonprofit use is allowed; commercial use (e.g. selling servers with umbrelOS) requires contacting Umbrel. — [GitHub getumbrel/umbrel](https://github.com/getumbrel/umbrel)
- umbrelOS 2.0 is the current release (tag 2.0.0; date not shown on the page). The page claims "over 300 apps in the Umbrel App Store." — [GitHub getumbrel/umbrel](https://github.com/getumbrel/umbrel); a 2026-07 third-party review also says 300+ — [gappsy review](https://gappsy.com/tools/umbrel/)
- Hardware: x86-64 mini PCs, laptops, desktops, NAS boxes and servers. Minimums are a dual-core CPU, 4 GB RAM (8 GB+ recommended) and a 32 GB drive. Also Raspberry Pi 5 (booting from NVMe or USB, not microSD), VMs (Proxmox, VirtualBox, VMware), and Umbrel Home / Umbrel Pro, which run the same OS. — [GitHub getumbrel/umbrel](https://github.com/getumbrel/umbrel)
- Multi-user (new in 2.0): each household member gets their own account, home screen and private home folder, with selective sharing of apps and folders. — [GitHub getumbrel/umbrel](https://github.com/getumbrel/umbrel)
- Updates: the README describes manual OS updates via Settings > Software update; I found no auto-update claim. — [GitHub getumbrel/umbrel](https://github.com/getumbrel/umbrel)
- Local AI: Ollama is named as a GPU-accelerated app (NVIDIA, AMD and Intel). A built-in MCP server lets an AI agent install apps, organize files or troubleshoot, with permission scoping. — [GitHub getumbrel/umbrel](https://github.com/getumbrel/umbrel)
- The official app repo (getumbrel/umbrel-apps, 797 stars) contains an `anything-llm` app folder. The visible listing was truncated at "emby", so Kiwix, Open WebUI, Kolibri and similar entries could not be confirmed. — [GitHub getumbrel/umbrel-apps](https://github.com/getumbrel/umbrel-apps)
- Community app stores exist (Denny's store; "Canopy"); they are not maintained by Umbrel. — [Umbrel community: Canopy](https://community.umbrel.com/t/canopy-a-community-app-store-with-up-to-date-apps-yams-a-media-server-that-sets-itself-up/25748.md)
- Pricing: umbrelOS is free on your own hardware. Umbrel Home is reported "from $699" by a third-party review updated 2026-07-19. I could not confirm this on umbrel.com. — [gappsy review](https://gappsy.com/tools/umbrel/)
- Coverage: a CNX Software article (2026-04-12) covers umbrelOS as a Debian-based home-cloud OS. — [CNX Software](https://www.cnx-software.com/2026/04/12/umbrelos-a-debian-based-personal-home-cloud-os-with-a-slick-user-interface/?amp=1&noamp=mobile)

**CasaOS / ZimaOS (IceWhale)**
- CasaOS: 37.8k GitHub stars, Apache-2.0. It targets amd64, arm64 and armv7 (ZimaBoard, Intel NUC, Raspberry Pi, "old computers"). It offers one-click installs from a curated store and claims "Over 100,000 apps from the Docker ecosystem can be easily installed." The repo had 829 open issues at capture time. — [GitHub IceWhaleTech/CasaOS](https://github.com/IceWhaleTech/CasaOS)
- The official CasaOS store holds "over 100" community-curated Docker Compose-based apps. The third-party Big Bear store adds 200+ apps (requires CasaOS 0.4.4+ for custom appstores). — [gappsy CasaOS review](https://gappsy.com/tools/casaos/); [Big Bear CasaOS](https://docsearch.algolia.com/mcp/docs/repo/bigbeartechworld/big-bear-casaos)
- ZimaOS 1.5 introduced a paid tier. ZimaOS+ costs $29 lifetime per device and unlocks unlimited apps, disks and users; a free Community Edition remains. Existing users can upgrade free until 2026-06-30, and Zima hardware ships with ZimaOS+. The community reacted with disappointment. — [Notebookcheck](https://www.notebookcheck.net/ZimaOS-1-5-0-goes-paid-community-reacts-with-dissapointment.1122850.0.html); [ZimaOS pricing](https://www.zimaspace.com/zimaos/pricing); [It's FOSS](https://itsfoss.com/news/zimaos-1-5-release/)
- ZimaOS has an "Install a Custom App" option: paste Docker Compose YAML and it installs like a store app (vendor blog). — [Zima blog](https://shop.zimaspace.com/blogs/zima-campaign-hub/nas-101-first-docker-app-zimaos)
- ZimaOS app counts conflict: a review says 800+, the vendor blog says 500+. — summarized via search of [linuxiac](https://linuxiac.com/zimaos-is-a-linux-based-nas-os-that-makes-self-hosting-easier/) and Zima blogs

**Runtipi**
- 9.8k GitHub stars, GPL-3.0, Docker-based. It supports custom and community app stores ("you can even create your own") and has a creating-apps guide. Updates run through the CLI (`runtipi-cli update`); I found no auto-update or multi-user claim in the README. A v4.1.x branch is referenced. — [GitHub runtipi/runtipi](https://github.com/runtipi/runtipi)
- It is marketed as "one command setup, one click installs." — [Cloudzy roundup](https://cloudzy.com/blog/self-hosted-cloud-platforms-with-a-web-ui)

**Cosmos Cloud (Cosmos-Server)**
- 6.2k GitHub stars. License: Apache 2.0 + Commons Clause (free to use, not to sell).
- App market: simple installers, automatic updates and security checks. It also imports docker-compose files and works with the Docker CLI directly.
- Security and access: built-in reverse proxy with automatic Let's Encrypt HTTPS, MFA, OpenID, and an identity provider for inviting family and friends (multi-user). Constellation VPN gives remote access without port forwarding. Backups are incremental, encrypted and remote (Restic). — all from [GitHub azukaar/Cosmos-Server](https://github.com/azukaar/Cosmos-Server)
- One roundup claims advanced security and "Family/Multi-user" features are behind a subscription in modern versions. This is single-sourced and conflicts with the README, which mentions no paid tier. — [Cloudzy roundup](https://cloudzy.com/blog/self-hosted-cloud-platforms-with-a-web-ui)

**YunoHost**
- Debian-based and package-driven (not Docker-first), with a domain and user-portal model. AlternativeTo lists it as the most popular FOSS alternative to Runtipi. — [Cloudzy roundup](https://cloudzy.com/blog/self-hosted-cloud-platforms-with-a-web-ui); [AlternativeTo](https://alternativeto.net/software/runtipi)
- It has an official Kiwix package (kiwix_ynh, current 3.7.0~ynh1), described as an "offline reader for online content like Wikipedia, Project Gutenberg, or TED Talks." — [YunoHost app catalog](https://apps.yunohost.org/app/kiwix); [kiwix_ynh README](https://git.yunohost.org/YunoHost-Apps/kiwix_ynh/raw/branch/testing/README.md)

**Start9 StartOS**
- About 2.0k GitHub stars, MIT. Services run in isolated LXC containers packaged as S9PKs, distributed via the Start9 Marketplace / start-registry. Start9 sells servers. It also offers StartTunnel (clearnet port forwarding) and StartWRT (router OS). It handles data backups. — [GitHub Start9Labs/start-os](https://github.com/Start9Labs/start-os)
- Positioned as "best for privacy-first self-hosting," with a narrower fit for users who want to try many apps. — [Cloudzy roundup](https://cloudzy.com/blog/self-hosted-cloud-platforms-with-a-web-ui)

**TrueNAS / Unraid (NAS with app catalogs)**
- The TrueNAS Apps Market lists a community "Kiwix Server" app (app version 3.8.2, last updated 2026-05-12). — [TrueNAS Apps](https://apps.truenas.com/catalog/kiwix-server_community/)
- Unraid Community Apps has a kiwix-serve template using the official container. — [Unraid apps](https://ca.unraid.net/apps/kiwix-serve-1b7khht1u8u3st)

**Knowledge apps (Kiwix/Kolibri/maps) in stores**
- Search found Kiwix packages for YunoHost, TrueNAS and Unraid. It found none for Umbrel, CasaOS or Runtipi, and no Kolibri or offline-maps apps in the Umbrel or CasaOS stores. Absence in search results is not proof of absence. — [search results incl. YunoHost/TrueNAS/Unraid pages above]

### Inferences
- Breadth versus depth: every Group-1 platform is a general-purpose app launcher. NOMAD's edge is a curated, pre-wired offline-knowledge bundle: content downloads (ZIM, maps, Kolibri channels) plus an AI that can RAG over local documents. Getting the same result on Umbrel or CasaOS means installing several apps, then sourcing ZIM files and map tiles manually, and none of them connects the knowledge library to the AI chat.
- Auth is NOMAD's clearest gap. Umbrel 2.0 (multi-user accounts), Cosmos (MFA/OpenID/SSO), YunoHost (user portal/SSO) and Open WebUI-style apps all have login. NOMAD's lack of auth is a liability on shared LANs.
- Auto-updates: Cosmos advertises automatic app updates. Umbrel's README describes manual OS updates. NOMAD's opt-in scheduled auto-update sits between the two.
- Licensing: umbrelOS (PolyForm NC) and Cosmos (Commons Clause) are source-available, not OSI open source. ZimaOS now has a paid tier. CasaOS (Apache-2.0), Runtipi (GPL-3.0), StartOS (MIT) and YunoHost (believed AGPL-3.0; unverified in this session) are fully open.
- Offline operation after setup: all of these run local containers, so installed apps generally keep working without internet. App-store browsing, installs and updates need internet on every platform. None of them ships offline content packs, so "offline-first" is not a design goal for any of them except arguably StartOS (sovereignty/Tor focus). This is inferred; no source explicitly tested offline behavior.
- CasaOS activity: IceWhale's commercial push (ZimaOS+ paid tier) and the high open-issue count suggest CasaOS is the less-prioritized product. This is inference, not confirmed.
- Hardware benchmark: none of the Group-1 platforms was found to ship a hardware benchmark comparable to NOMAD's.

### Gaps
- Exact current app counts for CasaOS, Runtipi, Cosmos, YunoHost (believed ~500+ packages) and StartOS. GitHub pages did not state them and the catalog sites were blocked.
- Latest release versions and dates for most repos. GitHub release sections were empty in the WebFetch captures and the GitHub API was blocked.
- Whether Umbrel's official store has Kiwix, Open WebUI, Kolibri, CyberChef or FlatNotes. The apps.umbrel.com DNS lookup was blocked and the repo listing was truncated. (From memory, unverified: Umbrel's store has Ollama, Open WebUI and Kiwix-like apps; CasaOS has Ollama/Open WebUI community apps.)
- Umbrel Home / Umbrel Pro official pricing: only a third-party source ($699) was found.
- Cosmos subscription tiers: there is a conflict between the README (none mentioned) and Cloudzy (paid multi-user).
- No 2025–2026 r/selfhosted threads were retrieved directly.

## Group 2: Local AI chat / RAG apps (RAG features, backends, auth, offline, install, license, popularity)

### Takeaway
Open WebUI (about 160k stars) is the dominant self-hosted RAG chat. Its retrieval stack is far deeper than NOMAD's Ollama + Qdrant chat: 13 vector DBs, eight extraction/OCR engines, BM25 hybrid search with cross-encoder reranking, RBAC/LDAP/SSO/SCIM and MCP. AnythingLLM (about 69k, MIT) is the strongest "workspace + documents" alternative, available as a desktop app or Docker. LibreChat (about 48k, MIT) is a multi-provider, multi-user chat with a pgvector RAG API. None of them natively ingests ZIM/Kiwix archives or bundles the offline content library, which is NOMAD's differentiator. GPT4All and PrivateGPT appear to be slowing down. Khoj's hosted cloud shut down in April 2026.

### Cited Findings

**Open WebUI**
- About 160.4k stars and 23.3k forks. License: "Open WebUI License," which requires preserving Open WebUI branding (not a pure OSI license; earlier contributions keep their original licenses). — [GitHub open-webui/open-webui](https://github.com/open-webui/open-webui)
- Backends: Ollama, any OpenAI-compatible API, and agents via the Agent Client Protocol. — [GitHub](https://github.com/open-webui/open-webui)
- Install: pip/uv (`open-webui serve`), Docker (`:main`, `:cuda`, `:ollama` bundled-Ollama, `:slim`, `:dev`), Docker Compose, Kubernetes, and a native desktop app for macOS, Windows and Linux. It describes itself as "built to run entirely offline." `HF_HUB_OFFLINE=1` disables Hugging Face downloads. The `:slim` image relies on external services for embeddings, extraction and voice. — [GitHub](https://github.com/open-webui/open-webui)
- RAG (from the docs repo feature index): 13 vector DBs (ChromaDB and PGVector officially maintained; Qdrant, Milvus and Elasticsearch as non-core integrations) and eight extraction engines (Tika, Docling, Azure Document Intelligence, Mistral OCR, Datalab Marker, MinerU, PaddleOCR, custom loaders). It does hybrid BM25 + vector search with cross-encoder reranking, has web search with citations, and supports Tools/Functions (Python) and native MCP (Streamable HTTP). — [open-webui/docs features index](https://github.com/open-webui/docs/blob/main/docs/features/index.mdx)
- Hybrid search settings include a BM25 weight (0 = vector only, 1 = BM25 only). Knowledge bases can point at existing external Qdrant, Milvus or pgvector collections if the same embedding model is used. — [Open WebUI RAG docs (search snippet)](https://docs.openwebui.com/features/chat-conversations/rag/); [NETWAYS blog 2026-04](https://nws.netways.de/en/blog/2026/04/08/retrieval-augmented-generation-rag-in-open-webui/)
- Auth: roles, groups, per-resource and per-model permissions, LDAP, SSO/OIDC and SCIM 2.0. — [open-webui/docs features index](https://github.com/open-webui/docs/blob/main/docs/features/index.mdx)

**AnythingLLM (Mintplex Labs)**
- About 69.0k stars, MIT. Latest version about v1.11.2 (inferred from an asset URL; date unknown). — [GitHub Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm)
- Documents: PDF, TXT, DOCX "etc." The README makes no OCR claim. Vector DBs: LanceDB (default, embedded), PGVector, Astra, Pinecone, Chroma, Weaviate, Qdrant, Milvus and Zilliz. Chat shows source citations. The README makes no reranking claim. — [GitHub](https://github.com/Mintplex-Labs/anything-llm)
- Backends: a built-in local engine (Lemonade + llama.cpp; CUDA and Vulkan), Ollama, LM Studio, LocalAI, OpenAI, Anthropic, Bedrock and more. Agents include a no-code agent builder, MCP compatibility, web browsing and scheduled agent tasks. — [GitHub](https://github.com/Mintplex-Labs/anything-llm)
- Multi-user with per-user permissions is available only in the Docker version (the desktop app is single-user). Install options: desktop (Mac/Win/Linux), Docker, cloud one-click templates, bare metal. It "runs locally by default," PostHog telemetry can be disabled, and model pulls from cdn.anythingllm.com need internet. — [GitHub](https://github.com/Mintplex-Labs/anything-llm)
- An official Umbrel app exists (`anything-llm` folder in umbrel-apps). — [GitHub getumbrel/umbrel-apps](https://github.com/getumbrel/umbrel-apps)

**LibreChat**
- About 47.9k stars, MIT, latest v0.8.9 (date not shown). Multi-user with OAuth2, LDAP, email login and passkeys; role and group permissions via an admin panel. — [GitHub danny-avila/LibreChat](https://github.com/danny-avila/LibreChat)
- Backends: custom OpenAI-compatible endpoints, Ollama, MLX, koboldcpp, and the major cloud providers. Also Agents, Subagents, Skills and MCP. Install via Docker Compose, Helm, Railway or Sealos. — [GitHub](https://github.com/danny-avila/LibreChat)
- RAG: a separate FastAPI "RAG API" service on PostgreSQL + pgvector, used for file search in agents and chats (except Assistants). The default "lite" image supports only remote embeddings (OpenAI/HF/Ollama); the full image enables local embeddings. — [LibreChat RAG API docs](https://librechat.ai/docs/configuration/rag_api)

**Khoj**
- AGPL-3.0, self-host only: the hosted Khoj Cloud shut down on 2026-04-15, and commits reportedly continue afterward. Install via Docker or a local run. Local models recommended with 16+ GB RAM plus a GPU. It has an Obsidian plugin. — [DEV review 2026](https://dev.to/jovan_chan_9500711396d4e6/khoj-review-2026-your-self-hosted-ai-second-brain-28mi); [Obsidian plugin](https://community.obsidian.md/plugins/khoj) (one older source conflicts, claiming a hosted edition is "in development")

**GPT4All (Nomic)**
- About 77.3k stars, MIT. The visible release history tops out at V3.0.0 (2024-07-02). The repo had 730 open issues at capture time. — [GitHub nomic-ai/gpt4all](https://github.com/nomic-ai/gpt4all)
- LocalDocs embeds the user's files locally and cites sources offline. One 2026 review says it is still the easiest non-technical document Q&A option. These are low-quality review sources. — [DEV GPT4All review 2026](https://dev.to/jovan_chan_9500711396d4e6/gpt4all-review-2026-334f); [mljourney](https://mljourney.com/gpt4all-review-2026-is-it-still-worth-using/)

**Jan**
- Per review sites, Jan supports file attachment within a chat but has no persistent LocalDocs-style collection. MCP support is its 2026 differentiator. — [DEV GPT4All vs Jan vs Open WebUI 2026](https://dev.to/jovan_chan_9500711396d4e6/gpt4all-vs-janai-vs-open-webui-2026-1p79)

**PrivateGPT (Zylon)**
- The last formal release was reportedly August 2024, with commits into early 2026. The team is focused on the commercial Zylon product. Its RAG is "an API, not a product." — [DEV Open WebUI vs AnythingLLM vs PrivateGPT 2026](https://dev.to/jovan_chan_9500711396d4e6/open-webui-vs-anythingllm-vs-privategpt-2026-2lf0)

### Inferences
- ZIM/Wikipedia ingestion: no Group-2 app was found to ingest Kiwix ZIM files natively. Users would have to extract HTML and upload it, which is impractical at full-Wikipedia scale. This makes "chat with the offline library" a genuine NOMAD differentiation opportunity. It is inferred from the absence of any such feature in the READMEs and docs checked, not explicitly confirmed.
- RAG quality gap: compared with Open WebUI, NOMAD's Ollama + Qdrant pipeline would need OCR/structured extraction (Docling, Tika, PaddleOCR), hybrid BM25 search, reranking and query rewriting to reach parity. Open WebUI also generates retrieval queries from the chat; this is believed from training knowledge, and the docs snippet above does not confirm it.
- Overlap and alongside use: Open WebUI and AnythingLLM both run against the same Ollama instance NOMAD installs. A user could add Open WebUI as a NOMAD custom container. NOMAD's value is the zero-config integration plus the curated content, not a better chat UI.
- Offline: Open WebUI, AnythingLLM and GPT4All all work offline once models and embedders are downloaded. Caveats: the Open WebUI `:slim` image, AnythingLLM model pulls and LibreChat's lite image (remote embeddings) need extra setup to be fully offline.
- Licensing: Open WebUI's branding-preservation license matters for anyone redistributing a rebranded appliance. AnythingLLM, LibreChat and GPT4All are MIT.
- LM Studio (not researched in this session) is known from training knowledge to be a closed-source, free desktop app with an OpenAI-compatible server and document attachment. Unverified here.

### Gaps
- Exact release dates for Open WebUI, AnythingLLM, LibreChat and Jan (GitHub API blocked; release sidebars empty in the captures).
- GPT4All's latest version: only V3.0.0 (2024-07) was visible. Later 3.x releases (believed early 2025) could not be confirmed, so the project's maintenance status remains uncertain.
- AnythingLLM OCR support and reranking. The README does not mention them; the docs site was not fetched.
- LM Studio, Jan and PrivateGPT primary-source pages were not fetched. Their findings rely on secondary review sites (the dev.to "jovan_chan" series looks SEO-driven, so treat it with caution).
- Query rewriting / query generation in each app: not confirmed from primary sources.
- Popularity signals from r/LocalLLaMA and r/selfhosted 2025–2026 threads were not retrieved; search returned mostly listicles.
