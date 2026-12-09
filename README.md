<div align="center">

# PodFlow Command Nexus — Personal Rapid Transit (PRT) Digital Twin

**Browser-based ATN/PRT network simulator with synthetic OD demand, policy-gradient dispatch, 481 tests, and Expo rider companion app.**

<p>
  <img src="https://img.shields.io/badge/Status-Era_2_%C2%B7_481_Passing_Tests-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

</div>

---

> **Repository Notice:** This public repository is the official **documentation, release-notes, roadmap, and issue-tracking hub** for `pod-transit`. To protect intellectual property, credentials, and production security, the underlying source code is maintained privately in `pod-transit-core`.

## Overview

PodFlow Command Nexus (pod-transit): browser-based Personal Rapid Transit (PRT / ATN) simulator with RL dispatch, cost/ROI modeling, KML/GeoJSON/SUMO interop, and Expo rider app. Public docs.

## Key Capabilities

- **Physics-Accurate Browser Simulator**: Draw elevated guideways and offline stations on real maps and simulate point-to-point on-demand pod dispatch.
- **Era 2 Enterprise Interop**: Vendor-agnostic vehicle profiles, Right-of-Way exclusion zones with cost penalties, and KML/KMZ + GeoJSON round-trip.
- **Capex/ROI & Rider Demo**: Compares PRT economics against rail/BRT alongside a themed Expo SDK 56 mobile booking demo (481 passing tests).

## High-Level Architecture

```mermaid
flowchart LR
  Map["Corridor Authoring (KML / GeoJSON / Map)"] --> Sim["In-Browser PRT Physics & RL Dispatch Engine"]
  Sim --> Viz["2D/3D Command Nexus + Capex/ROI Compare"]
  Sim --> Rider["Expo Mobile Booking Demo"]
```

## Technology Stack

| Component / Technology |
|---|
| `React` |
| `TypeScript` |
| `Three.js` |
| `Expo / React Native` |
| `SUMO / MATSim Interop` |
| `KML / GeoJSON` |

## Latest Updates

### Era 2 & Mobile Booking Demo (2026-07-27)
- Added on-demand ATN dispatch, ROW exclusion zones, KML/GeoJSON interop, and theme-aware Expo rider demo.

See [CHANGELOG.md](./CHANGELOG.md) for the full milestone history and [Releases](../../releases) for tagged announcements.

## Documentation & Governance

- [Changelog & Release History](./CHANGELOG.md)
- [Security & Vulnerability Disclosure](./SECURITY.md)
- [Contributing & Issue Guidelines](./CONTRIBUTING.md)
- [Open an Issue or Feature Request](../../issues/new/choose)

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)
- **LinkedIn:** [linkedin.com/in/harshpandhe](https://www.linkedin.com/in/harshpandhe/)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
