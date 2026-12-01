# Example 1 - ICB_Hwang (Clinical + RNA)

**Version:** 1.0  
**Scope:** Local clinical and targeted RNA processing example for MAR-40  

## Overview

This example processes clinical metadata and targeted RNA expression from the [Hwang cohort (GSE136961)](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE136961) and creates an expression-only `MultiAssayExperiment` (MAE). The expression data come from the **Oncomine Immune Response Research Assay**, not whole-transcriptome RNA-seq. No DNA assay is generated.

The workflow adapts scripts from [RibaA/ICB_Hwang](https://github.com/RibaA/ICB_Hwang) and uses Snakemake to run five R processing steps. It has been tested locally, but full automated and scientific QC is not yet implemented.

## Files and local inputs

The following files are tracked in the MAR-40 repository:

```text
config/
└── icb_hwang.yaml
workflow/
└── icb_hwang/
    ├── Snakefile
    ├── rules.smk
    └── scripts/
        ├── format_downloaded_data.R
        ├── Format_CLIN.R
        ├── Format_cased_sequenced.R
        ├── Format_EXPR.R
        └── create_MAE.R
data/
└── examples/
    └── icb_hwang/
        └── README.md
```

Before running, prepare the following **local, untracked** inputs under `data/examples/icb_hwang/`:

| Folder | Required file | Purpose |
| --- | --- | --- |
| `download/` | `GSE136961_series_matrix.txt.gz` | GEO clinical/sample metadata |
| `download/` | `GSE136961_TPM.tsv.gz` | Targeted RNA expression (TPM) |
| `annot/` | `curation_tissue.csv` | Tissue harmonization |
| `annot/` | `Gencode.v19.annotation.RData` | Gene annotations (`features_gene`) |

The workflow **does not download these inputs automatically**. See [`Hwang example README`](https://github.com/bhklab/mar40-data-harmonization/blob/main/data/examples/icb_hwang/README.md) for local input preparation. The `download/`, `annot/`, and generated `curation/` folders are created locally as needed, rather than being distributed as tracked data directories.

## Processing steps

| Step | Script | Main local output in `data/examples/icb_hwang/curation/` |
| --- | --- | --- |
| 1. Prepare GEO data | `format_downloaded_data.R` | `CLIN.txt`, `EXP_TPM.tsv` |
| 2. Harmonize clinical fields | `Format_CLIN.R` | `CLIN.csv` |
| 3. Record assay availability | `Format_cased_sequenced.R` | `cased_sequenced.csv` |
| 4. Harmonize RNA expression | `Format_EXPR.R` | `EXPR.csv` |
| 5. Construct MAE | `create_MAE.R` | `ICB_Hwang.rds` |

Clinical and expression records are matched using GEO sample identifiers (`GSM...`). RNA processing resolves duplicate gene symbols by retaining the row with the highest summed TPM, then applies `log2(TPM + 1)`. GENCODE v19 annotations are used when building the ranged expression assay; unmatched genes remain in `EXPR.csv` but are excluded from the annotated MAE.

The clinical script retains legacy ICB fields, converts survival times from days to months, and calls shared functions from [ICB_Common](https://github.com/BHKLAB-DataProcessing/ICB_Common). In particular, `Get_Response()` may derive binary R/NR classifications from PFS information. These derived values are **not automatically equivalent** to the source study's response endpoint and should be reviewed before cross-cohort analysis. Treatment agents reported at study level should not be interpreted as patient-specific combinations.

## Software and configuration

- **Pixi and Snakemake:** Workflow environment and execution.
- **R/Bioconductor:** Scientific processing and MAE construction. The successful local run used **R 4.5.2 on Windows** with `GEOquery`, `Biobase`, `data.table`, `stringr`, `tibble`, `SummarizedExperiment`, `MultiAssayExperiment`, `GenomicRanges`, and `S4Vectors`.
- **R executable:** Set the local `Rscript` path in `config/icb_hwang.yaml`. Pixi does **not** automatically install the required R/Bioconductor packages in the current setup.
- **ICB_Common:** `Format_CLIN.R` currently sources remote functions at runtime. Internet access is therefore required, and the remote commit is **not yet pinned**; this is a reproducibility limitation to address.

## Run the workflow

From the repository root, after preparing the inputs and checking `config/icb_hwang.yaml`:

```bash
pixi install

# Preview planned jobs
pixi run snakemake --snakefile workflow/icb_hwang/Snakefile --cores 1 --dry-run

# Run locally
pixi run snakemake --snakefile workflow/icb_hwang/Snakefile --cores 1 --printshellcmds
```

These commands use Git Bash syntax and also work as single-line commands in PowerShell. The final object is written to:

```text
data/examples/icb_hwang/curation/ICB_Hwang.rds
```

## Observed local results

| Check | Observed result |
| --- | ---: |
| Clinical records / RNA samples | 21 / 21 |
| Original expression features | 393 |
| Genes after symbol harmonization | 390 |
| GENCODE v19 annotated genes | 381 |
| Unmatched genes | 9 |
| MAE sample mappings | 21 |

These values document **one successful local execution**, not an acceptance threshold for different source versions or proof of full clinical QC. To inspect the result in R:

```r
library(MultiAssayExperiment)
mae <- readRDS("data/examples/icb_hwang/curation/ICB_Hwang.rds")
dim(mae[["expr"]])
nrow(colData(mae))
sampleMap(mae)
```

## QC, compatibility, and data retention

Manual checks confirmed clinical/RNA sample integration in the locally generated MAE. Planned automated QC includes identifier and sample-link checks, clinical missingness and endpoint review, gene annotation summaries, input checksums, pinned external code, and cross-platform testing. See the [QC Framework](quality_control.md) for the general validation rules.

This example retains some **legacy ICB field conventions**, including GSM-based identifiers and RNA availability fields. Before combining its output with other MAR-40 cohorts, use a documented mapping to the [MAR-40 Data Dictionary](data_dictionary.md) rather than assuming those fields already match the shared schema.

**All downloaded data, annotations, harmonized tables, MAE objects, logs, and site-specific QC outputs remain at the originating centre.** Across centres, share only version-controlled workflows, documentation, generic configurations, and approved synthetic examples. This repository does not contain the data needed to run the example without local input preparation.
