<h1 align="center">Nexus Secure Core</h1>

**Designed to resist. Engineered to survive.**

*Maximum Resilience. Minimum Complexity.*

[Français](README.fr.md)

Nexus Secure Core is a Swiss research and development project exploring a reusable foundation for cyber-resilient software. Its objective is to limit the propagation of a compromise, preserve independent healthy functions and restore a verified state of trust.

**Project status:** V0 prototype undergoing experimental validation on virtualized ARM64 Linux. Initial functional results obtained; independent and industrial validation remain pending.

### Security by design

Nexus Cellular Architecture (NCA) explores software built from compartmentalized components, with explicitly bounded responsibilities and permissions. Nexus Secure Core is the reusable security foundation; Nexus IA is its first intended industrial application.

### Four fundamental responsibilities

| Function | Purpose |
|---|---|
| Trust | Authorize access and execution |
| Isolation | Enforce boundaries and limit propagation |
| Integrity | Observe and verify conformity |
| Recovery | Revoke, contain and regenerate from verified references |

The architecture prioritizes native Linux enforcement, local processing, minimal trusted mediation and signed execution contracts. The client is not assumed trustworthy. Privileged authorities and the kernel remain explicit trust boundaries.

### Research and validation

The project aims to demonstrate containment, operational continuity and verified recovery through reproducible tests on dedicated Linux infrastructure. Equivalent native Linux protections will serve as a comparison baseline. Security, functionality and stability come before optimization.

### Initial experimental results — 10 December 2026

| Metric | Preliminary result |
|---|---:|
| Passed tests and kernel checks | 119 (92 Rust/Cargo, 25 Python, 2 kernel checks) |
| Complete revocation, median | 7.384 ms |
| Cgroup termination, median | 2.421 ms |

Testing covered Landlock, seccomp, cgroup v2, descendant termination, rejection of old authorizations and continuity of an independent cell. A System V shared-memory weakness was identified, corrected and subjected to regression testing.

These preliminary project-reported measurements were obtained on an Ubuntu ARM64 VM with a small sample (eight post-correction measurements). They are not an independent audit, certification or industrial benchmark. IPC latency, resource consumption and resistance under load remain to be evaluated.

Longer-term research will explore a secure regeneration chamber, a reserve of verified cell templates and selective preventive containment. These concepts are neither implemented nor validated and do not expand the V0 scope.

### Roadmap

- V0–V2: foundations and initial experimental evidence.
- V3: targeted independent verification and consolidation.
- V4–V5: conditional research extensions, subject to demonstrated need and benefit.

These are development objectives, not completed milestones. No certification, universal protection or proven superiority is claimed.


### Documentation

- [White Paper public — Français](docs/Nexus_Secure_Core_V032_Public_FR_RevA.pdf)
- [Public White Paper — English](docs/Nexus_Secure_Core_V032_Public_EN_RevA.pdf)

### Collaboration

Critical feedback from Linux, cybersecurity and software engineering specialists is welcome. The project seeks to establish a credible experimental foundation for future collaboration, with transparent limitations and reproducible evidence.

Developed in Switzerland · Amador Perez

*AI is not my starting point. Real-world problems are.*

© 2026 Amador Perez.

