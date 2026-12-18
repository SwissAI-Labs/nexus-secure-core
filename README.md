<h1 align="center">
  <img src="docs/figures/nexus-header.svg" width="100%" alt="Nexus Secure Core — Designed to resist. Engineered to survive." />
</h1>

**Research prototype V0 · Developed in Switzerland by Amador Perez · SwissAI-Labs**

[Français](README.fr.md) · [Results](#results) · [White paper](docs/WHITE_PAPER_EN.md) · [Earlier experiments](docs/results/HISTORY.md)

# Nexus Secure Core

**How can you withdraw one application’s access while others keep working?** Nexus Secure Core divides an application into *cells*. Each cell performs a function with its own permissions. An operator can revoke a cell’s access, verify that the cell has stopped and then replace it.

The project is for organisations that want to run applications and AI assistants on their own infrastructure while retaining control over data and access.

## Two independent jobs on one production line

A packaging line starts rejecting more products than usual. An operator lets an AI assistant read maintenance records. When the investigation ends, she withdraws that permission. **The conversation stays open. The assistant’s next read is denied.** Meanwhile, quality control flags a 487 g pouch outside the 495–505 g tolerance and keeps checking the line.

This scenario guides the next demonstration. The test harness has already exercised revocation and continuity with test cells. The next step is to connect an AI assistant and simulate the production line.

## Results

**12,500 concurrent Rust cells** · 18 December 2026 · Two internal ten-second runs on virtualised Ubuntu ARM64

| Cells per run | On-time reads | Durable revocation confirmation | Lightweight client memory |
| ---: | ---: | ---: | ---: |
| **12,500** | **100%** | **15.068 ms** | **−97.26%** |
| B4 and S1 | 250,000 across both runs | One revocation in S1 | Separate 200-client comparison, Python to Rust |

Each cell had one read due every second. In round six, the harness revoked a test cell’s access. An independent cell kept every 10 ms monitoring slot in both runs. The harness verified cleanup for all 12,500 instances after each run.

![Last acknowledgment of 12,500 reads per round. In round six B4 finished in 773.599 ms and S1 in 937.370 ms.](docs/figures/12500-en.svg)

[All 20 round times in CSV](docs/results/12500-rounds.csv) · [Method and detailed results](docs/WHITE_PAPER_EN.md#results)

The VM had 10 vCPUs and 6,908 MiB of RAM. Eight workers shared a quota equivalent to nine cores with the rest of the group. B4 is the baseline. S1 evaluates changes to strengthen Linux confinement.

| Measurement | B4 | S1 |
| --- | ---: | ---: |
| Reads acknowledged on time | 125,000 / 125,000 | 125,000 / 125,000 |
| Time from round start to acknowledgment, p99 | 713.997 ms | 841.528 ms |
| Durable confirmation from revocation request | 21.931 ms | 15.068 ms |
| Replacement cell recovery | 29.926 ms | 43.485 ms |
| Peak group memory | 3,157.1 MiB | 3,166.6 MiB |

In S1, durable confirmation took less time once requested. The request came later in the round and recovery took longer. In the slowest round, the final acknowledgment arrived **62.630 ms before the deadline**. Repeated runs will help quantify timing variability.

## Six areas of research

| Area | What an operator could do | Project status |
| --- | --- | --- |
| Isolation | Limit a cell to authorised resources | Targeted denials tested |
| Regeneration | Replace a stopped cell with a fresh authorisation | Replacement tested |
| Dynamic permissions | Withdraw access during execution | Revocation tested under load |
| Adaptability | Adjust resource use to demand | Exploratory runs, fixed worker count at 12,500 |
| Sovereignty | Keep data and processing on site | End-to-end verification planned |
| Usability | Manage access from a single interface | Demonstration in design |

## What we plan to test next

- **Industrial AI** — withdraw access to workshop history and grant access to a single machine’s readings within the same conversation.
- **Business data** — grant temporary access to a folder and show the operator the first denied request after revocation.
- **Resilience** — repeat measurements over longer periods and check independent functions through multiple replacements.

Data sovereignty also depends on control over model hosting, connectors, logs, backups and outbound traffic. End-to-end verification of those components is part of the planned work.

This public repository documents internal results and test scope. The engine source and implementation details remain confidential. The research prototype has no security certification.

[Public white paper](docs/WHITE_PAPER_EN.md) · [Experiments from 200 to 4,000 cells](docs/results/HISTORY.md) · [SwissAI-Labs](https://github.com/SwissAI-Labs)
