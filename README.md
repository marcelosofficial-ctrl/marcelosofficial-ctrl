<!-- MARCELO/LAB profile — concise, evidence-led, and readable on mobile. -->
<p align="center">
  <img src="assets/profile-banner.svg" alt="MARCELO/LAB — Marcelo Ellwanger, software engineering, QA, automation and technical systems" width="100%" />
</p>

<p align="center">
  <a href="https://marcelosofficial-ctrl.github.io/portfolio/"><strong>PORTFOLIO</strong></a>
  &nbsp;·&nbsp;
  <a href="https://marcelosofficial-ctrl.github.io/portfolio/resume/software/"><strong>SOFTWARE / QA RÉSUMÉ</strong></a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/marcelo-ellwanger-10657a435/"><strong>LINKEDIN</strong></a>
</p>

<p align="center">
  <img src="https://marcelosofficial-ctrl.github.io/portfolio/profile/marcelo-profile.webp" alt="Portrait of Marcelo Ellwanger" width="156" />
</p>

# Marcelo Ellwanger

**Software Engineering · QA / Automation · Technical Systems**

> I turn real-world friction into software that earns trust.

I build practical software for real constraints: Windows diagnostics, local AI tooling, automation, computer vision, media systems and evidence-driven developer tools. My background in electrical work, operations and customer-facing roles shaped a hands-on approach to reliability, clear failure modes and explaining technical work plainly.

**Based in Japan · Open to remote and global teams**

<p align="center">
  <img src="assets/profile-signal.svg" alt="MARCELO/LAB process: curiosity, friction, systems, evidence and shipping" width="100%" />
</p>

---

## Selected work

### CrashScope — Windows diagnostics

**v1.2.0 released · v1.3 in development**

<p><a href="https://marcelosofficial-ctrl.github.io/portfolio/projects/crashscope/"><img src="https://marcelosofficial-ctrl.github.io/portfolio/shots/crashscope-overview.webp" alt="CrashScope overview showing live vitals and current workload" width="280" /></a></p>

Local-first Windows crash diagnostics for games, hardware testing and GPU-heavy workloads. Correlates Windows Event Log and Windows Error Reporting evidence, preserves incidents and creates privacy-aware support bundles.

**Evidence:** 266/266 automated .NET tests and the portable smoke check passed in public Windows CI (17 December 2026).

