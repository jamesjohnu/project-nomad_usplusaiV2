# Open-Source Offline Knowledge / Education Servers Competing with Project NOMAD

Research date: 2026-12-06. Research limits: in this session the network blocked many primary domains (wiki.iiab.io, d.iiab.io, get.kiwix.org, hub.kiwix.org, worldpossible.org, community.worldpossible.org, access.endlessstudios.com, en.wikipedia.org, bgr.com, personal-codex.com, readthemanual.co.uk), and the GitHub API (`gh`) was not enabled. Facts below come from GitHub HTML pages and search-result snippets. A snippet only means the search tool summarized the page; I could not open it myself. Snippet-only facts are marked **[snippet]** and should be re-verified before publication.

## Offline library / education / maps / AI features per project

### Takeaway
None of the mature open-source competitors (IIAB, Kiwix Hotspot/offspot, RACHEL, Kolibri, Endless) ships a local LLM chat with document Q&A (RAG). That is still Project NOMAD's clearest difference. The nearest thing is World Possible's "RACHEL AI", which is an offline *semantic search* and not a chat. IIAB is the broadest feature competitor: Kiwix, Kolibri, maps with satellite imagery and 3D terrain, Calibre-Web, Nextcloud, Moodle and about 30 more apps. Small hobby "prepper Pi" repos are starting to pair Kiwix with Ollama.

### Cited Findings

