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

## 6. Initial results

As of 13 December 2026, four five-minute runs at 200 cells each delivered 60,000 verified reads within deadlines, totaling 240,000. Tested throughput was 200 reads/s, with average CPU use of 39–40% of one core and median memory use of 1.12–1.13 GiB on virtualized Ubuntu ARM64.

The internal R2 campaign reports six passing tests out of six. Additional tests addressed recovery, continuity and interruptions. Observed recovery durations after VM boot ranged from 171 to 233 ms (rounded).

Charts, measurement boundaries and detailed figures are available in the [experimental results](../README.md).

## 7. Limitations and roadmap

Maximum throughput, loads above 200 cells, extended endurance and independent reproduction remain to be established. Qualification must progress without sacrificing stability or hardware reserves. Independent review and additional security evaluations are necessary before claiming operational maturity.

Nexus Secure Core does not replace backups, monitoring or specialized security controls. No regulatory compliance or certification is claimed.

## 8. Conclusion

The ambition is to make applications more resilient to incidents while keeping them straightforward to operate. The project's value must be demonstrated through reproducible results, evaluated security and integrations suited to real-world needs.

---

Developed in Switzerland · SwissAI-Labs
