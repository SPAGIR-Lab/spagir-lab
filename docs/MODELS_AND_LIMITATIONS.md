# Models, Engines & Known Limitations (`SimCore 5.6`)

SPAGIR Lab is built around transparent scientific models rather than scripted animations. Below is a concise summary of what runs underneath each web module and where the current approximations still need work.

## 1. Calculation Engines

| Subsystem | Underlying Model / Method | Scope |
|---|---|---|
| **Aqueous Speciation & pH** | **PHREEQC** aqueous thermodynamic solver | Ion equilibria, acid-base titration curves, buffer systems, mineral/salt precipitation |
| **Non-Ideal Mixtures & Boiling** | **UNIFAC** activity coefficient model | Vapor-liquid equilibrium (VLE), azeotropes, non-ideal liquid mixtures, fractional distillation |
| **Reaction Kinetics & Thermochemistry** | Arrhenius rate kinetics + enthalpy/heat-capacity balance (`SimCore 5.6`) | Isothermal and adiabatic ΔT trajectories, 42,693 engine substances, 65,246 reactions |
| **3D Geometry & Conformers** | **RDKit MMFF94** force-field optimization + VSEPR fallback | Instant 2D → 3D coordinates, export to `SDF`, `PDB`, `XYZ`, `CML`, `ORCA`, `GLB`, `OBJ`, `STL` |
| **Electronic Structure & Orbitals** | Extended Hückel Theory (EHT) + Gasteiger partial charges + Marching Cubes isosurfaces | Interactive 3D HOMO/LUMO orbitals, dipole moments, and electrostatic potential (ESP) surface visualization |
| **AI Retrosynthesis** | **SpagirRetro v5** (A* AND-OR tree search) + **SpagirNet v5.2** round-trip check + `SimCore` check | Multi-step organic synthesis trees, bond disconnection/protection, scaled BOM, Atom Economy, PMI |

## 2. Current Known Limitations (Honest List)

We track known scientific simplifications openly so educators and chemists know where to double-check results:

1. **Solid-state hydration induction periods:** Hemihydrate gypsum setting and Portland cement hydration currently proceed without a realistic induction delay (solution precipitation/first-order kinetics act too fast compared to lab timing).
2. **Complex heterocyclic / stereoselective retrosynthesis:** On unusual polycyclic heterocycles or tight asymmetric stereocontrol, AI-proposed conditions can be suboptimal — use the round-trip verification indicator and manual step editor to validate routes before lab work.
3. **Semi-empirical quantum orbitals:** In-browser HOMO/LUMO and ESP surfaces use EHT/Gasteiger for real-time speed; for publication-grade DFT accuracy, export the `.inp` geometry directly to **ORCA** from the Constructor.
4. **Mobile ergonomics:** Complex multi-panel workbenches (`/retrosynthesis`, `/sandbox`, `/constructor`) are usable on mobile, but desktop/tablet screens provide a noticeably better workflow.

## 3. Reporting Scientific Discrepancies

If you spot a pH mismatch, missing precipitate, broken stoichiometry, or unrealistic synthesis condition:
- Open an issue at [SPAGIR-Lab/spagir-lab/issues](https://github.com/SPAGIR-Lab/spagir-lab/issues) with the reactants/SMILES, temperature/pressure conditions, expected experimental reference, and observed output.
