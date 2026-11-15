<h1 align="left">Santiago Vicente Scacciaferro Wyss</h1>

<h3 align="left">
  Software Developer · Backend Engineering · Applied AI · Cybersecurity
</h3>

<p align="left">
  <i>“Building reliable software through thoughtful architecture, secure design, and intelligent automation.”</i>
</p>

<p align="left">
  <a href="https://www.linkedin.com/in/santiago-vicente-scacciaferro-wyss-48b69a223/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:sanv.swyss@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

<p align="left">
  <img src="https://img.shields.io/badge/Clean%20%2F%20Hexagonal-2EA043?style=flat-square&logo=github&logoColor=white" alt="Clean and Hexagonal Architecture" />
  <img src="https://img.shields.io/badge/Security%20by%20Design-FF2D55?style=flat-square&logo=securityscorecard&logoColor=white" alt="Security by Design" />
  <img src="https://img.shields.io/badge/AI%20Engineering-6E40C9?style=flat-square&logo=googlegemini&logoColor=white" alt="AI Engineering" />
  <img src="https://img.shields.io/badge/Testing%20%26%20Observability-007ACC?style=flat-square&logo=githubactions&logoColor=white" alt="Testing and Observability" />
</p>

---

<table>
<tr>
<td width="62%" valign="top">


<h2>🧠 About Me</h2>

<p>
  I'm a <b>fourth-year Information Systems Engineering student</b>
  at <b>Universidad Tecnológica Nacional (UTN FRRe), Argentina</b>
  and currently a <b>Cybersecurity Fellow</b>.
</p>

<p>
  I develop software across <b>backend systems, applied AI,
  desktop applications, and embedded systems</b>,
  with an emphasis on architecture, security, and maintainability.
</p>

<p>
  I work primarily in <b>Linux-based environments</b>,
  using Bash, Git, SSH, Docker, and terminal-driven workflows
  for development, testing, and automation.
</p>

<p>
  <b>⚙️ Backend Engineering</b><br/>
  REST APIs, database design, authentication,
  authorization, and service development.
</p>

<p>
  <b>🧠 Applied AI &amp; RAG</b><br/>
  LLM integration, retrieval pipelines, hybrid search,
  AI agents, and evaluation.
</p>

<p>
  <b>🧱 Software Architecture &amp; Quality</b><br/>
  Clean/Hexagonal Architecture, SOLID, GRASP,
  automated testing, and observability.
</p>

<p>
  <b>🛡️ Cybersecurity</b><br/>
  Application security, access control,
  security testing, and defensive engineering.
</p>

<p>
  I also contribute to <b>academic research in applied AI</b>
  and serve as a <b>Teaching Assistant in Algorithms
  and Data Structures</b>.
</p>

</td>
<td width="38%" valign="top">

<h2>🧰 Tech Stack &amp; Tools</h2>

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=111111" alt="Linux" />
</p>

<p>
  <b>🐧 Linux, DevOps &amp; Infrastructure</b><br/>
  Linux · Bash · SSH · Git · Docker · GitHub Actions · CI/CD · CLI Tools
</p>

<p>
  <b>⚙️ Backend Development</b><br/>
  Python · FastAPI · REST APIs · SQLAlchemy · Alembic · OpenAPI
</p>

<p>
  <b>🗄️ Databases &amp; Storage</b><br/>
  PostgreSQL · pgvector · Redis · SQLite
</p>

<p>
  <b>💻 Frontend &amp; Desktop</b><br/>
  TypeScript · React · Next.js · Svelte · Rust · Tauri
</p>

<p>
  <b>🧠 AI Engineering</b><br/>
  Retrieval-Augmented Generation (RAG) · LLM Integration · Embeddings · Hybrid Search · AI Agents
</p>

<p>
  <b>🛡️ Security &amp; Quality</b><br/>
  Authentication &amp; Authorization · RBAC · Automated Testing · API Security · Security Auditing
</p>

</td>
</tr>
</table>

---

<h2>🚀 Featured Engineering Projects</h2>

<table>
<tr>
<td valign="top">

