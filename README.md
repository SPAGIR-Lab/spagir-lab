<p align="center">
  <img src="./assets/overview.jpg" alt="SPAGIR Lab — Interactive Chemistry Workspace" width="100%" />
</p>

# SPAGIR Lab — Public Hub, Datasets & Documentation

[![Platform](https://img.shields.io/badge/Web%20Platform-lab.spagir.com-C8A86B?style=flat-square)](https://lab.spagir.com/en)
[![Engine](https://img.shields.io/badge/Core-SimCore%205.6%20%2B%20PHREEQC%20%2B%20UNIFAC-2B6CB0?style=flat-square)](https://lab.spagir.com/en/sandbox)
[![Languages](https://img.shields.io/badge/Languages-8%20(EN%2FRU%2FDE%2FES%2FFR%2FPT%2FZH%2FAR)-38A169?style=flat-square)](https://lab.spagir.com/en)

**English** | [Русский (README.ru.md)](./README.ru.md)

**SPAGIR Lab** ([https://lab.spagir.com/en](https://lab.spagir.com/en)) is a free browser-based chemistry platform and companion 3D desktop laboratory powered by the **SimCore 5.6** calculation engine, **PHREEQC**, **UNIFAC**, **RDKit**, and **SpagirRetro v5**.

This public repository serves as the open hub for the platform: model documentation, known limitations, ready-to-import SMILES molecule sets, custom retrosynthesis stock files, and a public issue tracker for chemists, students, and educators.

---

## Platform Modules

### 1. AI Retrosynthesis & Synthesis Route Planning (`SpagirRetro v5`)
- **Live tool:** [https://lab.spagir.com/en/retrosynthesis](https://lab.spagir.com/en/retrosynthesis)
- Multi-step A* AND-OR synthesis trees starting from commercial or custom reagent stocks (`.smi` / `.csv`).
- Round-trip verification (`SpagirNet v5.2`) and thermodynamic/engine verification (`SimCore`).
- Interactive 2D bond disconnection and protection controls, scaled Bill of Materials (BOM), Atom Economy, PMI, and export to `PDF`, `DOCX`, `CSV`, and `JSON`.

<p align="center">
  <img src="./assets/retrosynthesis.jpg" alt="SPAGIR Lab AI Retrosynthesis — Aspirin synthesis tree verified by SimCore" width="95%" />
</p>

### 2. 2D / 3D Molecular Constructor, Quantum Orbitals & Collisions
- **Live tool:** [https://lab.spagir.com/en/constructor](https://lab.spagir.com/en/constructor)
- 2D skeletal editor and instant SMILES/catalog import.
- 3D conformers (VSEPR & RDKit MMFF94), Extended Hückel / Gasteiger electronic structure, 3D HOMO/LUMO orbital isosurfaces, electrostatic potential (ESP) maps, and interactive 3D molecular collision dynamics.
- Open format export: `SDF`, `PDB`, `XYZ`, `CML`, `ORCA` input files, `GLB`, `OBJ`, `STL`, `PDF`, and `DOCX`.

<p align="center">
  <img src="./assets/constructor.jpg" alt="SPAGIR Lab 2D/3D Molecular Constructor — Paracetamol RDKit MMFF94" width="95%" />
</p>

### 3. Chemical Reactor (Equilibria, Phase Behavior & Kinetics)
- **Live tool:** [https://lab.spagir.com/en/sandbox](https://lab.spagir.com/en/sandbox) · [Reaction Examples Catalog (3,062)](https://lab.spagir.com/en/sandbox/reactions)
- Aqueous speciation, pH, and precipitation via **PHREEQC**.
- Non-ideal vapor-liquid equilibria and boiling via **UNIFAC**.
- Isothermal/adiabatic reaction kinetics, titration curves, temperature sweeps, alloy phase diagrams, and downloadable `PDF` / `DOCX` / `CSV` / `JSON` reports.
- Engine database: **42,693** simulation substances and **65,246** reactions.

<p align="center">
  <img src="./assets/reactor.png" alt="SPAGIR Lab Chemical Reactor — SimCore 5.6, PHREEQC, UNIFAC & AIMNet2" width="95%" />
</p>

### 4. Compound Reference, Periodic Table & Interactive Course
- **Compound Database (1.74M+ compounds):** [https://lab.spagir.com/en/substances](https://lab.spagir.com/en/substances) — search by name, formula, CAS, InChIKey, or SMILES with 3D structures, melting/boiling points, pKa, solubility, GHS hazards, and linked reactions.
- **Interactive Periodic Table (118 elements):** [https://lab.spagir.com/en/periodic-table](https://lab.spagir.com/en/periodic-table) — 3D atomic orbitals (`s`, `p`, `d`, `f`), electronic configurations, 3,399 IAEA nuclides, and emission spectra.
- **Interactive Chemistry Course:** [https://lab.spagir.com/en/learn](https://lab.spagir.com/en/learn) — **34 units and 171 lessons** spanning high-school and university chemistry with embedded live reactor experiments and 538 checked problems.

<p align="center">
  <img src="./assets/substances.png" alt="SPAGIR Lab Substances Reference — 1.7M+ compounds" width="49%" />
  <img src="./assets/periodic_table.png" alt="SPAGIR Lab Interactive Periodic Table — 118 elements & 3,399 IAEA nuclides" width="49%" />
</p>

---

## Included Open Files in This Repository

| Path | Description |
|---|---|
| [`examples/smiles/common_pharmaceuticals.smi`](./examples/smiles/common_pharmaceuticals.smi) | Curated SMILES list of classic pharmaceuticals & natural compounds ready to paste into the 2D/3D Constructor or AI Retrosynthesis |
| [`examples/smiles/retrosynthesis_starter_stock.csv`](./examples/smiles/retrosynthesis_starter_stock.csv) | Clean starter reagent stock (`.csv`) you can upload directly into `/retrosynthesis` custom stock mode |
| [`examples/smiles/teaching_organic_sets.smi`](./examples/smiles/teaching_organic_sets.smi) | Teaching set of functional groups, stereoisomers, and aromatic derivatives for university & high-school seminars |
| [`docs/MODELS_AND_LIMITATIONS.md`](./docs/MODELS_AND_LIMITATIONS.md) | Transparent overview of the thermodynamic, quantum, and AI models in SimCore 5.6 + current known limitations |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | How to report calculation discrepancies, request reactions/substances, or collaborate |

---

## For Educators, Universities & Researchers

We actively collaborate with chemistry teachers, university departments, online courses, and researchers on practical lab modules, curriculum adaptation, and dataset curation.

- **Partnership & Academic Inquiries:** [https://lab.spagir.com/en/partners](https://lab.spagir.com/en/partners)
- **Bug Reports & Chemical Accuracy Feedback:** Open an issue right here in [Issues](https://github.com/SPAGIR-Lab/spagir-lab/issues)
- **Direct Contact:** [Telegram @spagir_info](https://t.me/spagir_info)
