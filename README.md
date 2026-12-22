<!-- HEADER: Animated Hero Banner (local SVG) -->
<p align="center">
  <img src="assets/profile-hero.svg" alt="Vivek Ray — Computer Science × Design | Systems & Distributed Computing | Creative Technology" width="100%">
</p>

---

## About Me

**Computer Science student with a minor in Design at FLAME University, Pune.**

I work at the intersection of systems engineering and visual design—building software that is technically rigorous and genuinely enjoyable to use. My focus spans distributed computing platforms, real-time collaborative applications, and interactive experiences where the underlying architecture and the user interface are designed together.

- 🔭 **Engineering:** Distributed systems (NEURON), systems programming (C, Go, Rust), networking, full-stack development
- 🎨 **Design:** UI/UX, interaction design, visual communication, creative technology, prototyping
- ⚡ **Philosophy:** The best systems are invisible; the best interfaces feel inevitable

---

## Two Sides of My Work

<div align="center">

| Engineering | Design |
|:---:|:---:|
| <img src="https://skillicons.dev/icons?i=go,c,rust,python,git,linux" height="40" alt="Engineering stack" /> | <img src="https://skillicons.dev/icons?i=figma,html,css,js,ts,react,tailwind,vite" height="40" alt="Design stack" /> |
| **Systems Programming**<br>C, Go, Rust, Assembly (Y86) | **UI/UX Design**<br>User research, Prototyping, Design systems, Accessibility |
| **Distributed Systems**<br>Worker coordination, Fault tolerance, gRPC | **Interaction Design**<br>Micro-interactions, Motion, Responsive, Delight |
| **Workload Orchestration**<br>Fair-share scheduling, Priority aging, Resource-aware matching | **Visual Communication**<br>Typography, Colour theory, Layout, Brand identity |
| **Networking & Infrastructure**<br>TCP/IP, mDNS, TLS/mTLS, SQLite, PostgreSQL | **Creative Technology**<br>WebGL, Canvas, Phaser, Three.js, Generative art |
| **Software Architecture**<br>Clean architecture, Testing, Observability, Documentation | **User-Centred Design**<br>User flows, Wireframes, Usability, Design systems |

</div>

---

## Technical Skills

### Engineering
`Go` `C` `Rust (foundation)` `Python` `TypeScript` `JavaScript` `Assembly (Y86)`

### Distributed Systems & Networking
`gRPC` `Protocol Buffers` `WebSockets` `Server-Sent Events` `TCP/IP` `mDNS/DNS-SD` `TLS/mTLS`

### Databases & Storage
`SQLite` `PostgreSQL (Neon Serverless)` `Supabase` `Content-Addressed Storage (SHA-256)`

### Frontend & Creative Tech
`React 18` `Next.js 14 (App Router)` `Tailwind CSS` `Phaser 3` `Three.js` `ECharts` `Vite` `Wails v2`

### Design Tools & Practice
`Figma` `Principle` `Framer` `HTML/CSS` `SVG` `Canvas API` `Design Systems` `Prototyping`

### Infrastructure & Tooling
`Linux` `Git` `GitHub Actions` `Vercel` `PowerShell` `zerolog` `Vitest`

---

## Featured Projects

