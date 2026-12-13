<p align="center"><img src="nexus-logo.svg" width="110" alt="Nexus Secure Core" /></p>

<h1 align="center">Nexus Secure Core</h1>

<p align="center"><strong>Designed to resist. Engineered to survive.</strong><br />Maximum Resilience. Minimum Complexity.</p>

<p align="center"><img src="https://img.shields.io/badge/Swiss-Made-red?style=for-the-badge" alt="Swiss Made" /> <img src="https://img.shields.io/badge/Status-V0%20prototype-087E8B?style=for-the-badge" alt="V0 prototype" /></p>

Nexus Secure Core is a Swiss project developing a reusable security foundation for applications. Its goal is to contain a failure or intrusion within the affected part of an application so that its other functions can keep working.

Imagine an industrial application whose document import feature starts behaving suspiciously. The goal is to suspend that feature and revoke its access while the other tasks continue. The isolated feature can then return to service once its state has been verified.

**Project status** — research and development prototype. The results below summarize tests run on an Ubuntu ARM64 virtual machine as of 13 December 2026.

[Français](README.fr.md) · [Validated behavior](#validated-behavior) · [Results and charts](#results-and-charts) · [White paper](docs/WHITE_PAPER_EN.md)

| 200 D1 cells tested | 200 verified reads/s | 2 power-off scenarios validated |
| :---: | :---: | :---: |

## Validated behavior

The internal R2 regression campaign covers the first five scenarios with six passing tests, zero failures and zero skipped tests. Readiness and VM power-off were separate campaigns.

| Scenario | Observed behavior |
| --- | --- |
| 01 · Containment and mediation | Authorized reads succeed. Out-of-scope access is rejected, and the independent workload continues. |
| 02 · Targeted revocation | A previously open channel rejects the old authorization after revocation. The independent domain continues to respond. |
| 03 · Replacement | A new instance resumes service under valid authorization. The previous instance is retired and the independent domain continues to deliver verified reads. |
| 04 · Application state recovery | An approved recovery restores the expected application state. The tested stale copies and inconsistent references are rejected. |
| 05 · Supervisor loss | Old admissions remain rejected. Both domains recover under fresh authorization and replay leaves the confirmed publication unchanged. |
| 06 · Interrupted publication write | The incomplete journal is rejected and preserved. Recovery from the approved state publishes the result once and replay leaves it unchanged. |
| 07 · Interrupted revocation | In a test process interruption, partial state keeps the domain closed. After durable revocation, old access remains rejected and fresh authorization allows recovery. |
| 08 · Service readiness | Readiness follows the first verified read. Rejected states remain closed in the scenarios exercised. |
| 09 · VM power-off during service | Both domains recover. Old admissions remain rejected and publication replay produces no duplicate. |
| 10 · VM power-off after confirmed revocation | The revocation is recovered byte for byte before reconciliation. The independent domain resumes first and keeps reading after the other returns. |
| 11 · Normal shutdown | The instrumented A/B runs passed. The final check on run four found the test process groups empty. |

Numbers identify rows in this table. Rows 01–05 correspond to the regression suite. Rows 06–11 list additional tests run separately.

## Results and charts

### Load at 200 cells

All four five-minute runs completed **60,000 verified reads within the test deadlines** per run, or **200 reads/s**. Average CPU usage was **39–40% of one core**, and median memory use was about **1.12–1.13 GiB**. The chart shows the longest observed gap between confirmations of the independent domain B at a fixed offered rate. Service-start-to-acknowledgment p99 was **4.5–4.8 ms**. The p99 from the scheduled turn was **411–428 ms**.

![Domain B at 200 cells](docs/figures/quota-en.svg)

### Recovery after VM power-off

These durations run from the start of the recovery sequence to observed readiness, after Ubuntu has booted. They include service startup and its checks.

![Service recovery after power-off](docs/figures/recovery-en.svg)

### Engine timing

Across the first four low-load runs, `activate()` took **10.3–23.2 ms**, with a median of **12.6 ms** over eight observations in a development build. The fifth run, after restarting the host PC, gave **14.9 ms for A** and **8.6 ms for B**.

![Engine activation](docs/figures/activation-en.svg)

| First server-side request | Observed timing |
| --- | --- |
| Four baseline runs | 65 µs to 3.868 ms, with seven readings below 0.6 ms |
| Run after restarting the host PC | 15.77 ms for A · 7.12 ms for B |

This timing includes both waiting for the first request and serving it. The post-restart run provides one comparison point.

## Scope and next steps

Maximum throughput, load above 200 cells, endurance and independent reproduction remain to be measured. VM power-off during a partial write remains to be qualified. [White paper summary](docs/WHITE_PAPER_EN.md)

Developed in Switzerland · Amador Perez
