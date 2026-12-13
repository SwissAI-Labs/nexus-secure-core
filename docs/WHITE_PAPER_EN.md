# Nexus Secure Core — white paper summary

[Français](WHITE_PAPER_FR.md) · [Project overview](../README.md)

Nexus Secure Core is a Swiss software resilience research project. The prototype aims to limit the spread of incidents, keep independent functions available, and recover from a verified state.

## Observed results as of 13 December 2026

| Internal test | Observed result |
| --- | --- |
| Load test with 200 cells | Four five-minute runs, each with 60,000 verified reads within the test deadlines, or 200 reads/s. |
| VM power-off during service | Both domains recovered. Previous authorizations remained rejected and publication replay produced no duplicate. |
| VM power-off after confirmed revocation | The revocation was recovered byte for byte. The independent domain recovered first and continued reading after the affected domain returned. |
| Low-load timing | Four A/B runs in a development build. Median activation was 12.6 ms across eight observations, ranging from 10.3 to 23.2 ms. |
| Run after restarting the host PC | A and B passed. Activation took 14.9 ms for A and 8.6 ms for B. First reads took 15.8 and 7.1 ms, including request wait time. |

Across the two power-off scenarios, the observed sequence from recovery start to readiness took approximately 171 to 233 ms per domain after the guest had booted. Activation timing comes from a separate test.

## Scope and next steps

These are internal tests on an Ubuntu ARM64 VM. Power-off during a partial write, load above 200 cells, endurance, and independent reproduction remain to be qualified. Reported throughput corresponds to the test workload.

Developed in Switzerland · Amador Perez