[Case study](https://marcelosofficial-ctrl.github.io/portfolio/projects/crashscope/) · [Source](https://github.com/marcelosofficial-ctrl/CrashScope) · [v1.2.0 release](https://github.com/marcelosofficial-ctrl/CrashScope/releases/tag/v1.2.0) · [CI evidence](https://github.com/marcelosofficial-ctrl/CrashScope/actions/runs/50098239609)

### EasyFlix — Local media library

**v1.4.0 released · MIT**

<p><a href="https://marcelosofficial-ctrl.github.io/portfolio/projects/easyflix/"><img src="https://marcelosofficial-ctrl.github.io/portfolio/shots/easyflix-home.webp" alt="EasyFlix home screen with a local media library" width="280" /></a></p>

Windows media application built around read-only indexing, removable-drive resilience, local playback state and deterministic media intake.

**Evidence:** 219/219 automated tests passed; release validation reported zero build warnings (Windows CI, 17 December 2026).

[Case study](https://marcelosofficial-ctrl.github.io/portfolio/projects/easyflix/) · [Source](https://github.com/marcelosofficial-ctrl/EasyFlix) · [v1.4.0 release](https://github.com/marcelosofficial-ctrl/EasyFlix/releases/tag/v1.4.0) · [CI evidence](https://github.com/marcelosofficial-ctrl/EasyFlix/actions/runs/50095442710)

### VektorDeck — Local AI workstation manager

**v1.0.0 public source release · MIT · no packaged installer**

<p><a href="https://marcelosofficial-ctrl.github.io/portfolio/projects/vektordeck/"><img src="https://marcelosofficial-ctrl.github.io/portfolio/shots/vektordeck-dashboard.webp" alt="VektorDeck dashboard showing machine state and runtime deck" width="280" /></a></p>

A local-first manager for GGUF model discovery, runtime safety, hardware telemetry and explainable launch recommendations.

**Evidence:** 63 tests passed, Ruff checks passed and the frontend built in Linux CI (20 November 2026). The run reported one dependency warning; it was not a test failure.

[Case study](https://marcelosofficial-ctrl.github.io/portfolio/projects/vektordeck/) · [Source](https://github.com/marcelosofficial-ctrl/VektorDeck) · [CI evidence](https://github.com/marcelosofficial-ctrl/VektorDeck/actions/runs/44705810995)

### Retro Game Vision & Resale Pipeline — Computer vision and provenance

**Field-tested private production system · public safe-core repository**

A computer-vision and market-data workflow built around evidence, provenance, uncertainty and reproducible decisions.

**Private field system:** 750+ canonical items, 1,000+ physical store observations and 1,800+ structured market observations. These figures describe the private field system, not the public demo. The public repository contains a safe core with synthetic demo data; it excludes real store photos, production marketplace adapters, private datasets and private scoring policy.

**Public validation:** 11 tests passed in public CI (21 December 2026).

[Public source](https://github.com/marcelosofficial-ctrl/Retro-Game-Vision-Pipeline) · [Case study](https://marcelosofficial-ctrl.github.io/portfolio/projects/reseller-ai/) · [CI evidence](https://github.com/marcelosofficial-ctrl/Retro-Game-Vision-Pipeline/actions/runs/50706761681)

### RevDev — Developer infrastructure

**Active development · acceptance pending · not released**

A native .NET 8 / WPF control surface for multi-project AI-assisted development, with guarded execution, durable project continuity, failure learning and a five-provider tool hub.

This is an in-development case study. No public source repository or downloadable release is claimed.

[Case study](https://marcelosofficial-ctrl.github.io/portfolio/projects/revdev/)

---

## Focused tools

- **[ExactArtifact 1.0.0](https://github.com/marcelosofficial-ctrl/ExactArtifact)** — C#/.NET SHA-256 integrity checks and deterministic directory manifests. [22 tests passed in Linux CI, 20 December 2026](https://github.com/marcelosofficial-ctrl/ExactArtifact/actions/runs/50684755754). [Case study](https://marcelosofficial-ctrl.github.io/portfolio/projects/exactartifact/).
- **[ConfigTrace 1.0.1](https://github.com/marcelosofficial-ctrl/ConfigTrace)** — Rust configuration snapshots, semantic diffs and privacy-aware redaction. [17 tests passed in Linux CI, 20 December 2026](https://github.com/marcelosofficial-ctrl/ConfigTrace/actions/runs/50684750705). [Case study](https://marcelosofficial-ctrl.github.io/portfolio/projects/configtrace/).
- **[GapTrace 1.0.0](https://github.com/marcelosofficial-ctrl/GapTrace)** — Go DNS, TCP and HTTP reachability evidence. Package tests and go vet passed in Linux CI; no aggregate test count is published. [CI evidence, 20 December 2026](https://github.com/marcelosofficial-ctrl/GapTrace/actions/runs/50684753854). [Case study](https://marcelosofficial-ctrl.github.io/portfolio/projects/gaptrace/).
- **[MinimalClock 1.0.0](https://github.com/marcelosofficial-ctrl/MinimalClock)** — Rainmeter desktop clock with a dependency-free browser version. Windows structure validation checked three Rainmeter files; this is not a numbered unit-test suite. [CI evidence, 21 December 2026](https://github.com/marcelosofficial-ctrl/MinimalClock/actions/runs/50924666845). [Case study](https://marcelosofficial-ctrl.github.io/portfolio/projects/rainmeter-clock/).

---

## Engineering approach

Start with real constraints. Preserve provenance. Make failure diagnosable. Test the boundaries. Ship only what the evidence supports.

**Toolbox:** C# / .NET · WPF · Python · Rust · Go · TypeScript / React · SQLite · GitHub Actions

**Work areas:** Windows diagnostics · QA automation · local AI · computer vision · data provenance · media systems

---

## Contact

Hiring or collaborating? [Connect on LinkedIn](https://www.linkedin.com/in/marcelo-ellwanger-10657a435/) or [view my Software / QA résumé](https://marcelosofficial-ctrl.github.io/portfolio/resume/software/).

[Explore the portfolio and case studies](https://marcelosofficial-ctrl.github.io/portfolio/).
