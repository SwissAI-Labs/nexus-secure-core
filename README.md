<h1 align="center">
  <img src="docs/figures/nexus-header.svg" width="100%" alt="Nexus Secure Core — Designed to resist. Engineered to survive." />
</h1>

<p align="center">
  <strong>Research prototype · V0</strong> &nbsp; · &nbsp;
  <a href="README.fr.md">Français</a> &nbsp; · &nbsp;
  <a href="docs/WHITE_PAPER_EN.md">White paper</a> &nbsp; · &nbsp;
  <a href="#results">Results</a>
</p>

**Nexus Secure Core** is a Swiss research project that puts security at the heart of application design. Each component runs in a *cell* with its own permissions. If one cell is compromised, the goal is to contain the incident while independent functions keep working.

## 🎉 A new milestone — 12,500 concurrent Rust cells

**18 December 2026** · Internal experiments on virtualized Ubuntu ARM64

Nexus has now passed the 12,500-cell mark, more than three times the previous 4,000-cell milestone. Two comparable ten-second runs delivered **250,000 out of 250,000 scheduled reads on time**, with no missed reads, no skipped monitoring slots for the independent cell and verified cleanup of every workload instance.

The VM used 10 vCPUs and 6,908 MiB of RAM. Both runs used eight workers and a CPU quota equivalent to nine cores. Each cell requested one read per second.

| Measurement | Reference B4 | Hardened confinement S1 |
| --- | ---: | ---: |
| Reads acknowledged on time | 125,000 / 125,000 | 125,000 / 125,000 |
| Reads per second | 12,500 | 12,500 |
| p99 from service start to acknowledgment | 1.012 ms | 1.197 ms |
| p99 from round start to acknowledgment | 713.997 ms | 841.528 ms |
| Revocation call | 12.634 ms | 9.541 ms |
| Durable confirmation from revocation request | 21.931 ms | 15.068 ms |
| Independent cell's skipped 10 ms slots | 0 | 0 |
| Replacement A2 recovery | 29.926 ms | 43.485 ms |
| Average CPU during active processing | 6.85 cores | 6.86 cores |
| Peak group memory | 3,157.1 MiB | 3,166.6 MiB |
| Combined workload cell PSS | 1,474.4 MiB | 1,482.4 MiB |
| Instances cleaned up | 12,500 / 12,500 | 12,500 / 12,500 |

The hardened version completed **103 of 103 targeted regression checks** (57 on Windows and 46 on Linux) and the load run. Durable confirmation was 31.3% faster in this comparison, while replacement recovery and tail latency increased. Peak group memory rose by 0.3%. All scheduled reads still met the one-second deadline, with no CPU quota throttling or out-of-memory events recorded.

S1 strengthens the Linux confinement components. Individual tests for the new syscall restrictions, repeatability of timing results, sustained operation and broader security qualification remain to be completed. These are internal prototype measurements under a fixed synthetic workload.

## 🎉 Nexus reaches 4,000 concurrent cells

**17–18 December 2026** · Internal experiments on virtualized Ubuntu ARM64

Each of the 4,000 cells requested one read per second. Across three ten-second runs, **120,000 out of 120,000 reads were acknowledged on time**. At the end of each run, the test harness verified cleanup for all 4,000 instances individually.

The key moment came in **round six**. While the reads continued, the harness revoked access for a test cell, verified that it had stopped and started its replacement. An independent cell continued working. Even in the longest round, the last of the 4,000 acknowledgments arrived **88.3 ms before the deadline**.

![Time to confirm all 4,000 reads in each round. All 30 rounds finished within one second. Round six of run two took the longest at 911.7 ms.](docs/figures/4000-en.svg)

[View all 30 round times (CSV, in ms)](docs/results/4000-rounds.csv)

## Results

The workload used lightweight Rust cells. The virtual machine had 10 vCPUs and 6,908 MiB of RAM. The entire test group shared a CPU quota equivalent to two cores. The first two runs used the same source version. The third evaluated a change to how the replacement cell starts.

| Measurement | Run 1 | Run 2 | Run 3 |
| --- | ---: | ---: | ---: |
| Reads acknowledged on time | 40,000 / 40,000 | 40,000 / 40,000 | 40,000 / 40,000 |
| p99 from service start to acknowledgment | 0.946 ms | 1.043 ms | 1.078 ms |
| p99 from round start to acknowledgment | 808.4 ms | 842.5 ms | 841.9 ms |
| Memory of all 4,000 cells before round one, summed PSS | 477.7 MiB | 463.8 MiB | 453.7 MiB |
| Peak memory of the entire group | 1,244.4 MiB | 1,228.6 MiB | 1,221.4 MiB |
| Time to start all 4,000 cells | 54.9 s | 52.9 s | 52.9 s |

The p99 is the time within which 99% of reads were acknowledged. Measuring from the start of each round includes time spent waiting for service. Proportional set size (PSS) divides shared memory pages among the processes using them. Startup and cleanup took place outside the ten-second measurement windows.

### Continuity during revocation

Attempts to reuse the old permissions were denied as expected in all three runs. The independent cell completed **64 monitoring reads** in each run. These are counted separately from the 120,000 workload reads. The cell skipped one 10 ms slot in run two.

<details>
<summary><strong>Revocation timing, monitoring intervals and verification method</strong></summary>

