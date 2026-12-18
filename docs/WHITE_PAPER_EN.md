# Nexus Secure Core — Public white paper

**Application security and resilience · Research prototype V0**  
SwissAI-Labs · Amador Perez · Switzerland · 18 December 2026

[Français](WHITE_PAPER_FR.md) · [Home](../README.md) · [Results](#results) · [Earlier experiments](results/HISTORY.md)

## Executive summary

When a contractor finishes a maintenance check, the operator needs to withdraw access to machine records while production checks continue. Nexus Secure Core studies how to do this for individual software functions. A *cell* is an instance that performs a function with a defined set of permissions. The operator can withdraw its access before it stops. Its replacement requires fresh authorisation.

Internal experiments on 17 and 18 December examined how an independent function performs during this transition. On 18 December, two runs with **12,500 lightweight Rust cells** delivered **250,000 acknowledgments on time**. Each run included one revocation. The independent monitoring cell kept every scheduled slot in both runs.

## What an operator should be able to verify

Three observations help establish whether the system behaves as intended.

1. **Access.** Once revocation is confirmed, the system must deny a new request that relies on the old permission. A previously authorised response may arrive later. The order of decisions matters. Revocation leaves previously delivered data intact.
2. **Continuity.** An independent function must produce new results through the transition. The experiment records skipped monitoring slots and the longest interval between acknowledgments.
3. **Recovery.** The operator should be able to verify that the original instance stopped, that the replacement received its own authorisation and that it returned a first response. The harness verifies cleanup for each instance.

## Proposed use case — Maintenance assistant

A workshop investigates a rise in rejected 500 g pouches. An operator temporarily grants an assistant access to maintenance records. The assistant analyses the first reading. The operator then narrows access to machine 42 within the same conversation.

**Planned demonstration scenario**

```mermaid
flowchart LR
  A["Diagnosis in progress"] --> B["Revocation confirmed"]
  B --> C["General archive<br/>Read denied"]
  C --> D["Fresh authorisation<br/>Machine 42 only"]
  D --> E["New reading<br/>Access granted"]
  Q["Quality control"] --> R["Pouch 01<br/>500 g · Pass"]
  R --> S["Pouch 02<br/>487 g · Set aside"]
  S --> T["Pouch 03<br/>501 g · Pass"]
  style C fill:#fff1f1,stroke:#c62831,color:#17191b
  style S fill:#fff1f1,stroke:#c62831,color:#17191b
```

| Demonstration step | What the operator should see |
| --- | --- |
| Temporary access | The assistant receives an authorised reading. The operator can see the scope and duration of access. |
| Revocation | The operator receives confirmation. The assistant requests a fresh reading from the general archive and is denied. |
| New access | With fresh authorisation, the assistant reads a value from machine 42. The general archive remains closed. |
| Concurrent quality control | Quality control flags a 487 g pouch outside the 495–505 g tolerance and checks the next pouch. |

The proposed demonstration uses a simulated line. The operator retains responsibility for production decisions. The published measurements cover test cells. The AI user experience, physical machine control and industrial functional safety each require separate evaluation.

## Data sovereignty and local operation

For a small business, the practical questions are where its data goes and who can read it. The project aims to support deployment on the organisation’s own infrastructure. A data sovereignty assessment should document where the model, data sources, logs and backups reside, identify outbound traffic and verify operation during a loss of external connectivity.

A single interface should let operators review current permissions, revoke them and check the outcome. The time these tasks take and the likelihood of operator error still need to be assessed with users.

## Measurement method

The harness schedules one read per cell in each one-second round. A read meets its deadline if the acknowledgment arrives before the round ends. The denominator includes all 125,000 scheduled reads per run, including any unanswered requests. Independent monitoring reads are counted separately.

- **Environment.** Virtualised Ubuntu ARM64, 10 vCPUs and 6,908 MiB of allocated RAM. At 12,500 cells, eight fixed workers share a CPU quota equivalent to nine cores with the rest of the group.
- **Duration.** Ten rounds per run. Startup, cell memory sampling and cleanup take place outside the ten-second load window. Revocation takes place in round six.
- **Latency.** The 99th percentile (p99) gives the time within which 99% of reads were acknowledged. Timing from round start includes the wait for service. Timing from service start covers processing through acknowledgment.
- **Memory.** Summed proportional set size (PSS) apportions shared pages among the processes that use them. Peak group memory covers a wider set of resources and may occur at a different time.
- **Revocation.** The call duration and time to durable confirmation both start when the harness requests revocation. Durable confirmation includes independent verification. The time from round start to the request describes when the event took place in the scenario.

## Results

### 18 December 2026 · 12,500 concurrent cells

B4 is the baseline. S1 evaluates changes to strengthen Linux confinement. Each column represents one run.

| Measurement | B4 | S1 |
| --- | ---: | ---: |
| Reads acknowledged on time | 125,000 / 125,000 | 125,000 / 125,000 |
| Cells with ten on-time acknowledgments | 12,500 | 12,500 |
| p99 from service start | 1.012 ms | 1.197 ms |
| p99 from round start | 713.997 ms | 841.528 ms |
| Last acknowledgment in the slowest round | 773.599 ms | 937.370 ms |
| Time to start all 12,500 cells | 255.2 s | 256.1 s |
| Combined cell PSS before load | 1,474.4 MiB | 1,482.4 MiB |
| Peak group memory | 3,157.1 MiB | 3,166.6 MiB |
| Average CPU use during active intervals, in core equivalents | 6.85 | 6.86 |
| Instances cleaned up | 12,500 | 12,500 |

![Round duration for B4 and S1. Both runs peak in the revocation round.](figures/12500-en.svg)

[Time to last acknowledgment for all twenty rounds in milliseconds](results/12500-rounds.csv)

### Revocation and continuity in round six

| Observation | B4 | S1 |
| --- | ---: | ---: |
| Revocation request from round start | 86.397 ms | 133.305 ms |
| Call return from request | 12.634 ms | 9.541 ms |
| Durable confirmation from request | 21.931 ms | 15.068 ms |
| Replacement cell recovery | 29.926 ms | 43.485 ms |
| Longest gap between independent acknowledgments | 14.364 ms | 16.567 ms |
| Skipped 10 ms monitoring slots | 0 | 0 |

The S1 request occurred 46.908 ms later in the round. Durable confirmation took 6.863 ms less once requested. Measured from round start, confirmation therefore arrived at approximately **148.4 ms in S1 and 108.3 ms in B4**. The two timing boundaries answer different questions.

The independent cell served every scheduled slot. Responses take different amounts of time, so two acknowledgments can arrive more than 10 ms apart. Neither run recorded CPU quota throttling or out-of-memory events. S1 passed 103 targeted regression checks, including 57 on Windows and 46 on Linux. These cover selected behaviours. The new confinement restrictions still need individual testing.

### Client memory at 200 cells

In a separate comparison at the same offered load, combined PSS for lightweight clients fell from 969.16 MiB in Python to 26.58 MiB in Rust, a 97.26% reduction. Startup fell from 5.83 to 1.41 seconds. The memory required for an AI model and its session data remains to be measured.

### 17–18 December 2026 · 4,000 concurrent cells

Three ten-second runs delivered **120,000 reads acknowledged on time**. Each of the 4,000 lightweight Rust cells had one read due in every one-second round. The longest round took 911.7 ms. After each run, the harness verified shutdown and cleanup for every instance.

All three runs used the same Ubuntu ARM64 virtual machine with a shared CPU quota equivalent to two cores. Starting the cells took 52.9–54.9 seconds outside the load window. Peak memory for the group ranged from 1,221.4 to 1,244.4 MiB.

In round six, the harness revoked a test cell’s permissions and verified that it had stopped before starting its replacement. Attempts to reuse old permissions were denied. An independent cell completed 64 monitoring reads per run. Run two skipped one 10 ms slot. Run three evaluated a change to how the replacement cell starts. It skipped no slots, but durable confirmation of revocation took 22.834 ms, up from 12.527 and 13.059 ms. This measurement includes independent verification after the call returns.

The [three-run summary](results/HISTORY.md#results) explains the timing boundaries and how the third run’s archive was reprocessed. The [30-round dataset](results/4000-rounds.csv) gives the time in milliseconds from each scheduled round start to its last acknowledgment.

### 13 December 2026 · 200 cells over five minutes

Four five-minute runs at 200 cells each delivered 60,000 verified reads within their deadlines, totaling 240,000. The fixed load was 200 reads per second, with average CPU use of 39–40% of one core and median memory use of 1.12–1.13 GiB on virtualized Ubuntu ARM64.

The internal R2 campaign recorded six passing tests out of six. Additional tests addressed recovery, continuity and interruptions. Service recovery after VM boot took 171–233 ms (rounded).

## Limitations and next steps

With one run per version, the effect of confinement changes on latency remains uncertain. The revocation figures describe two observed events. Establishing a maximum response time or estimating peak throughput would require a different protocol. Duration, CPU quotas and software versions vary across the 200-, 4,000- and 12,500-cell experiments.

Planned work includes repeated runs, multiple revocations under sustained load, monitoring of independent functions and replication on a second machine. An integration test should verify withdrawal of access during an AI conversation using synthetic data.

The project is a research prototype. The internal experiments carry no independent audit or certification. Operators retain their industrial safety, backup and monitoring systems. This paper publishes observations and evaluation methods. Engine source code, internal interfaces and detailed traces remain confidential.

[Back to the overview](../README.md) · [Data and earlier experiments](results/HISTORY.md)
