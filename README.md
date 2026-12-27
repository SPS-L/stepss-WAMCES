# WAMCES: European Power System for Wide-Area Monitoring and Control

Conversion to RAMSES and HELIOS format of the WAMCES model of R. Musca, M. G. Ippolito and E. Riva Sanseverino (University of Palermo), published on Zenodo ([doi:10.5281/zenodo.18721887](https://doi.org/10.5281/zenodo.18721887)) under CC BY 4.0. See [License and attribution](#license-and-attribution).

**A dynamic model of the Continental European power system built for wide-area monitoring and control studies, converted to RAMSES format.**

This repository holds the WAMCES model of Musca, Ippolito and Riva Sanseverino (University of Palermo), prepared for use with the [STEPSS](https://stepss.sps-lab.org/) power system simulation platform (RAMSES dynamic simulator, HELIOS power flow and the stepss Python API). The model is published as MATLAB/Simulink; the RAMSES data files here are converted from it, and the original archives are kept unmodified in `original-data/` as the provenance record.

The system has 3809 buses across 25 country codes at 380, 220, 132 and 750 kV, 7343 branches, 618 synchronous machines with 1854 controllers (an AVR, a PSS and a turbine/governor each), 300 grid-forming and 500 grid-following converters, and 1573 phasor measurement units, one at every bus above 230 kV. The base is 100 MVA at 50 Hz.

What distinguishes it from other European models is that the measurement and control layer is modelled explicitly: the PMUs are represented by their phase-locked loops rather than as ideal sensors, communication latencies are second-order Pade approximants, and the grid-forming converters double as the actuators of a wide-area damping control that feeds back the average of all PMU frequencies. The authors validate it against the ENTSO-E initial dynamic model under a 1000 MW imbalance in Western Europe, recovering the West to East inter-area mode at about 0.13 Hz.

## Contents

| Path | Description |
|------|-------------|
| `wamces_lf.dat` | The network: buses with their loads, lines, transformers, generators and the slack. Read by both engines |
| `wamces_lfres.dat` | The operating point, as `LFRESV` records taken from the published power flow solution. This is what initialises a RAMSES run |
| `wamces_dyn.dat` | Dynamic data only: 618 `SYNC_MACH` with their exciter, stabiliser and governor, plus 300 `GFOR`, 500 `GFOL` and 1573 `PMU` injectors. Loaded together with the two files above |
| `wamces_voltrat.dat` | Solved voltages as HELIOS writes them, kept for comparison against `wamces_lfres.dat` |
| `wamces_settings.dat` | Solver settings. Uses `$OMEGA_REF COI`, which the PMU model needs for its reference-frame observables |
| `wamces_obs.dat` | Observables selection (`SYNC *` and `INJEC *`) |
| `wamces_flat.dst` | No-disturbance scenario, used to check that the case initialises and stays still |
| `wamces_dist.dat` | The disturbance load for the power-imbalance case: a constant-impedance injector at `ES2178`, the bus the upstream script perturbs, starting at zero power |
| `wamces_step.dst` | The paper's 1000 MW power-imbalance scenario, stepping that load at t = 1 s and running to 51 s |
| `wamces_dyn_sm.dat` | `wamces_dyn.dat` with every `INJEC` record removed: the 618 machines and their controllers only, the configuration of the paper's validation case (Figure 12) |
| `wamces_flat.cfg`, `wamces_step.cfg`, `wamces_step_sm.cfg` | STEPSS scenario files for the flat run, and for the 1000 MW step with the full plant and with the machines only. Open one in the STEPSS GUI through **File > Load configuration**; paths are relative, and each lists `license.dat` as its last data file |
| `tools/wamces_to_ramses.py` | Regenerates `wamces_lf.dat`, `wamces_lfres.dat` and `wamces_dyn.dat` from the published tables; see *Regenerating the data files* for the other three. Each conversion decision is documented in its docstrings |
| `tools/bench_machine.py` | Two-bus bench carrying the same machine, exciter and governor records, for checking the device mapping without the full network or a licence |
| `original-data/` | The published model as distributed: the MATLAB/Simulink archive and the CSV export of its nine data tables |
| `doc/` | `electricity-07-00028.pdf`, the paper describing the model |
| `PaperReplication.ipynb` | Reproduces every simulation of the paper: the validation (Figure 12), the modal analysis (Tables 2 to 4), forced oscillations (Figure 13), the Iberian split (Figure 14) and the power imbalance without and with wide-area damping control (Figures 15 and 16). Committed with its outputs |
| `reference/matlab_fig15_area_means.csv` | The upstream MATLAB run reduced to area-mean frequencies and its oscillation energy, for the Figure 15 comparison |
| `tools/export_matlab_reference.py` | Regenerates that file from `model/wamces_reference.mat`, which a run of the MATLAB model writes |

`license.dat`, the extracted `model/` and `original-data/csv/` folders, the notebook's `runs/` folder and all simulation outputs are not tracked.

## Quick Start

The network exceeds the 1000-bus limit of free RAMSES builds, so a dynamic run needs a full licence. Put the `$LICENSE` record in `license.dat`, which is not tracked, and add it as an extra data file. HELIOS has no bus limit, so the power flow half runs without one.

With [stepss](https://stepss.sps-lab.org/python/):

```python
import stepss
case = stepss.cfg()
case.addData('wamces_lf.dat')
case.addData('wamces_lfres.dat')
case.addData('wamces_dyn.dat')
case.addData('wamces_settings.dat')
case.addData('license.dat')
case.addDst('wamces_flat.dst')
case.addObs('wamces_obs.dat')
case.addTrj('wamces_flat.trj')
stepss.sim().execSim(case)
```

Or open one of the three `.cfg` scenario files in the STEPSS GUI with **File > Load configuration**, after placing `license.dat` beside it. Run scripts from this folder so the relative paths resolve.

The power flow alone, which needs no licence:

```python
from stepss.helios import HeliosSession
pf = HeliosSession()
pf.load_file('wamces_lf.dat')
assert pf.solve()
pf.write_voltrat('wamces_voltrat.dat')
pf.close()
```

## Regenerating the data files

```sh
unzip original-data/raw_csv_data.zip -d original-data/csv
unzip original-data/wamces_model.zip -d model
python3 tools/wamces_to_ramses.py
```

The converter reads the CSV tables and the power flow solution from the MATLAB archive, and rewrites `wamces_lf.dat`, `wamces_lfres.dat` and `wamces_dyn.dat`; `wamces_dyn_sm.dat` is `wamces_dyn.dat` with the `INJEC` records removed, and `wamces_dist.dat` is written by hand. It never modifies `original-data/`.

## Status

**Runs.** The full system initialises and simulates. A 20 s no-disturbance run takes about 7 s, and every device sits still, which is the check that the conversion is self-consistent: worst relative drift is 2.6e-11 across the 618 machines, and below 1.3e-14 across all 2373 converters and PMUs.

The conversion is validated against the source model in four independent ways:

- the admittance matrix rebuilt from `wamces_lf.dat` matches the MATLAB one to 3.9e-10 relative, with an identical sparsity pattern;
- HELIOS solving the network from cold reproduces the published operating point to 7.4e-5 pu in magnitude and 0.013 degrees in angle;
- feeding `wamces_lfres.dat` back as input converges in one Newton iteration, the round-trip property that says the data and its voltages belong together;
- the 39 machines that the upstream script up-rates are reproduced with the same indices and the same loading figures.

**Every disturbance case runs, with the full plant.** The 1000 MW step runs 51 s in about 40 s with all 800 converters and 1573 PMUs in service; on the machines alone it takes about 20 s. `PaperReplication.ipynb` reproduces every simulation of the paper on this basis. Against the upstream MATLAB run of the same case, the oscillation energy and the West to East inter-area mode agree closely; the notebook records where and why the replication departs.

**Requires RAMSES 3.82 or newer, and 3.83 for any disturbance with the converters in service.** Engines before 3.82 stop while reading the network and report the 1000-bus limit whatever licence is present, and they cannot hold this system's Jacobian.

Verified against **stepss 3.83** (RAMSES 3.83, HELIOS 1.4.1) on Linux. The upstream MATLAB model was re-run under R2026a Update 5 to confirm it still loads, compiles and simulates.

Every device uses a registered model from the standard library, so nothing here needs a custom engine build. Two approximations remain, both in the converters and both recorded in `CLAUDE.md`: the grid-following converter's PI phase-locked loop is reduced to the single first-order response time the library model exposes, and neither converter model carries the voltage-loop gains of the original. The grid-forming converter's swing dynamics transfer exactly.

### The wide-area control layer

The wide-area control is not part of the data files. The model as published runs open-loop, because the upstream script zeroes the control gain, and that is the base case the files reproduce. The control layer, the PMU average, the communication latencies and the actuation through the grid-forming converters, runs from Python in `PaperReplication.ipynb`, pausing the simulation every 20 ms. The paper does not publish the gain it used, so the notebook sweeps it.

## Documentation

The data formats are documented in the STEPSS user guide at [stepss.sps-lab.org](https://stepss.sps-lab.org/). The model itself is described in the paper included as `doc/electricity-07-00028.pdf`. `CLAUDE.md` records the conversion decisions, the device mapping, and the properties of the source data that are not obvious from either.

## Data source and citation

The model is published by its authors on Zenodo and described in an open-access paper. Cite both when using it:

> R. Musca, M. G. Ippolito and E. Riva Sanseverino, "Dynamic Model of the European Power System for Wide-Area Monitoring and Control Applications," *Electricity*, vol. 7, no. 2, art. 28, 2026. [https://doi.org/10.3390/electricity7020028](https://doi.org/10.3390/electricity7020028)

- Paper: [https://www.mdpi.com/3822552](https://www.mdpi.com/3822552)
- Model data: R. Musca, "WAMCES - Wide-Area Monitoring and Control of the European power System," Zenodo, 2026. [https://doi.org/10.5281/zenodo.18721887](https://doi.org/10.5281/zenodo.18721887)

## License and attribution

The WAMCES model is © its authors (R. Musca, M. G. Ippolito and E. Riva Sanseverino, University of Palermo) and is distributed on Zenodo under the [Creative Commons Attribution 4.0 International licence](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0), [doi:10.5281/zenodo.18721887](https://doi.org/10.5281/zenodo.18721887). The paper in `doc/` is an open-access article of the same authors under CC BY 4.0.

| Content | Licence | Changes to the original |
|---|---|---|
| `original-data/` | CC BY 4.0, Musca et al. | none; the two archives are as distributed on Zenodo |
| `doc/electricity-07-00028.pdf` | CC BY 4.0, Musca et al. | none |
| `wamces_*.dat`, `wamces_*.dst`, `wamces_*.cfg`, `reference/` | CC BY 4.0; adapted from the WAMCES model by SPS-L | converted from the MATLAB/Simulink tables to RAMSES and HELIOS records; the device models are those of the RAMSES library, with the two converter approximations given under Status; machine ratings as up-rated by the upstream script; scenario and settings files added |
| `README.md`, `CLAUDE.md`, `PaperReplication.ipynb` | CC BY 4.0, SPS-L | |
| `tools/` | Apache-2.0, SPS-L (`tools/LICENSE`) | |

The full text of CC BY 4.0 is in `LICENSE`. Reuse of the data files requires credit to the original authors with the reference above and a statement of any further change. The authors of the original model have not reviewed or endorsed this conversion.

## Authors

Original model by Rossano Musca, Mariano Giuseppe Ippolito and Eleonora Riva Sanseverino, Engineering Department, University of Palermo.

RAMSES conversion maintained by the [Sustainable Power Systems Laboratory (SPS-L)](https://sps-lab.org/) at the Cyprus University of Technology, under the direction of Dr. Petros Aristidou.
