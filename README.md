<p align="center"><img src="nexus-logo.svg" width="130" alt="Nexus Secure Core logo" /></p>

<h1 align="center">Nexus Secure Core</h1>

<p align="center"><strong>Designed to resist. Engineered to survive.</strong><br />Maximum Resilience. Minimum Complexity.</p>

<p align="center"><img src="https://img.shields.io/badge/Swiss-Made-red?style=for-the-badge" alt="Swiss Made" /> <img src="https://img.shields.io/badge/Status-V0%20prototype-087E8B?style=for-the-badge" alt="V0 prototype" /></p>

[Français](README.fr.md)

Nexus Secure Core is a Swiss research and development project exploring a reusable foundation for cyber-resilient software. Its objective is to limit the propagation of a compromise, preserve independent healthy functions and restore a verified state of trust.

**Project status:** V0 prototype undergoing experimental validation on virtualized ARM64 Linux. Initial functional results obtained; independent and industrial validation remain pending.

[Experimental results](#experimental-results--update-as-of-11-december-2026) · [Architecture](#security-by-design) · [Roadmap](#roadmap) · [Documentation](#documentation)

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

## Experimental results — update as of 11 December 2026

| Metric | Reported result |
|---|---:|
| Passed V0 suite tests | 122 |
| Successful V0.3 test-bench campaigns | 7/7 |
| Scale explored | 200 configured cells |
| Authorized communications (two 200-cell runs) | 115,711 |
| Successful revocation and replacement cycles (same runs) | 37 |

### 200-cell test runs

| Metric | Standard | Variable load |
|---|---:|---:|
| Duration | 5 min | 5 min |
| Authorized communications | 60,057 | 55,654 |
| Observed throughput | 200.00 msg/s | 185.19 msg/s |
| Median IPC A latency | 1.709 ms | 1.714 ms |
| Client latency p99, including waiting | 1.13 s | 2.06 s |
| Revocations / replacements | 19 | 18 |
| Post-revocation / replay rejections | 19 / 19 | 18 / 18 |
| Reported anomalies / residual tasks | 0 / 0 | 0 / 0 |

Short campaigns also explored staggered service and degraded CPU conditions at 10 cells. V0 suite tests and test-bench campaigns are distinct categories and must not be added together.

> **Scope of evidence:** internal tests on an Ubuntu ARM64 VM with uncontrolled host load. IPC and client latencies measure different scopes. These results are not an independent audit, certification or proof of maximum capacity. Longer endurance runs, scaling and independent validation require further investigation.

### Initial baseline — 10 December 2026

| Metric | Preliminary result |
|---|---:|
| Passed tests and kernel checks | 119 (92 Rust/Cargo, 25 Python, 2 kernel checks) |
| Complete revocation, median | 7.384 ms |
| Cgroup termination, median | 2.421 ms |

Testing covered Landlock, seccomp, cgroup v2, descendant termination, rejection of old authorizations and continuity of an independent cell. A System V shared-memory weakness was identified, corrected and subjected to regression testing.

#### Capabilities verified in the tested scenarios

| Area | Observed result |
|---|---|
| Native ARM64 Linux execution | Successful offline Rust compilation and Python cell execution |
| Mediation and authorization | Expired or revoked authorizations, incorrect fingerprints and invalid results rejected |
| Landlock and seccomp isolation | Prohibited operations blocked; restrictions inherited by child processes |
| Secure startup | Execution refused when the signed profile is incorrect or protection confirmation is missing |
| cgroup v2 revocation | Cell and descendants terminated, including when the main process has already exited |
| Operational continuity | An independent cell remains active during targeted cell revocation |
| Controlled recovery | Restart from an approved state in the tested scenarios |
| Shared memory | Residual System V access identified and blocked in the tested profile; replacement cell unable to attach to the old segment |

POSIX shared memory, memfd and mmap tests also provide preliminary evidence, but do not establish exhaustive coverage of communication or persistence channels.

#### Measurement evolution

| Median measurement | Before correction | After correction |
|---|---:|---:|
| Complete revocation | 12.330 ms | 7.384 ms |
| Cgroup termination | 2.379 ms | 2.421 ms |

Eight paired measurements on the same VM. No notable degradation was observed in this sample; the overall latency reduction cannot be attributed to the correction alone. These are project-reported results pending independent reproduction.

These preliminary project-reported measurements were obtained on an Ubuntu ARM64 VM with a small sample (eight post-correction measurements). They are not an independent audit, certification or industrial benchmark. Initial IPC and load tests are reported above; more extensive qualification remains pending.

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

