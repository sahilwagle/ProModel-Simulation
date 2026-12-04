# Discrete Event Simulation and Performance Optimisation of an Automotive Component Manufacturing Line

## Project Overview

This project uses **ProModel** to simulate a hypothetical automotive component manufacturing line and investigate how workstation capacity affects production-system performance.

The model represents a sequential manufacturing process consisting of CNC machining, drilling, and inspection. A baseline configuration was simulated and compared against two capacity-optimisation scenarios.

The objective was to identify bottlenecks, understand workstation interactions, and evaluate how adding parallel machine capacity changes system utilisation.

> **Note:** This is an academic simulation using assumed input parameters, not measured data from an actual manufacturing facility.

## 1. Manufacturing Process

The simulated production flow is:

`Raw Material Storage → CNC Machining → Drilling → Inspection → Finished Goods`

| Process | Assumed processing time |
|---|---:|
| CNC machining | 5 minutes |
| Drilling | 4 minutes |
| Inspection | 2 minutes |
| **Total processing time** | **11 minutes** |

### Entity and arrival configuration

- Entity: `COMPONENT`
- Initial location: `RAW_STORAGE`
- Arrival quantity: 1 component per arrival
- First arrival: 0 minutes
- Inter-arrival time: 3 minutes
- Number of arrivals: 160
- Intended simulation duration: 8 hours

The assumed arrival rate is:

\[
\lambda = \frac{60}{3}=20\text{ components/hour}
\]

Where:
- \(\lambda\) = component arrival rate
- 60 = minutes per hour
- 3 = inter-arrival time in minutes

## 2. Model Assumptions

To keep the initial model focused on machine-capacity behaviour, the following assumptions were used:

1. Only one type of automotive component is manufactured.
2. All components follow the same processing sequence.
3. Processing times are deterministic and remain constant.
4. Raw-material and finished-goods storage have unlimited capacity.
5. All components pass inspection; rejection and rework are not modelled.
6. Material-handling and transportation times are excluded.
7. Operators, labour constraints, machine failures, and maintenance are not modelled.
8. The baseline uses one unit at each workstation.

These assumptions simplify the system and allow machine-capacity constraints to be studied independently.

## 3. Theoretical Workstation Capacity

For a single machine:

\[
C = \frac{60}{t}
\]

Where:
- \(C\) = theoretical capacity in components per hour
- \(t\) = processing time in minutes per component

| Workstation | Processing time | Single-unit capacity |
|---|---:|---:|
| CNC | 5 min | 12 components/hour |
| Drilling | 4 min | 15 components/hour |
| Inspection | 2 min | 30 components/hour |

The baseline line capacity is limited by CNC machining, which has the lowest theoretical capacity.

Since the assumed arrival rate is 20 components/hour, demand exceeds the baseline CNC capacity.

## 4. Simulation Scenarios

### Scenario 0 — Baseline

- 1 CNC machine
- 1 drilling machine
- 1 inspection station

### Scenario 1 — Dual CNC

- 2 CNC units
- 1 drilling machine
- 1 inspection station

The objective was to increase the capacity of the initial bottleneck and observe whether the constraint shifted downstream.

### Scenario 2 — Dual CNC and Dual Drilling

- 2 CNC units
- 2 drilling units
- 1 inspection station

The objective was to increase drilling capacity after it became heavily utilised in Scenario 1.

## 5. Simulation Results

### Workstation utilisation

| Workstation | Baseline | Scenario 1 | Scenario 2 |
|---|---:|---:|---:|
| CNC | 100% | 100% | 83.13% |
| Drilling | 79% | 98.96% | 65.94% |
| Inspection | 39% | 49% | 65.94% |

### Entity state distribution

| Entity state | Baseline | Scenario 1 | Scenario 2 |
|---|---:|---:|---:|
| In Operation | 10.58% | 15.83% | 100% |
| Blocked | 89.42% | 84.17% | 0% |

*Entity-state percentages are reproduced from the ProModel Output Viewer. They describe entity states and should not be confused with workstation utilisation.*

## 6. Engineering Analysis

### Baseline

CNC machining recorded 100% utilisation, identifying it as the primary capacity constraint.

The CNC workstation's theoretical capacity is 12 components/hour, below the assumed arrival rate of 20 components/hour. This indicates insufficient CNC capacity to process incoming demand continuously.

### Scenario 1 — Dual CNC

Adding a second CNC unit increased the theoretical CNC capacity from 12 to 24 components/hour.

However, drilling utilisation increased from 79% to 98.96%.

This indicates that increasing upstream capacity allowed more components to reach the drilling stage, exposing drilling as the next major constraint.

### Scenario 2 — Dual CNC and Dual Drilling

Adding a second drilling unit increased theoretical drilling capacity from 15 to 30 components/hour.

The resulting workstation utilisation was:

- CNC: 83.13%
- Drilling: 65.94%
- Inspection: 65.94%

The reduction in CNC utilisation indicates that CNC experienced less downstream blocking and could transfer completed components more readily.

The similar drilling and inspection utilisation values suggest a more balanced distribution of workload across the downstream workstations.

### Why did CNC utilisation decrease?

In Scenario 1, the single drilling unit was heavily loaded. Completed components could accumulate before drilling, preventing CNC from transferring work downstream.

In Scenario 2, the additional drilling capacity reduced this constraint. CNC could transfer completed components more readily, reducing the time it spent blocked.

Therefore, lower CNC utilisation does not necessarily indicate poorer performance. It can indicate improved flow through the manufacturing line.

## 7. Conclusion

The simulation demonstrates how a bottleneck in a sequential manufacturing system can shift when capacity is added to an upstream workstation.

The baseline identified CNC machining as the primary bottleneck. Increasing CNC capacity shifted the constraint towards drilling. Increasing both CNC and drilling capacity produced a more balanced workstation-utilisation profile.

The project demonstrates the use of discrete-event simulation for:

- Identifying production bottlenecks.
- Evaluating parallel workstation capacity.
- Understanding blocking and flow between processes.
- Comparing alternative manufacturing configurations.
- Supporting capacity-planning decisions.

Scenario 2 produced the most balanced utilisation profile among the three configurations evaluated.

## 8. Limitations and Future Improvements

The model is intentionally simplified. Further development could include:

- Stochastic processing and arrival-time distributions.
- Inspection rejection and rework loops.
- Machine breakdowns and preventive maintenance.
- Operator and labour constraints.
- Material-handling and transportation times.
- Buffer-capacity constraints.
- Measurement of completed-part throughput, average waiting time, and work-in-process.
- Multiple replications and statistical comparison of scenarios.

These additions would make the model more representative of a real manufacturing environment.

## Tools Used

- ProModel — Discrete-event simulation and performance analysis.
- GitHub — Project version control and documentation.

## Project Type

Academic simulation project | Manufacturing Systems | Discrete-Event Simulation | Production Bottleneck Analysis | Capacity Optimisation
