<div align="center">

<picture>
  <source media="(max-width: 600px)" srcset="options/option_3/assets/terminal-hero-mobile.svg">
  <img src="options/option_3/assets/terminal-hero.svg" width="900" alt="Dark live terminal profile for Sushant Nemade with an animated SN Signal Core and professional system information">
</picture>

[Mission](#01--mission) &nbsp;&middot;&nbsp; [Architecture](#02--delivery-architecture) &nbsp;&middot;&nbsp; [Featured systems](#03--featured-engineering-systems) &nbsp;&middot;&nbsp; [Portfolio](#04--portfolio-map) &nbsp;&middot;&nbsp; [Research](#05--research-case-studies) &nbsp;&middot;&nbsp; [Contact](#07--contact)

</div>

## 01 / Mission

I translate ambiguous business and operational problems into structured, responsible and usable AI, analytics and automation solutions.

Based in Erlangen, Germany, I bring experience across healthcare technology, applied research, enterprise applications and industrial environments. My focus is not a single model or tool; it is the full path from discovery and evaluation to a system people can understand, govern and adopt.

<picture>
  <source media="(max-width: 600px)" srcset="options/option_3/assets/capability-deck-mobile.svg">
  <img src="options/option_3/assets/capability-deck.svg" width="900" alt="Dark capability command deck covering Python, SQL, AI and machine learning, GenAI, analytics, automation and delivery">
</picture>

## 02 / Delivery architecture

<picture>
  <source media="(max-width: 600px)" srcset="options/option_3/assets/system-architecture-mobile.svg">
  <img src="options/option_3/assets/system-architecture.svg" width="900" alt="Animated pseudo-3D architecture showing Discover, Evaluate, Build, Validate and Adopt under Responsible AI, GDPR and human oversight">
</picture>

The moving signal represents work progressing through five delivery stages. The architecture is generated locally as SVG, remains fully readable without animation, and disables motion when reduced-motion is requested.

**System inputs:** uncertain requirements, operational constraints and available evidence.

**System outputs:** evaluated, reproducible and usable AI or automation workflows.

**Control plane:** Responsible AI, GDPR awareness and human oversight.

## 03 / Featured engineering systems

<picture>
  <source media="(max-width: 600px)" srcset="options/option_3/assets/project-board-mobile.svg">
  <img src="options/option_3/assets/project-board.svg" width="900" alt="Dark systems board showing four public AI engineering, security and privacy-focused projects">
</picture>

### [Applied AI Systems Portfolio](https://github.com/Sushant-Nemade/applied-ai-systems-portfolio)

Eight self-hosted FastAPI workflows for document QA, sentiment analysis, news extraction, PR review, research, voice, RAG evaluation and LLM guardrails. The repository includes local-model defaults, bounded inputs, source provenance, API authentication, tests and CI.

**Stack:** Python, FastAPI, Ollama, Docker | **Status:** Tested reference implementation

### [ForgeAI Production Engine](https://github.com/Sushant-Nemade/forgeai-production-engine)

An auditable control plane that converts constrained product briefs into typed contracts and security-gated execution results. It demonstrates async orchestration, explicit state transitions, PostgreSQL persistence, JWT authentication, migrations, CI and Prometheus/Grafana telemetry.

**Stack:** Python, FastAPI, PostgreSQL, Prometheus | **Status:** Production-oriented architecture

### [Security Checker](https://github.com/Sushant-Nemade/security-checker)

A local secret-scanning CLI and browser tool that redacts detected values, supports configurable rules and exports SARIF for GitHub code scanning. It keeps source content local and documents the boundary between screening signals and confirmed findings.

**Stack:** TypeScript, SARIF, GitHub Actions, DevSecOps | **Status:** Working developer tool

### [Subscription Auditor](https://github.com/Sushant-Nemade/subscription-auditor)

A browser-local application that parses CSV or text-based PDF statements and estimates recurring monthly or annual payments. Financial files remain on the device, and the detector's assumptions and false-positive risks are documented.

**Stack:** TypeScript, Next.js, CSV/PDF processing, local-first design | **Status:** Tested local-first application

## 04 / Portfolio map

The portfolio is grouped by engineering signal rather than chronology. Public previews use fictional data unless a repository explicitly documents configured integrations.

### Public demos

The current references below are publicly hosted on GitHub Pages and do not require my local computer to be running. Private APIs and AI credentials are not exposed. Older Cloudflare mirrors are historical snapshots, not the current security-patched builds.

| Project | Public access | Reference scope |
| --- | --- | --- |
| [Cloud Agent Patterns](https://github.com/Sushant-Nemade/cloud-agent-patterns) | [Open interactive demo](https://sushant-nemade.github.io/cloud-agent-patterns/) | Three verified Cloud Run paths covering structured evaluation, document grounding and BigQuery vector retrieval; browser examples use fixed responses |
| AI Blog Publisher | [Open demo](https://sushant-nemade.github.io/ai-blog-publisher/) | Synthetic article reader |
| GitPulse | [Open demo](https://sushant-nemade.github.io/gitpulse/) | Fictional audience dashboard |
| Market Insight | [Open demo](https://sushant-nemade.github.io/MarketInsight/) | Fictional financial research |
| TravelBrain | [Open demo](https://sushant-nemade.github.io/TravelBrain/) | Browser planner; illustrative budgets |
| Airbnb Price Workbench | [Open model](https://sushant-nemade.github.io/airbnb-price-workbench/) | Actual browser ONNX inference; NYC2019 benchmark |
| Boston Housing Research Workbench | [Open model](https://sushant-nemade.github.io/boston-housing-workbench/) | Actual ONNX inference; historical tract medians, not current valuations |
| Enterprise Hybrid RAG Workbench | [Open workbench](https://sushant-nemade.github.io/enterprise-hybrid-rag-workbench/) | 4-mode hybrid retrieval, RBAC & NLI faithfulness benchmark |
| Enterprise Hybrid Data Copilot | [Open console](https://sushant-nemade.github.io/enterprise-hybrid-data-copilot/) | SQL + RAG router, freshness gate & numerical verifier |
| Portfolio Maintenance Controller | [Open console](https://sushant-nemade.github.io/autonomous-quality-redteam-harness/) | Noon-Berlin guarded automatic delivery; actual evidence separated from legacy fixtures |
| Doclify | [Download CLI](https://github.com/Sushant-Nemade/Doclify/releases/tag/v0.3.0-reference) | Installable tool, not a hosted upload service |

### Production-oriented AI engineering

- [Applied AI Systems Portfolio](https://github.com/Sushant-Nemade/applied-ai-systems-portfolio) - self-hosted AI services with retrieval, evaluation, guardrails and local inference.
- [ForgeAI Production Engine](https://github.com/Sushant-Nemade/forgeai-production-engine) - typed multi-agent orchestration with fail-closed QA, persistence and observability.
- [Enterprise Hybrid RAG Workbench](https://github.com/Sushant-Nemade/enterprise-hybrid-rag-workbench) - 4-mode hybrid retrieval (SQLite FTS5 BM25, 384-d ONNX embeddings, Reciprocal Rank Fusion k=60 and Cross-Encoder reranking), pre-retrieval RBAC, freshness gating, passage-level NLI claim verification and SHA-256 digest-bound HITL review across 50 benchmark cases (top-5 retrieval coverage 1.0000 vs 0.6471 lexical-only, MRR@10 0.9853, NDCG@10 0.9891, passage claim support 0.9868 and 0.0000 RBAC leakage); local CPU ONNX execution verified, external cloud LLM connectors unconfigured.
- [Enterprise Hybrid Data Copilot](https://github.com/Sushant-Nemade/enterprise-hybrid-data-copilot) - decision-support copilot bridging 4 relational SQLite KPI tables and 16 operational SOP passages with pre-query data-freshness and null-ratio gates, AST-validated read-only parameterized SQL, deterministic numerical grounding verification and a SHA-256 digest-bound HITL approval state machine (`DRAFT -> PENDING_APPROVAL -> APPROVED / REJECTED`) across a 40-query Build-vs-Adopt benchmark (1.0000 SQL execution rate, 1.0000 numerical parity vs 0.5100 ungoverned Prompt-to-SQL, 1.0000 stale-partition gate selectivity and 83.24% token reduction); local SQLite/FastAPI execution verified, external cloud warehouses unconfigured.

### Interactive AI, computer vision and learning systems

- [Boston Housing Research Workbench](https://github.com/Sushant-Nemade/boston-housing-workbench) - GPLv3 adaptation with upstream history preserved, 11 named inputs excluding B/LSTAT, independent calibration/test splits, actual browser ONNX inference, local scenarios/CSV and held-out evidence. Thirty Python tests, eight browser cases, standalone installed packages, Linux/Windows/container gates and real data/training reproduction pass. Historical tract-median MAE $2,000 versus $5,882 median baseline; not individual/current housing valuation, lending or allocation. Exclusion is not a fairness guarantee; OpenML's Public license label is nonstandard, with no stronger commercial clearance asserted.
- [Airbnb Price Workbench](https://github.com/Sushant-Nemade/airbnb-price-workbench) - original MIT implementation with separately licensed NYC2019 data, host-disjoint training/evaluation, calibrated uncertainty and actual browser ONNX inference; test MAE $48.80 versus $52.66 borough/room baseline, 18 Python tests, 16 browser cases, 30 sklearn/browser parity scenarios and independent data/training reproduction verified. Historical benchmark, not current rental quotes or bookings; no code/model/data imported from the unlicensed gallery reference.
- [Urban Change Detection & Change Captioning](https://github.com/Sushant-Nemade/urban-change-detection-captioning) - Master's thesis adapting the dual-head SegFormer MiT-B1 and Transformer MCI model on LEVIR-MCI (10,077 original and 15,115 augmented pairs) with bidirectional temporal-reversal augmentation for removal/deconstruction cases, split-family provenance auditing (5,038 reversed pairs mapped 1-to-1 with 0 cross-split leakage), directional consistency evaluation (0.9767 mask symmetry mIoU and 1.0000 caption polarity inversion on the checksum-verified test slice), auditable 4-panel visual report cards with bounding-box coordinates, CLI/Streamlit/FastAPI workflows, 35 pytest checks and SHA-256 verified [model weights](https://huggingface.co/sushantnemade/MCI_augmented) and [augmented dataset](https://huggingface.co/datasets/sushantnemade/LEVIR-MCI-augmented); CPU inference and numerical equivalence verified, full-dataset benchmark reproduction and mixed upstream licensing (MIT Change-Agent/COCO-caption plus NVIDIA non-commercial SegFormer terms) documented.
- [AI Werewolf Arena](https://github.com/Sushant-Nemade/ai-werewolf-arena) - multi-agent social deduction with episodic memory, guardrails, decision tracing and an ELO evaluation harness.
- [NeuroDrive](https://github.com/Sushant-Nemade/neurodrive) - browser-based driving simulation with a neural network and genetic algorithm.

### Responsible automation and conversational systems

- [AI Receptionist](https://github.com/Sushant-Nemade/ai-receptionist) - signed Twilio routes, FAQ lookup and Supabase logging; live integrations remain unverified.
- [WhatsApp Business Assistant](https://github.com/Sushant-Nemade/whatsapp-assistant) - verified Meta webhooks and intent routing; the public UI is a simulator, not a live messaging integration.
- [AI Chief of Staff](https://github.com/Sushant-Nemade/ai-chief-of-staff) - Gmail and Calendar briefing prototype; durable Google OAuth is not implemented and scheduled delivery requires configuration.
- [Voice Note Idea Catcher](https://github.com/Sushant-Nemade/voice-note-idea-catcher) - browser recording, optional Whisper transcription and structured action extraction.
- [AI Blog Publisher](https://github.com/Sushant-Nemade/ai-blog-publisher) - attributed BlogBoard derivative with private drafts, digest-bound approval and sanitized static articles; tested reference implementation with live AI/search/R2 integrations unverified.
- [TravelBrain](https://github.com/Sushant-Nemade/TravelBrain) - attributed GPLv3 trip workbench for Paris, Lisbon and Kyoto with source-linked itineraries, illustrative budgets, browser/private SQLite saves and exports; cross-runtime planning, browser workflows and live Open-Meteo weather verified, Groq inference unverified.

### Trustworthy data and developer tools

- [Security Checker](https://github.com/Sushant-Nemade/security-checker) - local credential screening with redaction, SARIF output and GitHub Actions support.
- [Subscription Auditor](https://github.com/Sushant-Nemade/subscription-auditor) - private, browser-side recurring-payment analysis for CSV and PDF statements.
- [Money Dashboard](https://github.com/Sushant-Nemade/money-dashboard) - protected income records and integer-cent revenue aggregation with Prisma-backed SQLite; single-admin demo with fictional sample data.
- [GitPulse Audience Workspace](https://github.com/Sushant-Nemade/gitpulse) - original implementation inspired by GitPulse's documented concept, with atomic SQLite snapshots, append-only observations and a typed dashboard; public REST sync verified, hosted private API unverified.
- [Doclify](https://github.com/Sushant-Nemade/Doclify) - attributed AGPLv3 documentation CLI with bounded source discovery, incremental caching and digest-bound reviewed publication; offline workflows, packaging and cross-platform CI verified, live Groq inference unverified.
- [Market Insight](https://github.com/Sushant-Nemade/MarketInsight) - attributed GPLv3 financial research workbench with bounded Yahoo Finance retrieval, source-dated tables and private SQLite reports; complete sample workflow, Linux/Windows CI and container checks verified, paid AI inference unverified.
- [Software Intake Gatekeeper](https://github.com/Sushant-Nemade/software-intake-gatekeeper) - read-only intake checks for third-party apps and binaries: CycloneDX SBOM from Go build info, Rust `cargo auditable` data, npm/ASAR, NuGet, Python metadata and Maven `pom.properties` (including nested Spring Boot/WAR archives), opt-in OSV vulnerability lookup, Electron fuse and webPreferences rules, Authenticode signer identity, SARIF and an expiring-waiver policy gate, plus update checks that gate on new vulnerabilities, weakened fuses, string-literal endpoints, native modules, removed signatures and a changed publisher; v0.3.0 parsers are checked against `rust-audit-info` on Linux/Windows/macOS, Maven Central and PyPI artifacts (Log4Shell in a nested JAR) and Windows `Get-AuthenticodeSignature` ([real-world case study](https://github.com/Sushant-Nemade/software-intake-gatekeeper/blob/main/docs/real-world-case-study.md)); published on [PyPI](https://pypi.org/project/software-intake-gatekeeper/) and the [GitHub Marketplace](https://github.com/marketplace/actions/software-intake-gatekeeper) with provenance-attested artifacts; findings are version-level evidence rather than reachability.
- [Privacy Flow Inspector](https://github.com/Sushant-Nemade/privacy-flow-inspector) - offline privacy gate for recorded web traffic (HAR): test-persona matching including hashed, Base64 and gzip-compressed forms, WebSocket messages (Socket.IO/SignalR framing), checksum-verified IBAN, Steuer-ID and KVNR detectors, health-data fields, first/third-party data-flow map with third-party eTLD+1 inventory and opt-in connection gating, approved processors and expiring waivers, SARIF and a self-checked redacted HAR; ships a Playwright Test (Node) fixture that records WebSocket messages, and CI requires identical findings from Python and Node recordings with real Chromium; published on [PyPI](https://pypi.org/project/privacy-flow-inspector/) and the [GitHub Marketplace](https://github.com/marketplace/actions/privacy-flow-inspector); technical evidence for privacy reviews, not legal advice.
- [Portfolio Maintenance Controller](https://github.com/Sushant-Nemade/autonomous-quality-redteam-harness) - bounded noon Europe/Berlin maintenance across seven gallery references: real unit/integration execution, behavioral red/green gates, pinned offline Qwen CPU proposals, separate review contexts, measured local workflows and durable source-SHA reports. Owner-authorized automatic merges require every independent check, unchanged base and narrow scope; protected main branches enforce these checks even for administrators. Verified main CI gates deployment, with bounded reconciliation for missed events. No routine manual approval/start is required. Serial journeys are not concurrent users; automated model review is not independent human pentest certification. Old fixed counts and dialogue remain explicitly labeled legacy fixtures.

<details>
<summary><strong>Open the product prototype lab and portfolio infrastructure</strong></summary>

### Product prototype lab

- [Comment Idea Generator](https://github.com/Sushant-Nemade/comment-idea-generator) - browser-local pasted-comment grouping, content planning and export; no connected social ingestion or model clustering.
- [Creator Collab Matchmaker](https://github.com/Sushant-Nemade/creator-collab-matchmaker) - deterministic ranking using fictional profiles; no account or messaging integration.
- [AI Trip Planner](https://github.com/Sushant-Nemade/ai-trip-planner) - interactive itinerary construction with manually grouped destinations and Maps search links.
- [Public Ship Log](https://github.com/Sushant-Nemade/public-ship-log) - browser-local project timeline and timezone-aware shipping streaks.
- [Custom Link in Bio](https://github.com/Sushant-Nemade/link-in-bio) - locally editable link page with themes, ordering and privacy-conscious click counts.

### Portfolio engineering

- [Interactive Portfolio](https://github.com/Sushant-Nemade/sushant-nemade.github.io) - dependency-free HTML, CSS and JavaScript terminal portfolio with keyboard interaction and responsive layouts.
- [GitHub Profile Systems Console](https://github.com/Sushant-Nemade/Sushant-Nemade) - config-driven SVG profile assets, responsive variants, validation and scheduled automation.
- [AI Project Gallery](https://github.com/Sushant-Nemade/ai-project-gallery) - categorized project catalog with upstream attribution, verification status and a one-project-at-a-time delivery backlog.

### Learning archive

- [DSSS Homework 2](https://github.com/Sushant-Nemade/dsss_homework_2) - earlier Python packaging coursework built around a mathematics quiz.

### Public forks

- [CareerOps](https://github.com/Sushant-Nemade/career-ops) - portfolio fork of [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops), a local-first, human-in-the-loop AI job-search agent.
- [AI Job Search](https://github.com/Sushant-Nemade/ai-job-search) - portfolio fork of [MadsLorentzen/ai-job-search](https://github.com/MadsLorentzen/ai-job-search), an AI-assisted job discovery and application workflow.

</details>

## 05 / Research case studies

The Master's thesis repository and artifacts are publicly available; additional academic and enterprise studies are presented at a sanitized capability level without disclosing internal systems, datasets or business details.

<details>
<summary><strong>Open the research summaries</strong></summary>

### [Urban Change Detection and Change Captioning](https://github.com/Sushant-Nemade/urban-change-detection-captioning)

Adapted the dual-head SegFormer MiT-B1 and Transformer MCI architecture for bi-temporal satellite road/building change segmentation and natural-language captioning on LEVIR-MCI, adding bidirectional temporal-reversal augmentation for removal/deconstruction scenarios and a packaged CLI, Streamlit and FastAPI workflow.

**Technologies:** Python, PyTorch, SegFormer MiT-B1, Transformer, Computer Vision, Model Benchmarking

**Status:** Published Master's thesis implementation ([Repository](https://github.com/Sushant-Nemade/urban-change-detection-captioning) · [Model weights](https://huggingface.co/sushantnemade/MCI_augmented) · [Augmented dataset](https://huggingface.co/datasets/sushantnemade/LEVIR-MCI-augmented) · [Validation](https://github.com/Sushant-Nemade/urban-change-detection-captioning/blob/main/docs/results.md))

### Enterprise GenAI and Agentic Automation Exploration

Explored enterprise LLM, RAG, conversational-assistant and agentic workflow use cases through value, feasibility, reliability, governance and human-approval considerations.

**Technologies:** Azure OpenAI, Copilot Studio, RAG, Prompt Engineering, Workflow Automation

**Status:** Case study in preparation

### Glottal Area Segmentation Using Deep Learning

Implemented a U-Net-based segmentation workflow in PyTorch using the BAGLS benchmark and reproducible model-evaluation practices.

**Technologies:** Python, PyTorch, U-Net, Computer Vision, Image Segmentation

**Status:** Case study in preparation

### Solar Panel Fault Classification

Fine-tuned a ResNet50 model for solar-panel fault classification and framed the solution as an AI-assisted inspection and predictive-maintenance use case.

**Technologies:** Python, PyTorch, ResNet50, Computer Vision, Transfer Learning

**Status:** Case study in preparation

</details>

## 06 / Operating context

| Context | Experience |
|---|---|
| Healthcare technology | **Siemens Healthineers** - Data Analytics and Data Science |
| Applied research | **Fraunhofer IIS** - Software Development, AI, ML and RAG |
| Enterprise delivery | **Cognizant** - Enterprise Applications, Analytics and Automation |
| Education | **M.Sc. Information and Communication Technology**, FAU Erlangen-Nurnberg |

**Languages:** English C1; German B1 progressing toward B2.

**Current focus:** Enterprise RAG, AI agents, workflow automation, MLOps and responsible adoption.

**Status:** Open to full-time Data and AI opportunities.

## 07 / Contact

- [Interactive portfolio](https://sushant-nemade.github.io/)
- [LinkedIn](https://www.linkedin.com/in/sushant-nemade1998/)
- [GitHub repositories](https://github.com/Sushant-Nemade?tab=repositories)

---

<sub>Systems Console is generated locally with Python. It uses no remote image service, font, analytics tracker, client-side JavaScript or profile-statistics server. Previous layouts remain available in <a href="README.option-1.md">Option 1</a> and <a href="README.option-2.md">Option 2</a>.</sub>
