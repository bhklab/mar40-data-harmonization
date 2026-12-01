# MAR-40 Cohort Visualization with Snakemake

**Version:** 1.0  
**Scope:** Descriptive visualization and summary reports from harmonized MAR-40 sample-level clinical metadata.  

## Overview

This workflow uses **Snakemake**, **R**, and **Pixi** to generate cohort summaries and figures from **already harmonized** sample-level clinical metadata. It is independent of the [ICB_Hwang clinical + RNA example](icb_hwang_example.md).

It does not standardize source clinical data or RNA/DNA assays, and its descriptive reports do not establish clinical endpoint validity or analysis readiness.

## Files and directories

```text
config/
└── visualization.yaml                  # Dataset configuration
workflow/
└── visualization/
    ├── Snakefile                       # Entry point
    ├── rules.smk                       # Workflow rules and expected outputs
    └── clinical_visualization.R        # R visualization script
data/
└── examples/
    └── MAR40_synthetic_sample_level.csv # Test input
results/visualization/<dataset>/        # Locally generated outputs
logs/visualization/<dataset>.log         # Local execution log
```

The `results/` and `logs/` paths are generated locally; they are not required to exist in a fresh repository checkout.

## Input and configuration

The input is a comma-delimited **sample-level CSV** with three required columns:

- `cohort`
- `patientid`
- `sampleid`

Other clinical variables (such as cancer type, treatment, RECIST, response, OS/PFS, sampling timing and assay availability) are optional and may be missing. Follow the [Data Dictionary](data_dictionary.md) for their definitions. A missing value must not be interpreted as `No` or `0`.

Configure a dataset in `config/visualization.yaml`:

```yaml
datasets:
  example:
    input: data/examples/MAR40_synthetic_sample_level.csv
```

For a new approved dataset, add another entry under `datasets:`. Set its input path to a **site-local, approved location**; do not commit private paths or datasets. The execution rule determines the R executable. If it supports an `rscript` setting, configure that value for your local installation; otherwise ensure `Rscript` is available in the execution environment.

## Run the workflow

From the repository root in Git Bash:

```bash
# Preview the jobs
pixi run snakemake --snakefile workflow/visualization/Snakefile --cores 1 --dry-run

# Run the workflow
pixi run snakemake --snakefile workflow/visualization/Snakefile --cores 1 --printshellcmds
```

Pixi provides the declared Snakemake environment. The selected R installation must also have the packages used by `clinical_visualization.R` (including, as applicable, `ggplot2`, `dplyr`, `tidyr`, and `ComplexHeatmap`). The R script receives the input CSV path and output directory from the Snakemake rule.

If Snakemake reports **“Nothing to be done”**, the declared outputs are already up to date; the R script was not executed again.

## Expected outputs

For the configured dataset `example`, files are written under `results/visualization/example/`, with a log at `logs/visualization/example.log`.

| Figure | Filename |
| --- | --- |
| Cancer distribution | `01_cancer_donut.png` |
| Treatment distribution | `02_treatment_donut.png` |
| Clinical variable availability | `03_clinical_availability_heatmap.png` and `.pdf` |
| Sex by cohort | `04_sex_by_cohort.png` |
| Sampling timing by cohort | `05_sampling_timing_by_cohort.png` |
| RECIST by cohort | `06_recist_by_cohort.png` |

The workflow also produces cohort summaries, missingness/availability tables, selected conflict and assay-label reports, supporting figure counts, observed follow-up summaries, and `run_manifest.txt`. The authoritative output list is defined in `workflow/visualization/rules.smk`.

## Validation and limitations

The workflow has passed a Snakemake dry-run using the synthetic input. A later invocation reported that existing outputs were up to date. **This does not demonstrate a fresh R execution after the workflow was reorganized**, or full scientific validation of clinical measures.

Before using a new dataset or changing the workflow:

1. Check the three required identifiers and standardized variable meanings.
2. Confirm input paths, the R executable, and required packages.
3. Verify that the R script's output files match the outputs declared in `rules.smk`.
4. Review summary counts, missingness, flagged conflicts, and execution logs.
5. Record the input version, configuration, Git commit, environment, and local output location.

For source-level data checks and harmonization rules, see the [Data Curation SOP](data_curation_SOP.md) and [Quality Control Guide](quality_control.md).

## Local data and shared workflows

All clinical and molecular datasets, as well as data-derived figures, reports, and other site-specific outputs, **remain within each participating centre's approved environment**. No datasets or site-specific outputs are transferred between centres. Only the reproducible pipeline, documentation, generic configurations, and synthetic testing examples are shared.
