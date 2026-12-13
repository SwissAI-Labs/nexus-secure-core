<p align="center"><img src="nexus-logo.svg" width="130" alt="Nexus Secure Core logo" /></p>

<h1 align="center">Nexus Secure Core</h1>

<p align="center"><strong>Designed to resist. Engineered to survive.</strong><br />Maximum Resilience. Minimum Complexity.</p>

<p align="center"><img src="https://img.shields.io/badge/Swiss-Made-red?style=for-the-badge" alt="Swiss Made" /> <img src="https://img.shields.io/badge/Status-V0%20prototype-087E8B?style=for-the-badge" alt="V0 prototype" /></p>

[Français](README.fr.md)

Nexus Secure Core is a Swiss research and development project exploring a reusable foundation for cyber-resilient software. Its objective is to limit the propagation of a compromise, preserve independent healthy functions and restore a verified state of trust.

**Project status:** V0 prototype undergoing experimental validation on virtualized ARM64 Linux. Initial functional results obtained; independent and industrial validation remain pending.

[Experimental results](#experimental-results) · [Architecture](#security-by-design) · [Roadmap](#roadmap) · [Documentation](#documentation)

### Security by design

Nexus Cellular Architecture (NCA) explores software built from compartmentalized components, with explicitly bounded responsibilities and permissions. Nexus Secure Core is the reusable security foundation; Nexus IA is its first intended industrial application.

### Research and validation

The project aims to demonstrate containment, operational continuity and verified recovery through reproducible tests on dedicated Linux infrastructure. Equivalent native Linux protections will serve as a comparison baseline. Security, functionality and stability come before optimization.

## Experimental results

- **200 cells:** four five-minute runs at 200 verified reads/s, with 60,000 reads within the test deadlines per run.
- **Two successful recovery scenarios:** VM power-off during service and after confirmed revocation.
- **Activation:** median of 12.6 ms across eight low-load observations in a development build.

See the white paper summaries for the test scope, the run after reboot, and the remaining validation work.

### Roadmap

- V0–V2: foundations and initial experimental evidence.
- V3: targeted independent verification and consolidation.
- V4–V5: conditional research extensions, subject to demonstrated need and benefit.

These are development objectives, not completed milestones. No certification, universal protection or proven superiority is claimed.


### Documentation

- [White Paper public — Français](docs/WHITE_PAPER_FR.md)
- [Public White Paper — English](docs/WHITE_PAPER_EN.md)

### Collaboration

Critical feedback from Linux, cybersecurity and software engineering specialists is welcome. The project seeks to establish a credible experimental foundation for future collaboration, with transparent limitations and reproducible evidence.

Developed in Switzerland · Amador Perez

*AI is not my starting point. Real-world problems are.*

© 2026 Amador Perez.

