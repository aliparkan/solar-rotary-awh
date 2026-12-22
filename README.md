# Solar-driven Rotary Atmospheric Water Harvesting

**Computational modeling · Heat and mass transfer · Renewable energy systems**

A research portfolio by **Ali Parkan** exploring solar-powered atmospheric water harvesting through a rotary adsorption wheel, transient transport simulation, and climate-dependent operating analysis.

> **Research status:** numerical investigation completed; manuscript preparation ongoing. This public page summarizes the research. The complete source code, datasets, and detailed numerical results remain in a separate private research repository and are available to authorized academic reviewers upon request.

## Research question

How do material properties, climatic conditions, and operating parameters influence water recovery from ambient air when thermal regeneration and auxiliary power are supplied by solar energy?

The system combines an adsorption path and a closed regeneration loop. It couples the rotary sorbent wheel, solar air heater, air-cooled condensation, regeneration air inventory, and photovoltaic-constrained operating conditions without a refrigeration compressor or grid supply.

## System concept

```mermaid
flowchart LR
    A[Ambient air] --> B[Adsorption sector]
    B --> C[Dryer exhaust]
    B -. Rotating sorbent wheel .-> D[Regeneration sector]
    E[Flat-plate solar air heater] --> D
    D --> F[Air-cooled condenser]
    F --> G[Collected water]
    F --> H[Return air inventory]
    H --> E
    P[Photovoltaic supply] -. Fan and motor power .-> B
    P -. Auxiliary power .-> H
```

*Conceptual process diagram; not a fabrication drawing.*

## Computational research scope

| Scope | Study design |
|---|---|
| Adsorbent materials | Silica gel/PVP2, MOF-801/PVP5, Al-Fumarate |
| Climatic cases | Tehran, Rasht, Bandar Abbas |
| Annual evaluation | 9 city–material simulations |
| Operational sensitivity | 99 cases covering wheel speed, air operation and sector geometry |
| Energy system | Solar thermal regeneration with PV-powered fans and motor |
| Verification | Conditional channel-level literature comparison and numerical diagnostics |

## Numerical methodology

- Coupled transient heat and mass balances for air–solid exchange.
- Source-specific water adsorption equilibrium and kinetic models.
- Cyclic wheel discretization with adsorption and regeneration sectors.
- Finite-UA air-cooled condenser and regeneration-loop inventory.
- Weather-driven operation, solar thermal input, and direct-PV auxiliary constraints.
- Structured checkpoint/restart, mass and energy closure checks, and case-wise output audits.

```mermaid
flowchart TD
    A[Weather and solar forcing] --> B[Check operating conditions and PV budget]
    B --> C[Update coupled wheel and air-loop states]
    C --> D[Evaluate condensation and auxiliary power]
    D --> E[Record water, energy and diagnostics]
    E --> F{End of simulation?}
    F -- No --> B
    F -- Yes --> G[Aggregate and compare scenarios]
```

## Scientific and engineering contributions

The numerical campaign enables **consistent comparison of three adsorbents on a common active dry-mass basis** across geographically distinct conditions, with climate-driven annual evaluation and parameter-wise operating sensitivity. The work integrates transport modeling, energy-system constraints, numerical verification, and reproducible computational workflows.

Results are modeled rather than measured device performance. Literature comparisons are component-level and conditional; full-device experimental validation, broader climate ensembles, and interaction-aware optimization remain future research directions.

## Research tools and capabilities

Python · NumPy · SciPy · Pandas · Matplotlib · SQLite checkpointing · Scientific data processing · Numerical model verification · Git

## Access for academic review

The full private research repository contains the simulation framework, parameter-source register, verification evidence, annual and sensitivity outputs, and reproduction instructions. For access, please contact the maintainer through the academic contact details on [my GitHub profile](https://github.com/aliparkan). Access is granted to individual approved reviewers.

**Public overview only.** Rights and formal authorship of the collaborative research remain subject to the research team and manuscript agreement. No unpublished full results, source code, or restricted meteorological datasets are released here.
