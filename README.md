# Vivek Ray

**Systems-Focused Developer · Distributed Computing · Full-Stack Development**

Building reliable software that operates close to the metal and scales across networks.

---

## About Me

Computer Science student from Pune, India. I work across the stack—from low-level systems (Y86 assembly, socket networking, OS internals) to distributed platforms (NEURON) and real-time collaborative applications (VibeSync). My focus is on understanding how software actually executes on hardware, and applying that knowledge to build practical, complete products.

---

## Technical Skills

### Systems & Languages
`Go` `C` `Rust (foundation)` `Python` `TypeScript` `JavaScript` `Assembly (Y86)`

### Distributed Systems & Networking
`gRPC` `Protocol Buffers` `WebSockets` `Server-Sent Events` `TCP/IP` `mDNS/DNS-SD` `TLS/mTLS`

### Databases & Storage
`SQLite` `PostgreSQL (Neon Serverless)` `Supabase` `Content-Addressed Storage (SHA-256)`

### Frontend & Web
`React 18` `Next.js 14 (App Router)` `Tailwind CSS` `Phaser 3` `Three.js` `ECharts` `Vite` `Wails v2`

### Infrastructure & Tooling
`Linux` `Git` `GitHub Actions` `Vercel` `PowerShell` `zerolog` `Vitest`

### Domains
Distributed Computing · Workload Orchestration · Fault Tolerance · Real-time Collaboration · Data Visualization · Game Development

---

## Featured Projects

### NEURON — Distributed Computing Platform
**[GitHub](https://github.com/VivekRay19/NEURON)** | **Go · gRPC · SQLite · Wails/React · TLS/mTLS**

An application-aware, system-wide workload distribution platform that turns networked machines into a unified compute cluster. Workers dynamically pull tasks; leases provide fault tolerance with checkpoint/resume; a public Adapter SDK enables integration with Blender, FFmpeg, Python, and custom workloads.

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

| Project | Description | Stack | Links |
|---------|-------------|-------|-------|
| **VibeSync** | Real-time collaborative music listening. Synchronized playback via SSE, drift-corrected audio engine, multi-provider catalog (Audius, YouTube, Verome), HMAC-SHA256 signed sessions, shared democratic queue, synced lyrics. | `Next.js 14` `React 18` `TypeScript` `Neon PostgreSQL` `SSE` `Tailwind` | [Repo](https://github.com/VivekRay19/VibeSync) · [Live](https://vibe-sync-hazel.vercel.app) |
| **Displacement Explorer** | Independent academic data visualization platform for forced displacement research. UNHCR API v0 integration, source traceability with APA citations, 3D globe, multi-source crosswalks, exports (Excel/Word/CSV). Not an official UNHCR product. | `Next.js 14` `TypeScript` `ECharts` `Three.js` `Fuse.js` `Tailwind` | [Repo](https://github.com/VivekRay19/displacement-explorer) · [Live](https://displacement-explorer.vercel.app) |
| **Who Is The Imposter?** | Offline-first pass-the-phone party game. 520+ words across 13 categories, natural balanced clue engine, multi-impostor support, persistent scoring, procedural Web Audio sound synthesis. | `React 18` `Vite` `TypeScript` `Tailwind` `Canvas Confetti` `Web Audio API` | [Repo](https://github.com/VivekRay19/who-is-the-imposter) · [Live](https://who-is-the-imposter-blush.vercel.app) |
| **ABYSS INC.** | 3D environmental strategy game with single-player narrative and two-player online cooperative mode (Operations Director + Marine Scientist). Real-time sync via Supabase Realtime. | `Three.js` `Vite` `TypeScript` `Supabase Realtime` | [Repo](https://github.com/VivekRay19/abyss-inc) · [Live](https://abyss-inc.vercel.app) |
| **Island Haat (Cultural Islands)** | Peaceful tile-building game inspired by the traditional Indian haat. 2.5D isometric placement (Phaser 3), cultural connect engine, 2D top-down event mini-games (fire/festival), emergent island identity. | `Phaser 3.88` `TypeScript 5.7` `Vite 6.2` `Web Audio API` `Procedural Canvas` | [Repo](https://github.com/VivekRay19/islandhaat) · [Live](https://islandhaat.vercel.app) |

---

## Currently Building

- **NEURON M23** — Polyglot execution runtime: Rust native runtime with JSON-lines protocol, circuit breakers, Go/Rust interoperability, telemetry persistence, dashboard monitoring. *Foundation and hardening phases complete; Rust binary not tested on real hardware; physical multi-machine validation pending.*
- **NEURON M24** — Zero-CLI desktop experience: guided onboarding, secure pairing, process supervision, desktop cluster management, installer. *Planned; depends on M23 completion.*

---

## GitHub Achievements

![Quickdraw](https://github.githubassets.com/assets/quickdraw-default-39c6aec8ff89.png) **Quickdraw** — Opened a pull request within 5 minutes of a repository's creation.

---

## Connect With Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vivekray2006)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:vivekray2519@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/VivekRay19)

---

*Pune, India · Computer Science Student · [github.com/VivekRay19](https://github.com/VivekRay19)*