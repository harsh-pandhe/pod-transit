<div align="center">
  <img src="docs/assets/hero_bento.png" alt="pod-transit — Personal Rapid Transit Digital Twin & RL Dispatch" width="100%" />
</div>

<div align="center">

# PodFlow Command Nexus — Personal Rapid Transit (PRT) Digital Twin

**Browser-based ATN/PRT network simulator with synthetic OD demand, policy-gradient dispatch, 481 tests, and Expo rider companion app.**

<p>
  <img src="https://img.shields.io/badge/Domain-Autonomous_Transit_Networks-0f172a?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-Era_2_%C2%B7_481_Passing_Tests-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

<sub>
  <a href="#overview">Overview</a> ·
  <a href="#metrics">Metrics &amp; Validation</a> ·
  <a href="#architecture">System Architecture</a> ·
  <a href="#runtime-flow">Runtime Flow</a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#subsystems">Subsystems</a> ·
  <a href="#roadmap">Roadmap &amp; Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contact">Contact</a>
</sub>

</div>

---

> **Dual-Repository Security Notice:** This public repository is the official **product showcase, architecture documentation, changelog, roadmap, and issue-tracking hub** for `pod-transit`. To protect proprietary source code, credentials, and production security, the underlying implementation is maintained privately in `pod-transit-core`.

<a name="overview"></a>
## 1. Overview & Motivation

### The Problem
Urban transit planners evaluating Personal Rapid Transit (PRT) or Autonomous Transit Networks (ATN) lack an accessible browser tool to test station layouts, empty-pod rebalancing, Right-of-Way exclusion penalties, and ROI against conventional rail or BRT.

### The Solution
**PodFlow Command Nexus (`pod-transit`)** is a browser-based PRT/ATN digital twin (481 passing tests) with physics-accurate simulation, synthetic OD demand, policy-gradient RL dispatch, SUMO/MATSim & KML/GeoJSON interop, capex/ROI comparisons, and an Expo SDK 56 rider booking app.

### Key Capabilities
- **Physics-Accurate Browser Simulator**: Draw elevated guideways and offline stations on real maps and simulate point-to-point on-demand pod dispatch.
- **Era 2 Enterprise Interop**: Vendor-agnostic vehicle profiles, Right-of-Way exclusion zones with cost penalties, and KML/KMZ + GeoJSON round-trip.
- **Capex/ROI & Rider Demo**: Compares PRT economics against rail/BRT alongside a themed Expo SDK 56 mobile booking demo (481 passing tests).

---

<a name="metrics"></a>
## 2. Verified Metrics & Validation

| Metric / Dimension | Observed Result | Scope & Notes |
|---|---|---|
| **Automated Test Suite** | `481 passing tests` | Covers physics simulation, dispatch policies, geo-export, and UI |
| **Current Era** | `Era 2 (ATN + Mobile Demo)` | Includes on-demand app-hailed dispatch and Expo SDK 56 rider client |
| **Geo & Sim Interop** | `KML/KMZ · GeoJSON · SUMO/MATSim` | Round-trip corridor import/export plus ROW exclusion cost penalties |

---

<a name="architecture"></a>
## 3. System Architecture

```mermaid
flowchart LR
  Map["Corridor Authoring (KML / GeoJSON / Map)"] --> Sim["In-Browser PRT Physics & RL Dispatch Engine"]
  Sim --> Viz["2D/3D Command Nexus + Capex/ROI Compare"]
  Sim --> Rider["Expo Mobile Booking Demo"]
```

---

<a name="runtime-flow"></a>
## 4. End-to-End Runtime Flow

```mermaid
sequenceDiagram
  autonumber
  participant Planner as Transit Planner (React + Three.js)
  participant Sim as In-Browser Physics & RL Engine
  participant Geo as KML / GeoJSON / SUMO Interop
  participant Rider as Expo Mobile Booking Demo
  Planner->>Geo: Import alignment KML/KMZ & ROW zones
  Geo->>Sim: Build directed guideway graph
  Rider->>Sim: Hail on-demand point-to-point pod
  Sim-->>Planner: Live wait-time, throughput & Capex/ROI metrics
```