### NEURON — Distributed Computing Platform
**[GitHub](https://github.com/VivekRay19/NEURON)** | **Go · gRPC · SQLite · Wails/React · TLS/mTLS**

An application-aware, system-wide workload distribution platform that turns networked machines into a unified compute cluster. Workers dynamically pull tasks; leases provide fault tolerance with checkpoint/resume; a public Adapter SDK enables integration with Blender, FFmpeg, Python, and custom workloads.

**Key Engineering Challenge:** Distributing application-aware workloads across networked machines requires deep coordination between the control plane (scheduling, leases, fault tolerance) and the execution layer (adapter SDK, runtime contracts, resource isolation)—while preserving the user's ability to run unmodified applications like Blender and FFmpeg.

**Milestone Status (as of Dec 2026):**
- **20 completed milestones** (M1–M5, M7–M14, M16–M22)
- **M6 & M15 partial** — Implementation complete; physical multi-machine LAN validation pending
- **M23 in progress** — Polyglot runtime (Go/Rust/Python): Foundation + Phases 2–4 + 6–8.5 complete. Rust runtime requires Cargo to build; not tested with real binary. Physical multi-machine validation not performed.
- **M24 planned** — Zero-CLI desktop experience

**Key Implemented Capabilities:**
- Worker-pull task scheduling with fair-share, priority aging, resource-aware matching
- Lease-based fault tolerance with fencing, heartbeat renewal, checkpoint/resume (Monte Carlo Pi)
- TLS/mTLS for all remote communication, mTLS worker enrollment, dashboard auth/RBAC, audit logging
- Adapter SDK with Blender (frame/tile rendering), FFmpeg (transcode/segment/concat), Python AI inference
- Native Windows desktop app (Wails v2, React 18, NSIS installer)

**Honest Limitations:**
- Mandelbrot checkpointing not implemented
- Race detector unavailable on Windows (no 64-bit GCC); race verification not claimed
- Physical LAN validation not executed (requires 4 laptops)
- Adapter execution compiled into binaries; dynamic plugin loading not implemented
- System tray, Windows auto-start, native notifications, update checker — configuration exists; implementation pending

---

## Project Gallery

<div align="center">

### NEURON — Flagship Engineering Project

| Preview | Description | Stack | Links |
|:---:|:---|:---|:---|
| <img src="https://raw.githubusercontent.com/VivekRay19/NEURON/master/desktop/frontend/public/screenshot-dashboard.png" width="400" alt="NEURON Desktop Dashboard" /> | **NEURON Desktop Dashboard** — Real-time cluster monitoring with live worker cards, job queue visualization, and WebSocket-driven state updates. Built with Wails v2, React 18, and embedded Go backend. | `Go` `React 18` `Wails v2` `WebSocket` `Tailwind` | [Repo](https://github.com/VivekRay19/NEURON) • [Docs](https://github.com/VivekRay19/NEURON/tree/master/docs) |

</div>

---

<div align="center">

| Project | Preview | Description | Stack | Links |
|:---:|:---:|:---:|:---|:---|
| **VibeSync** | <img src="https://opengraph.githubassets.com/1/VivekRay19/VibeSync" width="320" alt="VibeSync preview" /> | Real-time collaborative music listening. Synchronized playback via SSE, drift-corrected audio engine, multi-provider catalog (Audius, YouTube, Verome), HMAC-SHA256 signed sessions, shared democratic queue, synced lyrics. | `Next.js 14` `React 18` `TypeScript` `Neon PostgreSQL` `SSE` `Tailwind` | [Repo](https://github.com/VivekRay19/VibeSync) • [Live](https://vibe-sync-hazel.vercel.app) |
| **Displacement Explorer** | <img src="https://opengraph.githubassets.com/1/VivekRay19/displacement-explorer" width="320" alt="Displacement Explorer preview" /> | Independent academic data visualization platform for forced displacement research. UNHCR API v0 integration, source traceability with APA citations, 3D globe, multi-source crosswalks, exports (Excel/Word/CSV). Not an official UNHCR product. | `Next.js 14` `TypeScript` `ECharts` `Three.js` `Fuse.js` `Tailwind` | [Repo](https://github.com/VivekRay19/displacement-explorer) • [Live](https://displacement-explorer.vercel.app) |
| **Who Is The Imposter?** | <img src="https://raw.githubusercontent.com/VivekRay19/who-is-the-imposter/main/public/images/animals/tiger.jpg" width="320" alt="Who Is The Imposter preview" /> | Offline-first pass-the-phone party game. 520+ words across 13 categories, natural balanced clue engine, multi-impostor support, persistent scoring, procedural Web Audio sound synthesis. | `React 18` `Vite` `TypeScript` `Tailwind` `Canvas Confetti` `Web Audio API` | [Repo](https://github.com/VivekRay19/who-is-the-imposter) • [Live](https://who-is-the-imposter-blush.vercel.app) |
| **ABYSS INC.** | <img src="https://raw.githubusercontent.com/VivekRay19/abyss-inc/main/Underwater%20Drilling%20Expedition.png" width="320" alt="ABYSS INC preview" /> | 3D environmental strategy game with single-player narrative and two-player online cooperative mode (Operations Director + Marine Scientist). Real-time sync via Supabase Realtime. | `Three.js` `Vite` `TypeScript` `Supabase Realtime` | [Repo](https://github.com/VivekRay19/abyss-inc) • [Live](https://abyss-inc.vercel.app) |
| **Island Haat** | <img src="https://raw.githubusercontent.com/VivekRay19/islandhaat/main/public/assets/intro_background.jpg" width="320" alt="Island Haat preview" /> | Peaceful tile-building game inspired by the traditional Indian haat. 2.5D isometric placement (Phaser 3), cultural connect engine, 2D top-down event mini-games (fire/festival), emergent island identity. | `Phaser 3.88` `TypeScript 5.7` `Vite 6.2` `Web Audio API` `Procedural Canvas` | [Repo](https://github.com/VivekRay19/islandhaat) • [Live](https://islandhaat.vercel.app) |

</div>

---

## Selected Design & Interface Work

Three case studies demonstrating how design decisions shape the software I build.

---

### Case Study 1 — NEURON: Product UI/UX

**Design Challenge:** How to present complex distributed systems state (workers, jobs, tasks, leases, network health) in a desktop dashboard that remains readable under high load while giving operators precise control.

**My Approach:**
- **Information hierarchy:** Primary cluster health at top; worker cards with live metrics (CPU, memory, slots, lease count) below; job queue with real-time progress bars; activity feed for audit trail.
- **Progressive disclosure:** Summary cards expand to detailed views; WebSocket-driven live updates avoid polling noise.
- **Colour-coded states:** Gold for active/healthy, lavender for pending, cyan for network, with semantic red only for failures.
- **Responsive desktop layout:** Sidebar navigation, content area adapts to window size, single-binary Wails deployment.

**Implementation:**
- Wails v2 (Go + React 18) with embedded assets for single-binary distribution.
- Zustand for client state; WebSocket for real-time coordinator→UI push.
- Tailwind CSS for utility-first styling; custom gold/lavender/cyan palette matching the NEURON brand.
- Desktop-specific features: NSIS installer, NSIS installer, background service management, system tray (stubbed).

**Screenshots:**
| Desktop Dashboard | Cluster Management | Guided Onboarding |
|:---:|:---:|:---:|
| <img src="https://raw.githubusercontent.com/VivekRay19/NEURON/master/desktop/frontend/public/screenshot-dashboard.png" width="300" alt="NEURON Desktop Dashboard" /> | <img src="https://raw.githubusercontent.com/VivekRay19/NEURON/master/desktop/frontend/public/screenshot-cluster.png" width="300" alt="NEURON Cluster Management" /> | <img src="https://raw.githubusercontent.com/VivekRay19/NEURON/master/desktop/frontend/public/screenshot-onboarding.png" width="300" alt="NEURON Guided Onboarding" /> |

**Explore:** [Repository](https://github.com/VivekRay19/NEURON) • [Documentation](https://github.com/VivekRay19/NEURON/tree/master/docs) • [Adapter SDK](https://github.com/VivekRay19/NEURON/tree/master/pkg/adapter)

---

### Case Study 2 — Displacement Explorer: Data Experience

**Design Challenge:** How to make forced displacement data—geographically distributed, temporally evolving, and sourced from conflicting agencies—explorable and trustworthy for researchers and students.

**My Approach:**
- **Source transparency first:** Every figure opens a "Source Trace" panel showing the original value, publisher, reporting period, definitions, and full APA citation.
- **Explain before showing:** Each situation opens with a 4-part brief (What, Why, When, How) before any charts.
- **Multi-source crosswalks:** Side-by-side comparison of UNHCR vs. government data (e.g., 63,162 vs. 1,01,005 for Sri Lankan refugees in India, 2016) without artificial averaging.
- **3D globe + 2D charts:** React-globe.gl for geographical context; ECharts for temporal trends; Fuse.js for fuzzy search across situations.

**Implementation:**
- Next.js 14 (App Router) + TypeScript strict mode.
- UNHCR API v0 ingestion pipeline with Zod validation; client-side exports (Excel, Word, CSV, chart images).
- Semantic colour palette: Refugees (blue), Asylum (amber), IDPs (terracotta), Stateless (violet).
- LocalStorage for "My Collection" notes and number formatting preferences (Indian vs. international).

**Screenshots:**
| Interactive Globe | Situation Dossier | Source Comparison |
|:---:|:---:|:---:|
| <img src="https://raw.githubusercontent.com/VivekRay19/displacement-explorer/main/public/screenshot-globe.png" width="300" alt="Displacement Explorer Globe" /> | <img src="https://raw.githubusercontent.com/VivekRay19/displacement-explorer/main/public/screenshot-dossier.png" width="300" alt="Displacement Explorer Dossier" /> | <img src="https://raw.githubusercontent.com/VivekRay19/displacement-explorer/main/public/screenshot-compare.png" width="300" alt="Displacement Explorer Compare" /> |

**Explore:** [Repository](https://github.com/VivekRay19/displacement-explorer) • [Live Demo](https://displacement-explorer.vercel.app) • [Documentation](https://github.com/VivekRay19/displacement-explorer/tree/main/docs)

*Note: This is an independent academic research project. It is not an official UNHCR product.*

---

### Case Study 3 — Island Haat: Game Experience Design

**Design Challenge:** Create a peaceful, culturally rooted game where tile-placement strategy, resource trading, and community events feel unified—not like separate mini-games bolted together.

**My Approach:**
- **Two-layer unity:** The isometric island (Layer 1) and 2D event scenes (Layer 2) share the same visual language—procedurally generated tiles, hand-crafted cultural symbols, procedural audio.
- **Cultural Connect Engine:** Placing complementary buildings (Farm + Music Pavilion → Festival Connection) creates glowing resonance arcs; the island's identity title updates dynamically from "Modest Farming Isle" to "Sanctuary of Bountiful Melody" based on what you build.
- **Emergent identity, not preset classes:** No predefined civilizations. Your island's culture emerges from the resources you discover, the trades you make, and how you handle fires and festivals.
- **Peaceful conflict resolution:** Fires are fought with water buckets, not weapons; festivals reward harmony points, not combat XP.

**Implementation:**
- Phaser 3.88 for 2.5D isometric rendering + Arcade Physics for 2D events.
- Procedural Canvas renderer generates all tile textures, spritesheets, and UI glyphs at boot—zero external asset dependencies.
- Web Audio API procedural synthesis: wooden tile thuds, splash effects, sitar-like arpeggios, victory fanfares.
- TypeScript 5.7 strict mode; Vite 6.2; data-driven cultural registry (20 symbols, 8 resources, 13 connection recipes).

**Screenshots:**
| Isometric Island View | Central Haat Trading | Fire Mini-Game |
|:---:|:---:|:---:|
| <img src="https://raw.githubusercontent.com/VivekRay19/islandhaat/main/public/assets/intro_background.jpg" width="300" alt="Island Haat Island View" /> | <img src="https://raw.githubusercontent.com/VivekRay19/islandhaat/main/public/assets/intro_background_clean.jpg" width="300" alt="Island Haat Haat Scene" /> | <img src="https://raw.githubusercontent.com/VivekRay19/islandhaat/main/public/assets/intro_background_clean.jpg" width="300" alt="Island Haat Fire Event" /> |

**Explore:** [Repository](https://github.com/VivekRay19/islandhaat) • [Live Demo](https://islandhaat.vercel.app) • [Design Doc](https://github.com/VivekRay19/islandhaat/blob/main/DESIGN.md)

---

## Currently Building

- **NEURON M23** — Polyglot execution runtime: Rust native runtime with JSON-lines protocol, circuit breakers, Go/Rust interoperability, telemetry persistence, dashboard monitoring. *Foundation and hardening phases complete; Rust binary not tested on real hardware; physical multi-machine validation pending.*
- **NEURON M24** — Zero-CLI desktop experience: guided onboarding, secure pairing, process supervision, desktop cluster management, installer. *Planned; depends on M23 completion.*

---

## GitHub Achievements

<p align="center">
  <img src="https://github.githubassets.com/assets/quickdraw-default-39c6aec8ff89.png" alt="Quickdraw" width="48" height="48" />
  <br>
  <strong>Quickdraw</strong> — Opened a pull request within 5 minutes of a repository's creation.
</p>

---

## Connect With Me

<p align="center">
  <a href="https://www.linkedin.com/in/vivekray2006">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:vivekray2519@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://github.com/VivekRay19">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</p>

---

<!-- FOOTER: Animated Divider (local SVG) -->
<p align="center">
  <img src="assets/profile-divider.svg" alt="Footer divider — Computer Science × Design" width="100%">
</p>

<p align="center">
  <em>Pune, India · Computer Science × Design · FLAME University · <a href="https://github.com/VivekRay19">github.com/VivekRay19</a></em>
</p>