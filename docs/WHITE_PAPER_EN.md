# Nexus Secure Core — Public white paper

**Designed to resist. Engineered to survive.**  
*Maximum Resilience. Minimum Complexity.*

Swiss research and development · December 2026 · Amador Perez

[Français](WHITE_PAPER_FR.md) · [Experimental results](../README.md)

## 1. Executive summary

Nexus Secure Core explores application security centered on incident containment and continuity of independent functions. The project aims to provide a reusable, resource-efficient foundation that remains simple enough to maintain and evaluate. It is a research prototype, not a certified product.

## 2. Vision and motivation

Digital transformation increases dependencies between software, data and equipment. A local failure can disrupt activities unrelated to its origin. Prevention remains essential, but must be complemented by the ability to limit incident consequences and restore reliable operation.

Nexus Secure Core aims to make resilience a design property rather than a correction added after development.

## 3. Design principles

- **Containment:** limit the scope affected by an incident.
- **Continuity:** preserve independent activities when security conditions permit.
- **Verified recovery:** prioritize consistent state over blind restart.
- **Efficiency:** control resource use and operational complexity.
- **Evaluability:** establish results through observable criteria and measurements.

These principles describe functional objectives. Confidential internal mechanisms, interfaces and implementation details are deliberately excluded from this publication.

## 4. Potential applications

| Domain | Example of potential value |
| --- | --- |
| Manufacturing | Preserve independent production-monitoring functions when a document module fails. |
| Artificial intelligence | Constrain AI component activities and limit the consequences of local errors. |
| Robotics and automation | Support resilience of auxiliary software services without replacing functional safety systems. |
| Enterprise applications | Reduce widespread disruption and support targeted recovery. |
| Cybersecurity | Complement existing prevention, detection and response capabilities. |

These examples are integration opportunities, not validated deployments. Each use requires its own risk assessment and qualification.

## 5. Experimental methodology

Qualification distinguishes expected denials, continuity of independent activities, consistency after recovery and performance. Load tests measure useful throughput at a defined population and duration; low-load timing tests answer a different question. Recovery measurements exclude guest operating system boot time.

## 6. Experimental results

### 17–18 December 2026 · 4,000 concurrent cells

Three ten-second runs delivered **120,000 reads acknowledged on time**. Each of the 4,000 lightweight Rust cells had one read due in every one-second round. The longest round took 911.7 ms. After each run, the harness verified shutdown and cleanup for every instance.

All three runs used the same Ubuntu ARM64 virtual machine with a shared CPU quota equivalent to two cores. Starting the cells took 52.9–54.9 seconds outside the load window. Peak memory for the group ranged from 1,221.4 to 1,244.4 MiB.

In round six, the harness revoked a test cell’s permissions and verified that it had stopped before starting its replacement. Attempts to reuse old permissions were denied. An independent cell completed 64 monitoring reads per run. Run two skipped one 10 ms slot. Run three evaluated a change to how the replacement cell starts. It skipped no slots, but durable confirmation of revocation took 22.834 ms, up from 12.527 and 13.059 ms. This measurement includes independent verification after the call returns.

The [three-run summary](../README.md#results) explains the timing boundaries and how the third run’s archive was reprocessed. The [30-round dataset](results/4000-rounds.csv) gives the time in milliseconds from each scheduled round start to its last acknowledgment.

### 13 December 2026 · 200 cells over five minutes

Four five-minute runs at 200 cells each delivered 60,000 verified reads within their deadlines, totaling 240,000. The fixed load was 200 reads per second, with average CPU use of 39–40% of one core and median memory use of 1.12–1.13 GiB on virtualized Ubuntu ARM64.

The internal R2 campaign recorded six passing tests out of six. Additional tests addressed recovery, continuity and interruptions. Service recovery after VM boot took 171–233 ms (rounded).

## 7. Limitations and roadmap

The 200-cell and 4,000-cell experiments differ in duration, workload and software versions. They cannot establish a speedup factor. Lightweight cell counts do not predict how many AI models a machine can run.

The priorities are consistent revocation timing, continuity of independent functions, endurance under load and independent reproduction. Maximum throughput and capacity on other hardware remain unknown.

Nexus Secure Core does not replace backups, monitoring or specialized security controls. No regulatory compliance or certification is claimed.

## 8. Conclusion

The ambition is to make applications more resilient to incidents while keeping them straightforward to operate. The project's value must be demonstrated through reproducible results, evaluated security and integrations suited to real-world needs.

---

Developed in Switzerland · SwissAI-Labs
