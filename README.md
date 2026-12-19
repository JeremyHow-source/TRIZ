# 🧠 TRIZ — SiliconResolve Systematic Innovation Hub

[![Live Portal](https://img.shields.io/badge/Live%20Portal-SiliconResolve%20Hub-10b981?style=for-the-badge&logo=githubpages&logoColor=white)](https://jeremyhow-source.github.io/TRIZ/)
[![Contradiction Solver](https://img.shields.io/badge/Launch-Contradiction%20Solver-0ea5e9?style=for-the-badge)](https://jeremyhow-source.github.io/TRIZ/triz-contradiction-solver/)
[![MoreInspiration Explorer](https://img.shields.io/badge/Explore-4%2C961%20Innovations-8b5cf6?style=for-the-badge)](https://jeremyhow-source.github.io/TRIZ/moreinspiration-explorer/)
[![Mindset Decoder](https://img.shields.io/badge/Open-Customer%20Mindset%20Decoder-f59e0b?style=for-the-badge)](https://jeremyhow-source.github.io/TRIZ/customer-mindset-decoder/)

A complete collection of **TRIZ (Theory of Inventive Problem Solving)** interactive web applications, scientific effects databases, Excel engineering tools, reference guides, case studies, and curated literature.

---

## 🌐 Live Deployed Webpages

All static web tools in this repository are hosted live on **GitHub Pages** — no installation required:

| Webpage | Live Link | What It Does |
|---------|-----------|--------------|
| **SiliconResolve Unified TRIZ Hub** | **[Launch Main Hub →](https://jeremyhow-source.github.io/TRIZ/)** | Central portal with 5 switchable themes (*Matrix Green, Nebula Purple, Solar Amber, Arctic Blue, Noir Rose*), quick launcher for all TRIZ apps, built-in Customer Mindset drawer, and clickable **Systemic Innovation E-Zine** archive (Issues 281–293). |
| **Semiconductor FA/FI TRIZ Contradiction Solver & Effects DB** | **[Launch Contradiction Solver →](https://jeremyhow-source.github.io/TRIZ/triz-contradiction-solver/)** | Full **1,521-cell canonical Altshuller 39×39 Contradiction Matrix**, interactive **Physical Contradiction & Separation Principles** calculator, trilingual EN/ZH interface with **Hanyu Pinyin** annotations, semiconductor FA/FI hardware presets, and a **26.5 MB Scientific & Practical Effects Databank** browser. |
| **TRIZ Innovation Explorer (MoreInspiration)** | **[Launch Innovation Explorer →](https://jeremyhow-source.github.io/TRIZ/moreinspiration-explorer/)** | Offline-capable faceted search across **4,961 real-world innovations** parsed from MoreInspiration.com. Filter by **45 Industries**, **60+ Properties**, and **150+ Functions** with full-text search, grid/list views, and detail modals. |
| **Customer Mindset & Intrinsic Values Decoder** | **[Launch Mindset Decoder →](https://jeremyhow-source.github.io/TRIZ/customer-mindset-decoder/)** | Interactive customer archetype & intrinsic value-driver sliders, live radar charts, **Generational Turning Shift** presets, messaging trigger generators, and TRIZ value-positioning strategies. |
| **TRIZ Mega-Navigator (Lightweight Solver)** | **[Open Quick Solver →](https://jeremyhow-source.github.io/TRIZ/ai_studio_code.html)** | Fast, zero-dependency single-file lookup mapping **Technical & Physical Contradictions → 40 Inventive Principles → 76 Standard Solutions**. |

---

## 📰 Systemic Innovation E-Zine Archive

Monthly TRIZ & systematic innovation publications (**Issue 281, August 2025** through **Issue 293, August 2026**) are available to read directly from the **[SiliconResolve Hub →](https://jeremyhow-source.github.io/TRIZ/)** or in [`Systemic innovation/`](Systemic%20innovation/).

---

## 💻 Local & Mobile Source Applications

These apps run locally or compile to native mobile packages rather than static GitHub Pages:

- **Contradiction Solver Source & Mobile App ([`triz-contradiction-mapper/`](triz-contradiction-mapper/))** — React + TypeScript + Vite + Capacitor (Android & iOS) source behind the deployed [`triz-contradiction-solver/`](https://jeremyhow-source.github.io/TRIZ/triz-contradiction-solver/) build. See [`publishing_guide.md`](publishing_guide.md) for Google Play & Apple App Store build steps.
- **Team Member Evaluation Web App ([`team-eval-app/`](team-eval-app/))** — Local Python Flask app with questionnaires, competency matrices, heatmaps, radar charts, and SQLite persistence (`pip install -r team-eval-app/requirements.txt` then `python team-eval-app/run.py` → `http://localhost:5000`).

---

## 📘 Reference Guides, Workbooks & Databases

### Markdown Reference Guides
- **[40 Inventive Principles Guide](triz_40_inventive_principles_guide.md)** — Structured reference of Altshuller's 40 Inventive Principles
- **[76 Standard Solutions](76_Standard_Solutions.md)** — Su-Field modeling and all 5 classes of TRIZ Standard Solutions
- **[Mobile Publishing Guide](publishing_guide.md)** — Android & iOS Capacitor packaging workflow

### Interactive Excel Engineering Workbooks
- [`TRIZ_Navigator_v7.1_Trilingual_MassCustomization.xlsm`](TRIZ_Navigator_v7.1_Trilingual_MassCustomization.xlsm) — Trilingual TRIZ Navigator macro workbook
- [`triz_interactive_contradiction_matrix_2016.xlsx`](triz_interactive_contradiction_matrix_2016.xlsx) — Interactive TRIZ Contradiction Matrix spreadsheet
- [`Online_Innovation_Database_Trilingual.xlsx`](Online_Innovation_Database_Trilingual.xlsx) — Trilingual innovation examples database
- [`FMEA_Template_7Step.xlsx`](FMEA_Template_7Step.xlsx) — 7-Step FMEA engineering worksheet
- [`Team_Member_Evaluation_v2.xlsm`](Team_Member_Evaluation_v2.xlsm) — Macro-enabled team evaluation workbook

### Structured JSON Databases & Literature Library
- **JSON Databases:** `triz_effects_databases.json`, `function_query_db.json`, `parameter_query_db.json`, `transform_query_db.json`
- **Curated PDFs:** Textbooks and papers covering Altshuller's TRIZ philosophy, *ABC-TRIZ*, *Modern TRIZ*, *TRIZ for Engineers*, *Oxford TRIZ Contradictions Matrix*, *ARIZ-71*, *76 → 111 Standard Solutions*, *Trimming & Convolution*, BAE & Sanofi industrial case studies, and organizational motivation studies.

---

## 📂 Repository Structure

```text
├── index.html                                # Deployed SiliconResolve Unified TRIZ Hub (GitHub Pages root)
├── triz-contradiction-solver/                # Deployed production build: 39×39 Matrix + Effects DB PWA
├── moreinspiration-explorer/                 # Deployed production app: 4,961 real-world innovations explorer
├── customer-mindset-decoder/                 # Deployed production app: Customer Mindset & Intrinsic Values Decoder
├── ai_studio_code.html                       # Deployed standalone lightweight TRIZ Mega-Navigator
├── Systemic innovation/                      # Systemic Innovation E-Zine archive (Issues 281–293, PDFs)
├── triz-contradiction-mapper/                # Source code (React/Vite/Capacitor Android & iOS) for Contradiction Solver
├── team-eval-app/                            # Local Python Flask app for Team Member Evaluation
├── triz_40_inventive_principles_guide.md     # 40 Inventive Principles markdown guide
├── 76_Standard_Solutions.md                  # 76 Standard Solutions markdown guide
├── publishing_guide.md                       # Play Store & App Store build guide
├── *.xlsx / *.xlsm                           # TRIZ Navigator, Contradiction Matrix, Innovation DB, FMEA & Team Eval workbooks
├── *.json                                    # Scientific Effects, Function, Parameter & Transform query databases
└── *.pdf                                     # TRIZ literature, matrices, handbooks & case studies
```

---

## 🔗 Companion Deployed Portals

Explore related live technical workbenches hosted by Jeremy:

- **[🔬 Semiconductor Reading Notes & Interactive Labs →](https://jeremyhow-source.github.io/Semiconductors/)** *(3D Wafer Fab, 3D CMP Polisher, Real-Time CMP Defect Simulator, SEM/FIB Video Lab & EDS Notes)*
- **[⚡ Electronics Applied Engineering Workbench →](https://jeremyhow-source.github.io/Electronics/)** *(Interactive calculators, simulations & engineering standards)*
- **[🌏 Work With China Newsletter Archive →](https://jeremyhow-source.github.io/work-with-china/)**