<h3><a href="https://github.com/SaintWyss/wyss-console">Wyss Console</a></h3>

<p><b>Native Linux Development Workspace</b> · Public · In Development</p>

<p>
  A desktop environment for developer workflows, bringing together
  <b>persistent terminals, AI-agent tools, and provider configuration</b>
  in a native Linux application.
</p>

<p><b>Stack:</b> Rust · Tauri 2 · Svelte 5 · TypeScript · Linux</p>

<ul>
  <li><b>Desktop engineering:</b> Native application architecture with a Svelte frontend and Rust/Tauri backend.</li>
  <li><b>Developer tooling:</b> Terminal-oriented workflows, agent integrations, and provider management.</li>
  <li><b>Quality &amp; security:</b> Permission-aware desktop APIs, engineering documentation, and automated checks.</li>
</ul>

<p><sub>Actively developed; acceptance on installed Linux systems is ongoing.</sub></p>

<p><a href="https://github.com/SaintWyss/wyss-console"><b>View source code →</b></a></p>

</td>
</tr>
</table>

<h4>Wyss Console · Architecture at a Glance</h4>

```mermaid
flowchart LR
    UI["Svelte UI"] -->|"Typed Tauri commands"| Core["Rust / Tauri 2"]
    Core --> Host["Terminal Host"]
    Host --> PTY["Linux PTY"]
    Host --> Screen["Screen Helper"]
    Core --> P1["P1 Authority"]
    Core -. "Guarded access" .-> P2["F8 / P2 Authority"]
```

---


<table>
<tr>
<td valign="top">

<h3>RAG Corp</h3>

<p><b>Multi-Tenant Retrieval-Augmented Generation Platform</b> · Private · In Development</p>

<p>
  An enterprise-oriented knowledge platform for <b>document ingestion,
  hybrid retrieval, and AI-generated answers grounded in source documents</b>,
  with tenant-aware access boundaries and evaluation tooling.
</p>

<p><b>Stack:</b> Python · FastAPI · Next.js · TypeScript · PostgreSQL · pgvector · Redis · Docker</p>

<ul>
  <li><b>RAG &amp; data:</b> Embeddings, vector retrieval, hybrid search, reranking, and source citations.</li>
  <li><b>Architecture &amp; security:</b> Domain/application/infrastructure boundaries, dependency injection, authentication, and authorization.</li>
  <li><b>Quality &amp; platform:</b> Offline retrieval metrics (MRR, Recall@k, NDCG@k), OpenAPI/Orval contracts, CI, and observability tooling.</li>
</ul>

<p><sub>Private source code. Full end-to-end and external deployment validation is still environment-dependent.</sub></p>

</td>
</tr>
</table>

<h4>RAG Corp · Architecture at a Glance</h4>

```mermaid
flowchart LR
    Docs["Documents"] --> Process["Parse + Embed"]
    Process --> Store[("PostgreSQL / pgvector")]
    UI["Next.js"] --> API["FastAPI"]
    API --> Guard["Tenant Access"]
    Guard --> Retrieve["Hybrid Retrieval"]
    Store --> Retrieve
    Retrieve --> Rank["Reranking"]
    Rank --> Answer["LLM + Source Citations"]
```

---


<table>
<tr>
<td valign="top">

<h3><a href="https://github.com/SaintWyss/sobremesa-apk">Sobremesa</a></h3>

<p><b>Offline-First Android Card &amp; Party Game</b> · Public APK · Private Source</p>

<p>
  A native Android game for conversation cards, group activities, and karaoke,
  with <b>custom decks, persistent sessions, and offline gameplay</b>.
</p>

<p><b>Stack:</b> Kotlin · Jetpack Compose · Room · Hilt · kotlinx.serialization · Gradle</p>

<ul>
  <li><b>Android development:</b> Declarative UI with Jetpack Compose and local persistence using Room.</li>
  <li><b>Modular design:</b> Pure Kotlin domain module separated from the Android application module.</li>
  <li><b>Product features:</b> Deck creation, weighted card selection, session history, and JSON import/export.</li>
