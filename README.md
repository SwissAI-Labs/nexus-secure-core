<h1 align="center">
  <img src="docs/figures/nexus-header.svg" width="100%" alt="Nexus Secure Core — Designed to resist. Engineered to survive." />
</h1>

<p align="center">
  <strong>Research prototype · V0</strong> &nbsp; · &nbsp;
  <a href="README.fr.md">Français</a> &nbsp; · &nbsp;
  <a href="docs/WHITE_PAPER_EN.md">White paper</a> &nbsp; · &nbsp;
  <a href="#results">Results</a>
</p>

**Nexus Secure Core** is a Swiss research project that puts access control and recovery at the heart of application design. Each component runs in a *cell* with its own permissions. The goal is to contain an incident in one cell while independent cells keep working.

### An example from industrial AI

A maintenance assistant has temporary access to machine records. An operator should be able to revoke that access while an independent quality control application keeps checking parts.

This is a proposed use case. The internal tests below examine access decisions, continuity and recovery under controlled conditions.

## Results

**200 cells · 240,000 verified reads within deadline · 4 runs of 5 minutes**

Internal measurements from 13 December 2026 on virtualized Ubuntu ARM64. Each run delivered all 60,000 scheduled reads. The workload was fixed at 200 reads per second. Maximum throughput remains unknown.

| Measurement | Observed across runs |
| --- | ---: |
| Average CPU use | 39–40% of one core |
| Median memory use | 1.12–1.13 GiB |
| p99 from service start to acknowledgment | 4.5–4.8 ms |
| p99 from scheduled turn to acknowledgment | 411–428 ms |

The second latency includes the time spent waiting for service. This explains why the time a client waits can be much longer than the time spent serving its request.

### Access, continuity and recovery

The internal R2 regression suite passed **6 of 6 tests**.

| Scenario | Observed behavior |
| --- | --- |
| Access outside the permitted scope | The cell was denied access in the tested cases. |
| Revocation | Attempts to use withdrawn permissions were denied. |
| Continuity | Independent activity continued in the targeted scenarios. |
| VM power loss | Both interruption scenarios passed. Recovery took 171–233 ms after the VM had booted. |
| Normal shutdown | The final cleanup check passed on the fourth run. |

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

These results come from internal experiments. Independent review, endurance testing, higher loads and additional interruption scenarios remain priorities. The prototype carries no certification or general security guarantee.

The [public white paper](docs/WHITE_PAPER_EN.md) describes the design principles, potential applications and limits of the evidence. Implementation details remain confidential.

---

<p align="center">
  <strong>Maximum Resilience. Minimum Complexity.</strong><br />
  Developed in Switzerland · Amador Perez
</p>
