# MAR-40 Data Harmonization and Standardization

**Authors:** [Farnoosh Abbas Aghababazadeh](https://github.com/RibaA)

**Contact:** [bhklab.farnooshabbasaghababazadeh@gmail.com](mailto:bhklab.farnooshabbasaghababazadeh@gmail.com)

**Description:** Shared documentation and reproducible workflows for clinical and molecular cohort curation, standardization, harmonization, and quality control in MAR-40.

---

[![Pixi](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/prefix-dev/pixi/main/assets/badge/v0.json&style=flat-square)](https://github.com/prefix-dev/pixi)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json&style=flat-square)](https://github.com/astral-sh/ruff)
[![Built with Material for MkDocs](https://img.shields.io/badge/mkdocs--material-gray?logo=materialformkdocs&style=flat-square)](https://github.com/squidfunk/mkdocs-material)

![GitHub last commit](https://img.shields.io/github/last-commit/bhklab/mar40-data-harmonization?style=flat-square)
![GitHub issues](https://img.shields.io/github/issues/bhklab/mar40-data-harmonization?style=flat-square)
![GitHub pull requests](https://img.shields.io/github/issues-pr/bhklab/mar40-data-harmonization?style=flat-square)
![GitHub contributors](https://img.shields.io/github/contributors/bhklab/mar40-data-harmonization?style=flat-square)
![GitHub release](https://img.shields.io/github/v/release/bhklab/mar40-data-harmonization?style=flat-square)

---

MAR-40 brings together immuno-oncology cohorts from UHN, UCL, and McGill. This repository provides data standards, quality-control guidance, and local **Snakemake** workflows. **Pixi** manages the Python/workflow environment. Restricted patient-level data stay in approved institutional environments.

## What's available

| Component | Status |
| --- | --- |
| Clinical/molecular standards, data dictionary, SOP and QC guidance | Documented; broader cohort-level validation ongoing |
| Hwang clinical + RNA example (`workflow/icb_hwang/`) | Implemented and tested locally |
| Cohort visualization (`workflow/visualization/`) | Implemented with a synthetic example |
| Generalized multi-cohort molecular processing and cross-site analyses | In development; not demonstrated end to end here |

## Quick start

Install [Pixi](https://pixi.sh/latest/) and Git. From a terminal:

```bash
git clone https://github.com/bhklab/mar40-data-harmonization.git
cd mar40-data-harmonization
pixi install
pixi run snakemake --version
```

Preview a workflow before running it:

```bash
# Synthetic cohort visualization
pixi run snakemake --snakefile workflow/visualization/Snakefile --cores 1 --dry-run
pixi run snakemake --snakefile workflow/visualization/Snakefile --cores 1

# Hwang clinical + RNA example (see prerequisites and inputs in its guide)
pixi run snakemake --snakefile workflow/icb_hwang/Snakefile --cores 1 --dry-run
```

**R prerequisite:** The Hwang example needs a separately installed R/Bioconductor environment (locally tested with R 4.5.2). `pixi install` does not install these R packages. Check the [Hwang guide](icb_hwang_example.md) before running the full example.

## Documentation

| Guide | What you'll find |
| --- | --- |
| [Usage Guide](usage.md) | Setup, run commands, input/output checks and troubleshooting |
| [Data Curation SOP](data_curation_SOP.md) | Curation process and responsibilities |
| [Clinical Metadata Standardization](clinical_metadata_standardization.md) | Clinical field mapping and outcome conventions |
| [Molecular Data Standardization](molecular_data_standardization.md) | RNA/DNA data and feature annotation conventions |
| [Data Dictionary](data_dictionary.md) | Standardized fields and definitions |
| [Data Sources](data_sources.md) | Cohort provenance and access conditions |
| [Quality Control](quality_control.md) | QC checks and review criteria |
| [Hwang Example](icb_hwang_example.md) | Clinical/RNA workflow details |
| [Visualization Workflow](visualization_workflow.md) | Synthetic input and cohort figure outputs |
| [Development Notes](devnotes.md) | Technical decisions and remaining work |

## Repository layout

```text
mar40-data-harmonization/
├── config/                     # Workflow settings and registry template
├── workflow/
│   ├── icb_hwang/              # Clinical + RNA Snakemake example
│   └── visualization/          # Cohort visualization Snakemake workflow
├── metadata/                   # Approved mapping and inventory files
├── data/
│   ├── examples/               # Synthetic or authorized examples
│   ├── rawdata/                # Local source data (restricted data excluded from Git)
│   └── procdata/               # Local processed data (restricted data excluded from Git)
├── docs/                       # Documentation and usage guides
├── pixi.toml                   # Workflow environment and tasks
├── pixi.lock                   # Locked dependencies
└── ruff.toml                   # Python linting and formatting settings
```

## Data protection and reproducibility

Do not commit controlled/private patient-level data, identifiers, credentials or restricted outputs. Keep only approved metadata, code and synthetic/authorized examples in this repository. Preserve source versions, mappings, QC decisions and software versions for reproducible runs. The [Usage Guide](usage.md) explains how to reproduce the available examples.

## Related tools

[AnnotationGx](https://github.com/bhklab/AnnotationGx) and [ICB_Common](https://github.com/BHKLAB-DataProcessing/ICB_Common) are references for feature annotation and cohort-processing conventions; their presence here does not mean their functionality has been fully integrated.
