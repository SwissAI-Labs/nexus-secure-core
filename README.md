<p align="center"><img src="nexus-logo.svg" width="110" alt="Nexus Secure Core" /></p>

<h1 align="center">Nexus Secure Core</h1>

<p align="center"><strong>Designed to resist. Engineered to survive.</strong><br />Maximum Resilience. Minimum Complexity.</p>

<p align="center"><img src="https://img.shields.io/badge/Swiss-Made-red?style=for-the-badge" alt="Swiss Made" /> <img src="https://img.shields.io/badge/Status-V0%20prototype-087E8B?style=for-the-badge" alt="V0 prototype" /></p>

[Français](README.fr.md) · [White paper](docs/WHITE_PAPER_EN.md)

## Vision

Nexus Secure Core is a Swiss application security research and development project. Its goal is to contain incidents, preserve independent functions and enable verified recovery while keeping complexity under control.

## Experimental dashboard

**Internal qualification as of 13 December 2026 · Virtualized Ubuntu ARM64**

| Metric | Observed result |
| --- | ---: |
| Cells tested | **200** |
| Cumulative verified reads (4 × 5 min) | **240,000** |
| Offered and delivered throughput | **200 reads/s** |
| Average CPU | **39–40% of one core** |
| Median memory | **1.12–1.13 GiB** |
| R2 regression | **6 passes / 6 tests** |

## Performance and consistency

![Consistency at 200 cells](docs/figures/quota-en.svg)

| Measurement boundary | Observed p99 |
| --- | ---: |
| Service start → acknowledgment | 4.5–4.8 ms |
| Scheduled turn → acknowledgment | 411–428 ms |

These measurements are not interchangeable. Tested throughput is not maximum throughput.

## Resilience and recovery

![Recovery after VM interruption](docs/figures/recovery-en.svg)

Observed durations (171–233 ms, rounded) cover the recovery sequence after the VM has booted, not the full reboot.

## Low-load timing

![Engine activation](docs/figures/activation-en.svg)

Eight observations in a development build: minimum 10.3 ms, median 12.6 ms, maximum 23.2 ms. Two additional observations after host restart: 14.9 and 8.6 ms.

## Functional qualification

| Area | Observed internal result |
| --- | --- |
| Isolation and access control | Out-of-scope access rejected in tested cases |
| Revocation | Previous authorizations rejected |
| Continuity | Independent activity preserved in targeted scenarios |
| Recovery | Expected state restored and verified |
| Interruptions | Two VM power-off scenarios qualified |
| Normal shutdown | Final cleanup check passed on the fourth run |

## Qualification campaigns — 7–11 December 2026

The internal report dated 11 December records **122 successful suite tests** and **7 successful campaigns out of 7**. These are distinct categories and must not be added together.

![Load profile comparison](docs/figures/campaign-comparison-en.svg)

| Metric at 200 configured cells | Standard | Variable |
| --- | ---: | ---: |
| Authorized communications | 60,057 | 55,654 |
| Observed throughput (msg/s) | 200.00 | 185.19 |
| Median IPC latency (ms) | 1.709 | 1.714 |
| Client-side p99 latency (s) | 1.13 | 2.06 |

**115,711 authorized communications** across these two campaigns. Client-side measurements include waiting time and are not directly comparable with IPC measurements. These results come from the internal 11 December report, separate from the 13 December tests above; they do not constitute an independent audit.

## Next steps

Progressive load testing, endurance, independent review and additional interruption qualification. Experimental results do not constitute certification or a general security guarantee.

The [white paper](docs/WHITE_PAPER_EN.md) describes the vision, principles and potential applications. Confidential mechanisms are not disclosed here.

---

Developed in Switzerland · Amador Perez