---

<a name="lifecycle"></a>
## 5. Operational State Lifecycle

```mermaid
stateDiagram-v2
  [*] --> CorridorDesigned: Stations + Guideways + ROW Zones
  CorridorDesigned --> Simulating: Generate Synthetic OD Demand
  Simulating --> Dispatching: On-Demand ATN / RL Rebalancing
  Dispatching --> Benchmarked: Compare ROI vs Rail & BRT
```

---

<a name="subsystems"></a>
## 6. Subsystems & Technology Stack

### Core Subsystems

| Subsystem | Role | Technical Summary |
|---|---|---|
| **Corridor & Map Authoring** | Real-Map + Grid Modes | Draw elevated guideways, offline berths, and Right-of-Way exclusion zones. |
| **Dispatch & Physics Engine** | Classical + RL Dispatch | Simulates headways, merge contention, empty-pod redistribution, and wait times. |
| **Economics & Rider App** | ROI + Expo Mobile | Compares PRT capex/opex vs rail/BRT alongside a live-themed Expo rider booking demo. |

### Technology Stack
`React` `TypeScript` `Three.js` `Expo / React Native` `SUMO / MATSim Interop` `KML / GeoJSON`

---

<a name="roadmap"></a>
## 7. Roadmap & Recent Releases

### Milestone Matrix

| Milestone | Status | Summary |
|---|---|---|
| **Era 1 Physics Engine & 481-Test Suite** | `Completed` | Browser PRT simulator and SUMO/MATSim interop. |
| **Era 2 On-Demand ATN, ROW Zones & Expo App** | `Completed` | Vendor-agnostic pods, KML round-trip, and themed Expo rider demo. |

### Recent Release Notes

### Public Showcase (2026-12-09)
- Consolidated PRT/ATN documentation and public release notes here while securing simulation and alignment source code privately.

### Era 2 & Mobile Booking Demo (2026-07-27)
- Added on-demand ATN dispatch, ROW exclusion zones, KML/GeoJSON interop, and theme-aware Expo rider demo.

Full milestone history: [CHANGELOG.md](./CHANGELOG.md) · Tagged releases: [GitHub Releases](../../releases)

---

## 8. Governance, Security & Feedback

| Resource | Purpose | Link |
|---|---|---|
| **Changelog** | Chronological milestone & release log | [CHANGELOG.md](./CHANGELOG.md) |
| **Security Policy** | Private vulnerability disclosure (`harshpandhehome@gmail.com`) | [SECURITY.md](./SECURITY.md) |
| **Contributing** | Bug reports, feature requests, and docs PR workflow | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **License Notice** | Proprietary source protection & public docs terms | [LICENSE](./LICENSE) |
| **Issue Tracker** | Report bugs or request features cleanly | [Open an Issue](../../issues/new/choose) |

---

<a name="faq"></a>
## 9. Frequently Asked Questions

<details>
<summary><strong>Does PodFlow require a heavy backend server to run simulations?</strong></summary>

No — core corridor authoring and physics simulation run directly in the browser.

</details>

<details>
<summary><strong>Where is the private repo?</strong></summary>

Maintained privately in `pod-transit-core`.

</details>

---

<a name="contact"></a>
## Contact & Links

<p align="center">
  <a href="https://harshpandhe.com"><img src="https://img.shields.io/badge/Portfolio-harshpandhe.com-0891b2?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cal.com/harshpandhe"><img src="https://img.shields.io/badge/Book_a_15--min_chat-Cal.com-7c3aed?style=for-the-badge" alt="Book a call" /></a>
  <a href="https://www.linkedin.com/in/harshpandhe/"><img src="https://img.shields.io/badge/LinkedIn-Harsh_Pandhe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/HarshPandhe"><img src="https://img.shields.io/badge/X-@HarshPandhe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://dev.to/harshpandhe"><img src="https://img.shields.io/badge/Dev.to-harshpandhe-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:harshpandhehome@gmail.com"><img src="https://img.shields.io/badge/Email-harshpandhehome@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

- **Maintainer:** [Harsh Pandhe](https://github.com/harsh-pandhe) · Navi Mumbai, India
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)

