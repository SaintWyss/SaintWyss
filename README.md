# Santiago Vicente Scacciaferro Wyss

**Software Developer · Backend Engineering · Applied AI · Cybersecurity**

Fourth-year **Information Systems Engineering** student at **Universidad Tecnológica Nacional (UTN FRRe)** in Argentina. Currently a **Cybersecurity Research Fellow at CINAPTIC (2026–present)**, with experience in applied AI research, secure software development, and technical teaching.

I build backend services, AI-assisted systems, native Linux tools, and mobile applications. My engineering approach emphasizes **maintainable architecture, security boundaries, automated testing, and evidence-based validation**.

**Open to junior software engineering opportunities** in backend development, applied AI, and security-focused development.

**Contact:** [sanv.swyss@gmail.com](mailto:sanv.swyss@gmail.com) · [LinkedIn](https://www.linkedin.com/in/santiago-vicente-scacciaferro-wyss-48b69a223/) · [GitHub](https://github.com/SaintWyss)

---

## Technical Skills

- **Backend & APIs:** Python, FastAPI, REST APIs, Pydantic, SQLAlchemy, Alembic, OpenAPI.
- **Data & AI:** PostgreSQL, pgvector, Redis, SQLite, Retrieval-Augmented Generation (RAG), embeddings, hybrid search, LLM integration, retrieval evaluation.
- **Frontend & Desktop:** TypeScript, React, Next.js, Svelte, Rust, Tauri 2.
- **Android & Embedded:** Kotlin, Jetpack Compose, Room, C++17, ESP32-S3, LVGL.
- **Cybersecurity:** application security, authentication and authorization, access controls, threat modeling, web security testing, Kali Linux, Burp Suite, OWASP ZAP, Wireshark, Nmap.
- **Linux & Engineering Workflow:** Linux, Bash, SSH, Git, Docker, GitHub Actions, CI/CD, automated tests, observability.

## Featured Engineering Projects

### 01. [Wyss Console](https://github.com/SaintWyss/wyss-console) — Native Linux Development Workspace

A Linux desktop application for **persistent terminal sessions, development workflows, and AI-agent tooling**.

**Stack:** Rust · Tauri 2 · Svelte 5 · TypeScript · Linux · SQLite

- Implemented a native architecture with typed desktop commands, a separate terminal host, Linux PTY management, and bounded screen parsing.
- Designed explicit permission and control boundaries for sensitive operations, backed by engineering tests and technical documentation.

**Status:** Public source; actively developed. Whole-product release and installed-system acceptance remain open. [Architecture](https://github.com/SaintWyss/wyss-console/blob/main/docs/ARCHITECTURE.md) · [Current status](https://github.com/SaintWyss/wyss-console/blob/main/docs/STATUS.md)

```mermaid
flowchart LR
    UI["Svelte UI"] -->|"Tauri commands"| Core["Rust desktop core"]
    Core --> Host["Terminal host"]
    Host --> PTY["Linux PTY"]
    Host --> Screen["Screen helper"]
    Core --> Authority["Control authorities"]
```

### 02. RAG Corp — Multi-Tenant AI Knowledge Platform

An enterprise-oriented **Retrieval-Augmented Generation (RAG)** platform for document processing, knowledge retrieval, and source-grounded answers.

**Stack:** Python · FastAPI · Next.js · TypeScript · PostgreSQL · pgvector · Redis · Docker

- Built modular domain, application, and infrastructure boundaries with dependency injection, tenant-aware access control, and document retrieval workflows.
- Added OpenAPI contracts with generated TypeScript clients, automated tests, observability tooling, and **offline retrieval evaluation** using MRR, Recall@k, Hit@1, and NDCG@k.

**Status:** Private source; in development. Offline retrieval evaluation is implemented, but complete production and end-to-end validation should not be assumed.

```mermaid
flowchart LR
    Docs["Documents"] --> Embed["Parse + embed"]
    Embed --> DB[("PostgreSQL / pgvector")]
    Client["Next.js"] --> API["FastAPI + tenant access"]
    API --> Search["Hybrid retrieval"]
    DB --> Search
    Search --> LLM["LLM"]
    LLM --> Answer["Answer + citations"]
```

### 03. [Sobremesa](https://github.com/SaintWyss/sobremesa-apk) — Offline-First Android Game

A **native Android card and party game** featuring conversational decks, group activities, and karaoke. Gameplay and saved sessions work offline.

**Stack:** Kotlin · Jetpack Compose · Room · Hilt · kotlinx.serialization · Gradle

- Separated a pure Kotlin domain module from the Android app, with local persistence through Room.
- Implemented configurable decks, weighted card selection, session history, and JSON library import/export.

**Status:** Private source; [public Android APK available](https://github.com/SaintWyss/sobremesa-apk/releases/tag/v1.0-karaoke). The public repository provides installation details and releases.

```mermaid
flowchart LR
    UI["Jetpack Compose"] --> App["Android app"]
    App --> Domain["Kotlin domain"]
    App --> Data["Repositories"]
    Data --> DB[("Room / SQLite")]
    App --> JSON["JSON import / export"]
    JSON --> Data
```

## Experience & Research

### Cybersecurity Research Fellow (BAR) — CINAPTIC
**2026–present · Resistencia, Chaco, Argentina**

- Research enterprise cybersecurity controls, secure architectures, and threat intelligence.
- Analyze national and international legislation, standards, and reference frameworks for their applicability to organizations.
- Collaborate on cybersecurity proposals integrating technical controls, architectures, and applicable technologies.

### Applied AI Research Fellow (BAR) — GIESIN, UTN FRRe
**2024–2025 · Resistencia, Chaco, Argentina**

- Contributed to applied AI and data-analysis research in education, including RAG-assisted analysis of classroom observations and traceable evidence.
- Participated in research instrumentation, evidence organization, analysis, and academic writing.
- Co-authored research presented and recognized at **CoNaIISI 2025**.

### Teaching Assistant — Algorithms and Data Structures, UTN FRRe
**2023**

- Supported university-level learning in programming, algorithms, and data structures.

## More Projects

- **[Wyss](https://github.com/SaintWyss/Wyss):** Human-supervised AI assistant with deterministic action policies, audit trails, local search, and automation. Python, React, SQLite, RAG. [v1.0.0 release](https://github.com/SaintWyss/Wyss/releases/tag/v1.0.0).
- **[Güemes](https://github.com/SaintWyss/guemes-app):** Workout tracking, training plans, progress, and community features. React, TypeScript, FastAPI, PostgreSQL. Private source; public showcase.
- **[ESP32 Smart Light Panel](https://github.com/SaintWyss/esp32-smart-light-panel):** Touchscreen control of smart lighting over local Wi-Fi. C++17, ESP32-S3, LVGL, Tuya LAN; tested on specified hardware.
- **[Notion File Uploader](https://github.com/SaintWyss/Notion-File-Uploader):** Local file-metadata synchronization with Notion using Python, Docker, and Clean Architecture.
- **[Borjes](https://github.com/SaintWyss/Borjes):** Native 3D filesystem navigator for Linux, built with Rust and Bevy; principally targeted at KDE/X11.
- **[Sarmiento](https://github.com/SaintWyss/Sarmiento):** Remote-device management and secure control plane with FastAPI, PostgreSQL, Tauri, and RustDesk. Hardware acceptance remains pending.
- **[Pellegrini](https://github.com/SaintWyss/pellegrini-app):** Personal finance platform with a Python/FastAPI backend. Private source; public showcase.

## Education & Recognition

- **Information Systems Engineering** — UTN FRRe, fourth year (in progress).
- **Electromechanical Technician** — E.E.T. No. 22.
- **HackLab 2025 International CTF:** 5th place overall, team D3f4ult's legacy.
- **CoNaIISI 2025:** Recognition for research on AI-assisted analysis of observations in the flipped classroom model.
- **Languages:** Spanish (native), English (B2).

---

**Interested in building reliable software with strong backend foundations, practical AI, and security by design.**

[Explore my repositories](https://github.com/SaintWyss?tab=repositories) · [Connect on LinkedIn](https://www.linkedin.com/in/santiago-vicente-scacciaferro-wyss-48b69a223/) · [Email me](mailto:sanv.swyss@gmail.com)
