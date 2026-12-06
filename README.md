# KFE-100: Quantum Algorithms for the Real-Time Control Loop: HHL Equilibrium Reconstruction, Disruption State-Estimation, and Edge-Turbulence Simulation with Resource-Honest Advantage Accounting

- **Paper:** [10.5281/zenodo.24546942](https://doi.org/10.5281/zenodo.24546942)
- **Author:** P. I. Ford, Kronos Fusion Energy ([ORCID 0000-0003-0395-1752](https://orcid.org/0000-0003-0395-1752))
- **Published:** 3 December 2026
- **Collection:** Kronos Fusion Energy, Dec 2026 Edition ([10.5281/zenodo.24852053](https://doi.org/10.5281/zenodo.24852053))
- **Code:** [kronos-quantum](https://github.com/KronosFE/kronos-quantum), the KODEX quantum code family
- **Licenses:** code Apache-2.0; data, figures and text CC-BY-4.0

## Abstract

> The real-time control loop of a compact spherical-tokamak breeder must reconstruct the equilibrium, watch for disruptions, and shape the plasma edge faster than a 9.66 MA plasma at a major radius of 1.20 m can move. This record formalises a stack of four control-loop quantum algorithms as rigorous problems: an HHL-class linear solver for live Grad-Shafranov equilibrium reconstruction, a quantum-kernel state-estimator for disruption and runaway-electron precursor detection, a Hamiltonian simulation of edge and scrape-off-layer turbulence for a predictive detachment controller, and a quantum-machine-learning surrogate for live transport prediction. Each is placed against the classical frontier through an explicit advantage inequality. Alongside the designs it reports a completed characterization: the quantum-ML classifier loses discriminating power as it scales, with the area under the ROC falling from 0.817 at four qubits to 0.691 at eight (the calibrated signature of exponential kernel concentration, at a per-qubit variance decay of about 0.14), and a fault-tolerant kernel evaluation is 9 to 11 orders of magnitude slower than the classical route. Fault-tolerant resource estimates for the solver-class algorithms confirm that none clears the advantage bar today: the six-dimensional kinetic encoding needs about 44 logical qubits and about 19 days of single-instance runtime, the linearised kinetic instance 11 to 19 logical qubits, and the equilibrium solve on the order of 1e17 Toffoli-equivalent T-gates, twelve orders of magnitude beyond the sub-millisecond loop budget at an optimistic magic-state throughput of 1e8 per second. The honest conclusion is stated once: there is no measured quantum advantage on these control problems today. The control loop stays classical and authoritative on the GPU high-performance-computing campaign, the working quantum element is a demonstrated in-winding NV-diamond sensor at 0.189 pT Hz^-1/2, and the solver-class designs are staged behind an explicit latency-and-fidelity acceptance bar. The breeder (Hyperion) has a fuel mission and makes no net-electricity claim. Public baseline only: no financial, supply-chain, or intellectual-property content, and no compute-cost quantity is reported.

## What is in this repository

| Path | Contents |
|---|---|
| [`quantum-algorithms-for-the-real-time-control-loop-hhl.pdf`](quantum-algorithms-for-the-real-time-control-loop-hhl.pdf) | The paper, print-clean PDF |
| [`quantum-algorithms-for-the-real-time-control-loop-hhl.html`](quantum-algorithms-for-the-real-time-control-loop-hhl.html) | The paper as a self-contained web page ([read it online](https://kronosfe.github.io/Publications/KFE-100%20%E2%80%94%20quantum-algorithms-for-the-real-time-control-loop/quantum-algorithms-for-the-real-time-control-loop-hhl.html)) |
| [`KFE-100_package/`](KFE-100_package) | The data and code package: `data/`, `inputs/`, `scripts/`, `figures/`, a README, reproduction notes, provenance, data dictionary and SHA-256 checksums |
| `KFE-100_share.png` | Share image |
| `CITATION.cff` | Citation metadata (GitHub: Cite this repository) |
| `LICENSE` | Apache License 2.0 for the code; data, figures and text are CC-BY-4.0 ([`KFE-100_LICENSE-DATA`](KFE-100_package/KFE-100_LICENSE-DATA)) |

## Reproduce

```bash
cd KFE-100_package
sh KFE-100_verify.sh       # check every file against its SHA-256 checksum
sh KFE-100_reproduce.sh    # regenerate the figures from data/ and re-run the public-canon check
```

Environment, dependencies and expected outputs: [`KFE-100_REPRODUCE.md`](KFE-100_package/KFE-100_REPRODUCE.md).
Provenance and validation: [`KFE-100_PROVENANCE.md`](KFE-100_package/KFE-100_PROVENANCE.md).
Field definitions: [`KFE-100_DATA_DICTIONARY.md`](KFE-100_package/KFE-100_DATA_DICTIONARY.md).

## Cite

Ford, P. I. (2026). *Quantum Algorithms for the Real-Time Control Loop: HHL Equilibrium Reconstruction, Disruption State-Estimation, and Edge-Turbulence Simulation with Resource-Honest Advantage Accounting*. Kronos Fusion Energy, Dec 2026 Edition. https://doi.org/10.5281/zenodo.24546942

## More from the edition

The other papers are in [KronosFE/Publications](https://github.com/KronosFE/Publications) and at
[kronosfusionenergy.com/publications](https://www.kronosfusionenergy.com/publications).
Kronos Fusion Energy is a family-owned American company; public enquiries go through
[kronosfusionenergy.com/contact](https://www.kronosfusionenergy.com/contact).
