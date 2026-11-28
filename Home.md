# SplitTrip Documentation Hub

Welcome to the central technical documentation and architectural knowledge base for **SplitTrip**, a multi-module offline-first Android application built with Kotlin, Jetpack Compose, Material 3, Room, Firestore, and Koin.

---

## 📚 Documentation Hierarchy

```
docs/
├── domain/                 → Living business invariants, ubiquitous language & models
├── architecture/
│   ├── adrs/               → Formal MADR Architectural Decision Records
│   └── patterns/           → Structural patterns, Clean Arch, Offline-First & MVI
├── design-system/          → Horizon Narrative tokens, glassmorphism & Compose guides
├── engineering/            → Code quality, static analysis, validation & releases
├── release/                → Google Play Store compliance, metadata & assets
└── ai/                     → Multi-agent architecture, MCP integrations & SDD taxonomy
```

---

## 🏛️ 1. Architecture & Decision Records

### Architectural Decision Records (MADRs)
* [ADR-0001: True Offline-First Architecture & Reusable Sync Delegates](0001-offline-first-sync)
* [ADR-0002: Strict BigDecimal Math for Financial Calculations](0002-bigdecimal-math)
* [ADR-0003: Multi-Module Clean Architecture & Visibility Rules](0003-clean-architecture)
* [ADR-0004: MVI Pattern, Stateless Screens, and Handler Decomposition](0004-mvi-state-management)
* [ADR-0005: Mandatory Debounced Modifiers for UI Navigation & Actions](0005-debounced-ui-interactions)
* [ADR-0006: Koin Dependency Injection Standards & Variable Naming](0006-koin-di-conventions)
* [ADR-0007: Specialized Multi-Agent and Skill-Driven Development Ecosystem](0007-multi-agent-sdd-ecosystem)
* [ADR-0010: Firestore Region Evaluation (eur3 vs. Single-Region EU)](0010-firestore-region-eur3-vs-single-region)

### Architectural Patterns
* [Offline-First Architecture & Sync Delegates](offline-first)
* [Modularity, Dependency Graph & Visibility Rules](modularity-and-visibility)
* [MVI & Stateless Screens Architecture](mvi-and-stateless-screens)
* [Data Mapping Strategy (Entity, Document, DTO & UiMapper)](data-mapping-strategy)
* [Navigation, Routing & Controller Hierarchy](navigation-and-routing)
* [Core Services, Calculators & Component Catalog](core-services-catalog)
* [Architecture Diagrams & Data Flows](architecture-diagrams)

---

## 💼 2. Domain & Business Invariants

* [Ubiquitous Language & Domain Glossary](ubiquitous-language)
* [Multi-Currency Snapshot Model & Exchange Rates](multi-currency-and-snapshots)
* [Group Pocket Balance Model & Zero-Sum Invariants](group-pockets-and-balances)
* [Cash Tranches, FIFO Pools & Withdrawal Tracking](cash-tranches-and-fifo)
* [Add-Ons, Proportional Splits & Remainder Distribution](add-ons-and-splits)
* [Subunits & Group Composition Trees](subunits-and-composition)
* [Settlement Proposals, Acknowledgments & Consensus State Machine](settlements-and-consensus)
* [User Reconciliation & Member Linking](user-reconciliation)

---

## 🎨 3. Design System & UI

* [Horizon Narrative Design Language](horizon-narrative-design)
* [Tone of Voice & Verbal Identity Guide](tone-of-voice)
* [UX Patterns & Interaction Guidelines](ux-guidelines)
* [Compose Drop Shadows, Elevation & Clipping Guide](compose-shadows-and-clipping)
* [Tabler Icons Maintenance & Vector Script](tabler-icons)
* [Efficient Jetpack Compose Previews](compose-previews)

---

## 🛠️ 4. Engineering Standards & Quality

* [Code Quality, Static Analysis, Konsist & SonarQube Exclusions](quality-and-static-analysis)
* [Domain Input Validation Rules](input-validation)
* [Structured Logging Guidelines](logging-guidelines)
* [Branching, Versioning & Release Strategy](branching-and-releases)
* [Gradle Version Catalog Maintenance](version-catalog)
* [Firebase Remote Config Management & Deployment](remote-config-management)
* [Local AI Model Pack Hosting & Update Runbook (Cloudflare R2)](local-ai-model-pack-hosting)
* [Local AI Model Pack Catalog & Device Capability Matrix](local-ai-model-pack-catalog)
* [Monetization Funnel & Unit-Economics Forecast Model](monetization-and-unit-economics)

---

## 🤖 5. AI Tooling & Multi-Agent Ecosystem

* [AI Development Ecosystem & MCP Overview](ai-ecosystem)
* [Specialized Agent Personas & Phased SDD Pipeline](agent-roles-and-taxonomy)
* [Code Intelligence Tools (Codebase Memory & Graphify)](code-intelligence-tools)
* [Headroom Proxy Context Compression Evaluation](headroom-evaluation)

---

## 🚀 6. Release & Store Distribution

* [Google Play Store Listing Metadata, Data Safety & Asset Specs](store-listing-metadata)
* [Production Service Integrations & Configuration Guide](production-service-integrations)
* [Public Web Landing Page (Source)](https://github.com/pedrazamiguez/split-trip/blob/main/web/index.html)
* [Public Web Privacy Policy Page (Source)](https://github.com/pedrazamiguez/split-trip/blob/main/web/privacy-policy.html)