**Internet-in-a-Box (IIAB)**
- Describes itself as a "learning hotspot". It serves Wikipedia, Khan Academy videos, OpenStreetMap, e-books, WordPress and "Toys from Trash" to nearby phones, tablets and laptops, and claims "30+" educational apps — [GitHub iiab/iiab](https://github.com/iiab/iiab)
- IIAB 8.3 app list (release notes are a draft; final 8.3 is "planned for 2026"; rolling 8.3 builds can be installed now):
  - Kiwix 3.8.2, Kolibri 0.19.5+ (replaces KA Lite), Calibre-Web (e-books and audiobooks; can add YouTube/Vimeo and teacher-recorded local videos)
  - Moodle 5.3.1+, MediaWiki 1.47.0 LTS, WordPress 7.1.5+, JupyterHub 6.2.0+, Sugarizer 2.0.0, Node-RED 5.0.10+
  - Nextcloud 35.0.3+, AzuraCast 0.24.1+ (radio streaming), Luanti 5.18.0+ (Minecraft-like game)
  - Forgejo 17.0.2+, Gitea 28.4.0+, Matomo 6.0.0+, phpMyAdmin
  - Asterisk 22 / FreePBX 17 telephony, Remote.It (remote support), Transmission BitTorrent
  
  — [IIAB 8.3 Release Notes (draft)](https://github.com/iiab/iiab/wiki/IIAB-8.3-Release-Notes)
- 8.3 maps: "new maps, satellite photos, and 3D terrain" built on OpenStreetMap and other free projects — [IIAB 8.3 Release Notes](https://github.com/iiab/iiab/wiki/IIAB-8.3-Release-Notes)
- Recent daily builds (Nov 2026) added PMTiles support to the maps tile tooling (`tile-extract.py`), with pause, delete and lock controls. So the maps run on PMTiles, and regions are chosen by extracting tiles — [iiab releases](https://github.com/iiab/iiab/releases)
- 8.3 also adds: students can browse a teacher's USB drive and upload homework to it; adding community content is easier; Kolibri channels can be pre-selected for faster installs ("coming soon") — [IIAB 8.3 Release Notes](https://github.com/iiab/iiab/wiki/IIAB-8.3-Release-Notes)
- AI/LLM: none mentioned in the 8.3 notes or in recent releases — [IIAB 8.3 Release Notes](https://github.com/iiab/iiab/wiki/IIAB-8.3-Release-Notes); [iiab releases](https://github.com/iiab/iiab/releases)
- Third-party comparison: IIAB is "highly optimized for low-power devices like Raspberry Pis but lacks the high-end GPU AI features found in NOMAD" **[snippet]** — [faun.dev NOMAD alternatives](https://faun.dev/toolbox/alternatives/project-nomad-alternatives/)

**Kiwix (kiwix-serve, Kiwix Hotspot / offspot)**
- kiwix-tools is an "HTTP daemon serving ZIM files" (kiwix-serve). It also includes kiwix-search (full-text search) and kiwix-manage (an XML library of ZIMs). An official Docker image is published at ghcr.io/kiwix/kiwix-serve — [GitHub kiwix/kiwix-tools](https://github.com/kiwix/kiwix-tools)
- Kiwix says its catalog has 3,000+ ZIMs **[snippet]** — [get.kiwix.org solutions](https://get.kiwix.org/en/solutions/)
- The old "Kiwix Hotspot" desktop image builder for Pi Zero through Pi 400 was archived and marked end-of-life on 2024-06-04. Its content options were ZIM packages plus KA-Lite, Aflatoun, WikiFundi, Edupi, "Nomad", Mathews and AfricaTik; it did not list Kolibri or maps. Building an image took about 30 min to 7+ h — [GitHub offspot/kiwix-hotspot](https://github.com/offspot/kiwix-hotspot)
- Successor stack, the "offspot" org (25 repos, actively updated through Dec 2026):
  - Build and setup: `imager-service` (online image builder), `image-creator`, `base-image`, `provisioner` ("Provisioning tool for Kiwix Hotspot H1"), `provision-os`
  - Interface and runtime: `dashboard` (homepage and configuration), `adminui` (admin panel), `offspot-config`
  - Other: `metrics` (usage stats), `content-filter` (blacklist filtering), `container-images` (OCI images), `wikifundi` and `mediawiki-docker`
  
  — [GitHub offspot org](https://github.com/offspot)
- Inference from the `container-images` repo: the current hotspot is container-based (OCI). Its architecture is similar to NOMAD's Docker approach.
- Imager Service is a web platform for building a hotspot image from a curated selection of content, with thousands of ZIMs. It is GPL-3.0. Access is unlimited for one month, and built images are deleted two weeks after the download link is sent **[snippet]** — [Kiwix Imager Service](https://get.kiwix.org/en/solutions/hotspots/imager-service/)
- AI/LLM and maps: no evidence found for either in Kiwix Hotspot.

**RACHEL / RACHEL-Pi (World Possible)**
- "RACHEL AI (RACHEL 6)" is an offline *semantic search* that returns results across ZIMs, HTML modules and Kolibri channels, grouped by source and ranked by relevance. A Spanish version is funded and in progress **[snippet]** — [World Possible RACHEL AI page](https://worldpossible.org/products/rachel-ai-rachel-6.oembed)
- RACHEL-Plus (released June 2018) includes DataPost, which syncs usage data to the cloud when a volunteer "courier" visits the device with a phone **[snippet]** — [Wikimili: World Possible](https://wikimili.com/en/World_Possible)
- RACHEL-Pi image "RACHEL_PI_5_09_17_2025" was posted on the community forum. Large modules (en-kalite, en-gutenberg) failed to load in that thread **[snippet]** — [World Possible forum: 2025 RACHEL-Pi images](https://community.worldpossible.org/t/2025-rachel-pi-images/3081)
- The older (circa 2022) download page called 64-bit Pi images experimental and recommended 32-bit **[snippet]** — [World Possible forum: Latest Downloads](https://community.worldpossible.org/t/2022-rachel-pi-images/1294)

**Kolibri (Learning Equality) as a standalone server**
- "Offline-first platform for teaching and learning with technology without requiring the Internet." MIT license, about 1.2k GitHub stars, 1.1k forks, 40k+ commits — [GitHub learningequality/kolibri](https://github.com/learningequality/kolibri)
- Latest stable is v0.19.5 (released 2026-07-14) **[snippet: download page]** — [learningequality.org/download](https://learningequality.org/download/); [GitHub releases](https://github.com/learningequality/kolibri/releases)
- v0.20.0 is in pre-release:
  - alpha0 (Aug 5), alpha1 (Aug 12), beta0 (Dec 4, 2026)
  - Adds "Courses": coaches assign courses to classes, with unit pre/post-tests, test-gated access, and learning-objective reports
  - Picture login and attendance tracking in all languages, Perseus exercise-engine upgrade, groundwork for QTI assessments
  
  — [GitHub kolibri releases](https://github.com/learningequality/kolibri/releases)
- Kolibri is on Flathub (org.learningequality.Kolibri) **[snippet]** — [Flathub](https://flathub.org/apps/org.learningequality.Kolibri)
- No AI, maps or Wikipedia/ZIM reader found in Kolibri itself.

**Endless OS / Endless Key**
- Endless Key put Kolibri-based content on USB media that runs on any OS, aimed at US students without home internet. Endless moved from its own "knowledge apps" to Kolibri-based apps (LWN, 2022, likely stale) **[snippet]** — [LWN](https://lwn.net/Articles/904302)
- Endless OS 6.0.1 shipped Kolibri 0.16. Endless OS 6.0.9 is the latest maintenance release (2026-01-20). Endless OS 7 is in development and rebases from Debian onto GNOME OS, still using OSTree and Flatpak; its release notes are an early draft **[snippet]** — [Endless OS 7 release notes](https://support.endlessos.org/en/endless-os/release-notes/7); [6.0.1 notes](https://support.endlessos.org/en/endless-os/release-notes/6-0-1)
- A January 2026 Endless Access post says the OS is aligning with GNOME OS **[snippet]** — [Endless Access blog](https://access.endlessstudios.com/blog/endless-os-a-conversation-about-whats-changing-and-why-it-matters)

**Hobby "prepper Pi" projects (small, very low activity)**
- **pi-survival-server**, a Raspberry Pi 3B+ build with 2 stars and 5 commits:
  - Content: Kiwix (Simple English Wikipedia, WikiMed, a survival wiki) and 70+ survival PDFs
  - Maps: offline maps of the Eastern US using MapLibre GL JS + PMTiles + Protomaps basemap, with optional GPS via gpsd
  - Network: a hostapd/dnsmasq hotspot. No AI. Licence not stated.
  
  — [GitHub SRM9506/pi-survival-server](https://github.com/SRM9506/pi-survival-server)
- **survivalai ("Last Light Survival Guide")** installs Ollama on a Pi, pulls a model sized to the Pi's RAM, and runs it as a systemd service **[snippet]** — [GitHub hamtechautomation/survivalai](https://github.com/hamtechautomation/survivalai)
- **SurviveV1** runs Kiwix plus a local Ollama API on a Raspberry Pi 5 with an AI HAT **[snippet]** — [GitHub schwadb/SurviveV1](https://github.com/schwadb/SurviveV1)
- **pi-kiwix-survival / emergency-web-pi** is a Pi 3B+ Kiwix appliance with an online-only sync task **[snippet]** — [GitHub MikeyMan83/pi-kiwix-survival](https://github.com/MikeyMan83/pi-kiwix-survival)
- A UK offline survival server called "Cairn" for Pi and x86 was mentioned in search results, but I could not confirm a repo URL **[snippet]**

**Commercial context (not open source, but cited in NOMAD comparisons)**
- PrepperDisk is a Pi 4B device priced at $189–$239 or $199–$279 depending on the source; one comparison says it has "no AI component". Doom Box is listed at $699 and R.E.A.D.I. at $499 **[snippet; vendor-authored comparisons, treat with caution]** — [personal-codex NOMAD alternatives](https://personal-codex.com/project-nomad-alternatives/); [faun.dev](https://faun.dev/toolbox/alternatives/project-nomad-alternatives/)

### Inferences
- Feature matrix by project (Y = present, N = not found, — = not applicable):

| Project | ZIM/Kiwix | Kolibri | Maps | Local LLM chat | RAG |
|---|---|---|---|---|---|
| IIAB | Y | Y | Y (OSM, PMTiles, satellite, 3D terrain) | N | N |
| Kiwix Hotspot | Y | Not confirmed in current stack | N found | N | N |
| RACHEL | Y | Y | Not confirmed | N | Semantic search only |
| Kolibri | N (Kolibri channels only) | — | N | N | N |
| Endless | Via Kolibri / Endless Key | Y | N found | N | N |

- IIAB's 30+ apps (Nextcloud, Moodle, Jupyter, AzuraCast, Forgejo, telephony and more) are far broader than NOMAD's catalog. NOMAD's distinctive features are GPU-backed LLM chat with RAG over local documents and a Docker app model.
- RACHEL AI's cross-source semantic search over ZIM, HTML and Kolibri content is the closest conceptual competitor to NOMAD's RAG. It does retrieval without generation.

### Gaps
- Exact IIAB maps region-selection UX (the IIAB Maps wiki page could not be fetched). The PMTiles extract tooling suggests regions are chosen by extracting tiles, but the UI is unconfirmed.
- Whether the current Kiwix Hotspot (H1 / Pi 5) offers Kolibri, maps or file sharing. Kiwix's hotspot feature-comparison page was blocked.
- Whether RACHEL software is currently open source, and its licence. I found no confirming source.
- Endless Key's status in 2026, and whether Endless OS 7 keeps Kolibri. No current source found.
- Any open-source competitor shipping LLM chat with RAG as a first-class feature, beyond tiny hobby repos. None found.

## Install, hardware, setup UX, updates, auth, hotspot, admin UI

### Takeaway
IIAB installs with a one-line installer or a prebuilt Pi image, runs on Pi and x86 Debian/Ubuntu, has a drag-and-drop Admin Console, and added an `iiab-update` command in 8.3. Kiwix has moved to a web image builder plus its own Pi 5 hardware with a dashboard, admin UI and metrics. No competitor found offers GPU acceleration. NOMAD, by contrast, is reported to be x86-only.

### Cited Findings
- **IIAB install and hardware:**
  - Install: a one-line installer from download.iiab.io, or prebuilt microSD images for Raspberry Pi — [GitHub iiab/iiab](https://github.com/iiab/iiab)
  - 8.3 target OSes: Raspberry Pi OS Trixie, Debian 13, Linux Mint 22, Ubuntu 26.04 LTS, Trisquel 12. Hardware examples are Pi 4 and Pi 5 — [IIAB 8.3 Release Notes](https://github.com/iiab/iiab/wiki/IIAB-8.3-Release-Notes)
  - The installer page (8.2) lists Raspberry Pi OS, Ubuntu 22.04+, Linux Mint 21+ and Debian 12+ **[snippet]** — [d.iiab.io README](https://d.iiab.io/README.html)
  - Under the hood it is Ansible, in stages 0–9: init, prep, common, base-server, server-options, xo-services, generic-apps, edu-apps, mgmt-tools, local-addons, then network — [IIAB Contributors Guide](https://github.com/iiab/iiab/wiki/IIAB-Contributors-Guide)
- **IIAB admin, updates and hotspot:**
  - Admin UI: a drag-and-drop Admin Console at box.lan/admin for arranging Content Packs and apps — [GitHub iiab/iiab](https://github.com/iiab/iiab)
  - Updates: 8.3 adds an `iiab-update` command that "rapidly updates the core IIAB software" — [IIAB 8.3 Release Notes](https://github.com/iiab/iiab/wiki/IIAB-8.3-Release-Notes)
  - Daily builds ship continuously; the latest is dated 2026-12-06 — [iiab releases](https://github.com/iiab/iiab/releases)
  - Hotspot: works as a Wi-Fi learning hotspot, with mesh networking mentioned — [GitHub iiab/iiab](https://github.com/iiab/iiab)
  - Networking fixes for Ubuntu 26.04+ (Wi-Fi, Bluetooth, bridge) landed Dec 2026 — [iiab releases](https://github.com/iiab/iiab/releases)
- **Kiwix Hotspot (legacy tool):**
  - A desktop app or CLI built Raspberry Pi OS-based images with SSH, nginx and kiwix-serve, a configurable Wi-Fi password and an admin account
  - Hotspot Cardshop could mail a pre-built SD card
  - No update mechanism was described
  
  — [GitHub offspot/kiwix-hotspot](https://github.com/offspot/kiwix-hotspot)
- **Kiwix Hotspot hardware (current)** **[snippet]**:
  - Raspberry Pi 5 (4 GB) with a 256 GB NVMe SSD (expandable to 1 TB) in an Argon NEO 5 case with fan
  - Serves up to 24 simultaneous devices, with anonymous usage statistics
  - Price: USD 319 including shipping to about 60 countries (undated page), or CHF 280 hardware-only in the shop
  - A Kiwix page headline says "We are stopping shipments to the US"
  - OS-only image bundles are also sold
  
  — [Kiwix hotspot page](https://get.kiwix.org/en/solutions/hotspots/kiwix-hotspot/); [kiwix.org/hotspot](https://kiwix.org/hotspot); [Kiwix shop](https://get.kiwix.org/en/shop/)
- Kiwix also sells "Preppers" content bundles **[snippet]** — [Kiwix Preppers bundle](https://get.kiwix.org/solutions/hotspots/content-bundles/preppers/)
- The Kiwix Raspberry Pi 4 Hotspot Kit at The Pi Hut is marked discontinued **[snippet]** — [The Pi Hut](https://thepihut.com/products/kiwix-raspberry-pi-4-hotspot-kit)
- Kolibri releases are built as installers from the main repo starting with 0.20 — [kolibri releases](https://github.com/learningequality/kolibri/releases)
- Endless OS uses OSTree for atomic OS updates and Flatpak for apps **[snippet]** — [Endless OS 7 release notes](https://support.endlessos.org/en/endless-os/release-notes/7)
- NOMAD hardware, according to third-party comparisons: x86-only, no official Mac or Pi 5 support, Windows only via community WSL2; NOMAD docs point Pi users to IIAB **[snippet]** — [faun.dev](https://faun.dev/toolbox/alternatives/project-nomad-alternatives/); [readthemanual.co.uk](https://readthemanual.co.uk/project-nomad-self-hosted-internet-in-a-box/)

### Inferences
- **Setup wizard and content selection:**
  - Kiwix does content selection in a web Imager before the image is built.
  - IIAB uses a local Admin Console plus an install-size config file (not verified this session).
  - NOMAD's in-app setup wizard is likely more consumer-friendly than either, but this needs hands-on verification.
- **Auth and multi-user:** Kolibri has full learner/coach/admin roles (from its coach and class features). IIAB inherits per-app auth (Nextcloud, Moodle and others) plus admin-console login. No unified SSO was found anywhere.

### Gaps
- IIAB admin console authentication and default credentials. The FAQ was blocked.
- Whether Kiwix hotspot images or devices get over-the-air updates.
- RACHEL install and update method in 2026, and its admin UI ("RACHEL admin" / contentshell). Not verified.

## License, activity, community, audience

### Takeaway
IIAB (GPL-2.0, about 2.1k stars, daily builds through Dec 2026) and Kolibri (MIT, about 1.2k stars, 0.20 beta Dec 2026) are the most active open-source competitors. Kiwix's offspot stack (GPL-3.0) is active but has few stars because it sits behind a commercial hardware business. The prepper hobby repos have almost no stars.

### Cited Findings
- **IIAB:** GPL-2.0, about 2.1k stars, 15,387 commits — [GitHub iiab/iiab](https://github.com/iiab/iiab)
  - Daily builds dated 2026-11-13 through 2026-12-06 — [iiab releases](https://github.com/iiab/iiab/releases)
  - Volunteer-run, funded mainly by Wikimedia Foundation grants **[snippet]** — [Wikipedia: Internet-in-a-Box](https://en.wikipedia.org/wiki/Internet-in-a-Box)
  - Popular press coverage, e.g. "This Tiny Library Can Replace Google When You're Offline" (date not verified) **[snippet]** — [BGR](https://bgr.com/1998047/raspberry-pi-internet-in-a-box)
- **Kolibri:** MIT, about 1.2k stars, 655 open issues, 67 open PRs — [GitHub learningequality/kolibri](https://github.com/learningequality/kolibri)
  - Learning Equality is a Google Summer of Code 2025 organization **[snippet]** — [GSoC 2025](https://summerofcode.withgoogle.com/programs/2025/organizations/learning-equality)
- **kiwix-tools:** GPL-3.0, about 1.0k stars — [GitHub kiwix/kiwix-tools](https://github.com/kiwix/kiwix-tools)
- **offspot org:** GPL-3.0; imager-service has 21 stars, dashboard 5, adminui 1; repos updated through 2026-12-04 — [GitHub offspot](https://github.com/offspot)
- **Legacy kiwix-hotspot:** GPL-3.0+, 73 stars, archived 2024-06-04 — [GitHub offspot/kiwix-hotspot](https://github.com/offspot/kiwix-hotspot)
- **Project NOMAD:** described as having "14K Stars" in a third-party blog **[snippet; unverified]** — [andrew.ooo](https://andrew.ooo/posts/project-nomad-offline-survival-computer/)
- **Audiences:**
  - IIAB, RACHEL and Kolibri: schools, NGOs, low-resource regions — [GitHub iiab](https://github.com/iiab/iiab); [Kolibri GitHub](https://github.com/learningequality/kolibri)
  - Endless Key: US students without home internet **[snippet]** — [LWN](https://lwn.net/Articles/904302)
  - Kiwix: sells a "Preppers" bundle, reaching the prepper segment as well **[snippet]** — [Kiwix Preppers](https://get.kiwix.org/solutions/hotspots/content-bundles/preppers/)
  - Hobby Pi repos: preppers / emergency use — [pi-survival-server](https://github.com/SRM9506/pi-survival-server)

### Inferences
- If the 14K-star figure is accurate, NOMAD's GitHub following already exceeds IIAB, Kolibri and Kiwix-tools combined. That would reflect consumer and prepper appeal rather than deployment scale. The education incumbents have years of field deployments (IIAB, RACHEL, Kolibri) that NOMAD lacks.
- The main open-source threat to NOMAD's AI differentiation is IIAB adding Ollama/Open WebUI as an Ansible role; its architecture makes that easy. No evidence it is planned.

### Gaps
- Exact current star counts (the GitHub API was blocked; HTML counts are rounded). RACHEL GitHub activity was not found.
- Reddit sentiment from r/selfhosted, r/preppers and r/raspberry_pi: searches returned no Reddit threads.
- FreedomBox (Debian self-hosting, not offline-content focused) was not researched due to the tool budget. It is likely only a tangential competitor.