</ul>

<p>
  <a href="https://github.com/SaintWyss/sobremesa-apk"><b>Project showcase →</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/SaintWyss/sobremesa-apk/releases/tag/v1.0-karaoke"><b>Download Android APK →</b></a>
</p>

</td>
</tr>
</table>

<h4>Sobremesa · Architecture at a Glance</h4>

```mermaid
flowchart LR
    UI["Jetpack Compose"] --> App["Android App / ViewModels"]
    App --> Domain["Kotlin Domain Rules"]
    App --> Repo["Data Repositories"]
    Repo --> DB[("Room / SQLite")]
    App --> Transfer["JSON Import / Export"]
    Transfer --> Repo
```


<h2>🧩 More Projects</h2>

| Project | Focus &amp; Technologies |
|---|---|
| [Wyss](https://github.com/SaintWyss/Wyss) | Human-supervised AI assistant · Python, React, SQLite, RAG, automation policies |
| [Güemes](https://github.com/SaintWyss/guemes-app) | Workout tracking and progression · React, TypeScript, FastAPI, PostgreSQL · Private source, public showcase |
| [ESP32 Smart Light Panel](https://github.com/SaintWyss/esp32-smart-light-panel) | Touchscreen smart lighting controller · C++17, ESP32-S3, LVGL, Tuya LAN |
| [Notion File Uploader](https://github.com/SaintWyss/Notion-File-Uploader) | Local file metadata synchronization · Python, Notion API, Docker, Clean Architecture |
| [Borjes](https://github.com/SaintWyss/Borjes) | 3D Linux filesystem navigation · Rust, Bevy, KDE/X11 |
| [Sarmiento](https://github.com/SaintWyss/Sarmiento) | Remote device management · FastAPI, PostgreSQL, Tauri, RustDesk · Hardware acceptance pending |
| [Pellegrini](https://github.com/SaintWyss/pellegrini-app) | Personal and household finance platform · Python, FastAPI, SQLAlchemy · Private source, public showcase |

<h2>🛠️ Core Engineering Principles</h2>

<ul>
  <li><b>🎯 Evidence-Driven Engineering</b> — Use benchmarks, evaluation metrics, and reproducible checks to guide technical decisions.</li>
  <li><b>🧭 Maintainable Architecture</b> — Apply Clean/Hexagonal Architecture and SOLID/GRASP to keep domain logic testable and reduce coupling.</li>
  <li><b>🛡️ Security by Design</b> — Consider authentication, least privilege, access boundaries, auditability, and data-leak prevention throughout development.</li>
  <li><b>🧪 Quality Gates</b> — Use automated testing, API contracts, code review, and CI/CD checks to catch regressions early.</li>
</ul>

<h2>🎓 Experience, Research &amp; Recognition</h2>

<ul>
  <li><b>Cybersecurity Fellow — Current:</b> Ongoing cybersecurity fellowship, with an interest in application security and defensive engineering.</li>
  <li><b>Research Assistant — GIESIN, UTN FRRe:</b> Applied AI for education, including retrieval-based analysis and traceable evidence from classroom observations.</li>
  <li><b>CoNaIISI 2025:</b> Recognition for research on AI-assisted analysis of observations in the flipped classroom model.</li>
  <li><b>Teaching Assistant:</b> Algorithms and Data Structures at UTN FRRe.</li>
  <li><b>HackLab 2025:</b> Top-five overall finish in a cybersecurity CTF competition.</li>
</ul>

---

<p align="left">
  <b>Open to junior software engineering opportunities</b>
  in backend development, applied AI, and security-oriented software engineering.
</p>

<p align="left">
  I enjoy solving real-world problems, designing maintainable systems,
  and turning technical ideas into working software.
</p>

<p align="left">
  <a href="https://www.linkedin.com/in/santiago-vicente-scacciaferro-wyss-48b69a223/"><b>Connect on LinkedIn</b></a>
  &nbsp;·&nbsp;
  <a href="mailto:sanv.swyss@gmail.com"><b>Contact me</b></a>
</p>