| Round six measurement | Run 1 | Run 2 | Run 3 |
| --- | ---: | ---: | ---: |
| Time for the revocation call to return | 6.022 ms | 7.917 ms | 6.996 ms |
| Time from request to durable confirmation | 12.527 ms | 13.059 ms | 22.834 ms |
| Longest gap between independent acknowledgments | 16.389 ms | 20.459 ms | 14.622 ms |
| Skipped 10 ms monitoring slots | 0 | 1 | 0 |

Run three kept every slot, but durable confirmation took longer. That measurement includes an independent reread after the revocation call returns. Both sources of variation warrant further investigation.

A results reader error interrupted reporting after the third run had finished. Reprocessing a verified copy of the archive recovered the measurements with the same acceptance checks.

</details>

### What made this milestone possible

At the same load with **200 cells**, the lightweight clients’ combined memory footprint went from **969.16 MiB in Python to 26.58 MiB in Rust** (97.26% lower PSS). Startup time fell from 5.83 to 1.41 seconds. This comparison covers the test clients. The savings for a complete AI application remain unknown.

Two intermediate runs with **2,000 cells** each delivered 20,000 reads on time. At 4,000 cells, early attempts stopped in the first round. After improvements to permission processing, the prototype completed all ten rounds.

### Why this matters for industrial AI

Imagine a maintenance assistant with temporary access to machine records. If an operator withdraws that access, an independent quality control application should be able to keep checking parts. Nexus aims to make that behavior straightforward to build into applications from the start.

The experiments exercise access, revocation and recovery with lightweight clients. Running AI models and controlling a production line require separate evaluation.

## Earlier experiments

<details>
<summary><strong>Four five-minute runs and recovery checks</strong> · 13 December 2026</summary>

**200 cells · 240,000 verified reads within deadline · 4 runs of 5 minutes**

Internal measurements from 13 December 2026 on virtualized Ubuntu ARM64. Each run delivered all 60,000 scheduled reads. The workload was fixed at 200 reads per second. Maximum throughput remains unknown.

| Measurement | Observed across runs |
| --- | ---: |
| Average CPU use | 39–40% of one core |
| Median memory use | 1.12–1.13 GiB |
| p99 from service start to acknowledgment | 4.5–4.8 ms |
| p99 from scheduled turn to acknowledgment | 411–428 ms |

The second latency includes the time spent waiting for service. This explains why the time a client waits can be much longer than the time spent serving its request.

#### Access, continuity and recovery

The internal R2 regression suite passed **6 of 6 tests**.

| Scenario | Observed behavior |
| --- | --- |
| Access outside the permitted scope | The cell was denied access in the tested cases. |
| Revocation | Attempts to use withdrawn permissions were denied. |
| Continuity | Independent activity continued in the targeted scenarios. |
| VM power loss | Both interruption scenarios passed. Recovery took 171–233 ms after the VM had booted. |
| Normal shutdown | The final cleanup check passed on the fourth run. |

</details>

<details>
<summary><strong>Continuity under different CPU quotas</strong> · 200 cells</summary>

The chart tracks the longest gap between acknowledgments from the independent component B. Each run used the same offered load.

![Maximum gap between acknowledgments across four runs, ranging from 18.0 to 44.0 ms](docs/figures/quota-en.svg)

</details>

<details>
<summary><strong>Recovery after power loss</strong> · 2 scenarios</summary>

These timings cover service recovery after the guest operating system finished booting. The tests also checked that the expected state was restored.

![Four service recovery measurements after VM boot, ranging from 171 to 233 ms](docs/figures/recovery-en.svg)

</details>

<details>
<summary><strong>Engine activation at low load</strong> · Development build</summary>

Across eight observations, activation took 10.3–23.2 ms, with a median of 12.6 ms. Two further observations after restarting the host measured 14.9 and 8.6 ms.

![Ten engine activation times, including two after a host restart](docs/figures/activation-en.svg)

</details>

<details>
<summary><strong>Earlier campaigns</strong> · 7–11 December 2026</summary>

The 11 December internal report records **122 passing tests** and **7 successful campaigns out of 7**. These counts describe different units. The two load profiles below account for **115,711 authorized communications** in that earlier series.

| Metric at 200 configured cells | Standard | Variable |
| --- | ---: | ---: |
| Authorized communications | 60,057 | 55,654 |
| Observed throughput (messages/s) | 200.00 | 185.19 |
| Median IPC latency (ms) | 1.709 | 1.714 |
| Client-side p99 latency (s) | 1.13 | 2.06 |

Client-side latency includes waiting. The IPC and client figures use different timing boundaries and percentiles. This series is separate from the 13 December runs.

![Communication counts and throughput under standard and variable load](docs/figures/campaign-comparison-en.svg)

</details>

## Scope and next steps

The latest 12,500-cell experiments used a fixed load of 12,500 reads per second for ten seconds. Maximum throughput, sustained performance and reproducibility on other hardware remain open questions. The prototype is still under development and carries no security certification.

The [public white paper](docs/WHITE_PAPER_EN.md) describes the design principles, potential applications and limits of the evidence. Implementation details remain confidential.

---

<p align="center">
  <strong>Maximum Resilience. Minimum Complexity.</strong><br />
  Developed in Switzerland · Amador Perez
</p>
