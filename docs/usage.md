# MAR-40 Usage Guide

**Version:** 1.1  
**Scope:** MAR-40 collaborators at UHN, UCL, and McGill; local clinical/molecular data preparation and cohort visualization.

## 1. Purpose and workflow status

This guide explains how to install the workflow environment, run available examples, check inputs and outputs, and document reproducible results. Scientific definitions and release criteria are described in the [Data Curation SOP](data_curation_SOP.md), [Data Dictionary](data_dictionary.md), [Clinical Metadata Standardization](clinical_metadata_standardization.md), [Molecular Data Standardization](molecular_data_standardization.md), and [Quality Control](quality_control.md) guides.

| Workflow | Status | Purpose |
| --- | --- | --- |
| [Cohort visualization](visualization_workflow.md) | **Implemented** | Summarize harmonized sample-level clinical metadata using the included synthetic example |
| [Hwang clinical + RNA](icb_hwang_example.md) | **Implemented; locally tested** | Process one public cohort's clinical and expression data and construct an expression-based MultiAssayExperiment (MAE) |
| General clinical metadata standardization | **In progress** | Extend source-to-target harmonization and QC across cohorts |
| General RNA/DNA standardization | **In progress** | Extend molecular preprocessing, annotation, linkage, and QC across cohorts; no general-purpose runnable example yet |

## 2. Prerequisites and installation

Install **Git** and [**Pixi**](https://pixi.sh/latest/). Work from the repository root:

```bash
git clone https://github.com/bhklab/mar40-data-harmonization.git
cd mar40-data-harmonization
pixi install
pixi run snakemake --version
```

Pixi manages the declared Python/Snakemake environment. **R and the required R/Bioconductor packages for the Hwang example must be installed separately** (locally tested with R 4.5.2). Follow the [Hwang Example Guide](icb_hwang_example.md) to check the required R packages and source inputs. Use only source files and storage locations approved for your institution.

## 3. Repository paths and inputs

The following are **tracked files/directories** from the repository; locally generated outputs and restricted inputs are not assumed to be tracked.

```text
mar40-data-harmonization/
├── config/
│   ├── icb_hwang.yaml                  # Hwang workflow configuration
│   ├── visualization.yaml              # Visualization configuration
│   └── cohort_registry_template.csv    # Cohort registry template
├── workflow/
│   ├── icb_hwang/                     # Hwang Snakefile, rules, R scripts
│   └── visualization/                 # Visualization Snakefile, rules, R script
├── metadata/
│   ├── clinical_variable_mapping.tsv  # Source-to-target mapping records
│   └── cohort_inventory.tsv           # Cohort inventory metadata
├── data/
│   ├── examples/                      # Synthetic/authorized example data
│   ├── rawdata/                       # Local source-data area (README tracked)
│   └── procdata/                      # Local processed-data area (README tracked)
├── docs/                              # Documentation
├── pixi.toml                          # Environment and workflow tasks
├── pixi.lock                          # Resolved dependency versions
└── ruff.toml                          # Python quality configuration
```

The included synthetic input is `data/examples/MAR40_synthetic_sample_level.csv`. Configure **actual input and output paths** in `config/visualization.yaml` or `config/icb_hwang.yaml` as appropriate; do not assume a generated `results/` or `logs/` directory has already been committed.

### 3.1 Input requirements

| Input | Minimum checks |
| --- | --- |
| **Clinical** | Record source identifiers and mappings; preserve original values; distinguish missing data from negative findings; document response definitions, survival time units, time origins, and event/censoring codes |
| **RNA** | Record assay/platform, counts/TPM/other scale, normalization or transformation, gene identifiers, annotation release, and sample IDs |
| **DNA (where available)** | Record assay, genome build, variant/segment representation, annotation and filtering, and sample IDs; do not assume both SNVs and CNAs are available |
| **Clinical–assay linkage** | Verify patient-to-sample mapping and duplicates; allow repeated patients and different assays per sample but flag unresolved matches |

For the **visualization** workflow, the input must already be harmonized and contain `cohort`, `patientid`, and `sampleid`; other clinical fields may be missing. Treat `(cohort, patientid)` as the patient key within a cohort unless a cross-cohort linkage is verified.

For gene annotation, preserve the documented source release. GENCODE v19 may apply to particular published/processed inputs and v40 to standardized reprocessing; do **not** infer an annotation version from the publication date alone. See the [Molecular Data Standardization](molecular_data_standardization.md) guide.

## 4. Run the implemented examples

### 4.1 Cohort visualization

The visualization workflow **does not** harmonize raw clinical data or preprocess RNA/DNA assays. Check `config/visualization.yaml` for the chosen input and output locations, then run:

```bash
pixi run snakemake --snakefile workflow/visualization/Snakefile --cores 1 --dry-run
pixi run snakemake --snakefile workflow/visualization/Snakefile --cores 1
```

Review the output directory configured for the workflow. Expected figures include cancer/treatment distributions, clinical availability, sex, sample timing, and RECIST plots; supporting CSV summaries, missingness/conflict reports, and a run manifest may also be produced. See the [Visualization Workflow Guide](visualization_workflow.md) for the declared output filenames and their meanings.

### 4.2 Hwang clinical + RNA

Use the [Hwang Example Guide](icb_hwang_example.md) to prepare authorized public source files, verify `config/icb_hwang.yaml`, and install the specified R packages. Then run:

```bash
pixi run snakemake --snakefile workflow/icb_hwang/Snakefile --cores 1 --dry-run
pixi run snakemake --snakefile workflow/icb_hwang/Snakefile --cores 1
```

Inspect generated clinical/RNA objects, mappings and workflow logs as documented in the Hwang guide. One previous local test matched **21 clinical/RNA records** and generated an expression-based MAE containing **381 annotated genes**. Reproducibility depends on using the documented input, code, annotation and software versions.

## 5. General clinical/RNA/DNA processing: in progress

Generalized cohort pipelines are **not yet runnable from a single shared command**. The intended processing sequence is:

1. **Register sources:** cohort, version, provenance, data access, assay availability and permitted locations.
2. **Harmonize clinical metadata:** documented mappings and coding, units, outcomes and missingness.
3. **Prepare RNA/DNA:** validate identifiers, measurement scales, annotations and assay-specific QC, only for available modalities.
4. **Validate links and integrate:** patient-to-sample and assay mapping; create harmonized tables or an MAE where supported.
5. **Run QC and record provenance:** retain mapping exceptions, QC decisions, input/configuration versions and execution logs.

**Planned example configurations (not tracked/runnable yet):** Clinical + RNA and Clinical + RNA + DNA. Future input datasets, configuration schema and output contracts will be documented after implementation and testing. Do not use hypothetical example paths with the existing `Snakefile` files.

Proposed per-cohort outputs may include harmonized clinical/assay tables, validated sample mappings, optional MAE, mapping/QC reports, and a run manifest. These are **planned deliverables**, not claims that such files currently exist for every cohort.

## 6. QC, reproducibility and sharing

Before accepting a result, check identifier uniqueness and linkage, missingness, category mappings, assay annotations, unresolved discrepancies, and applicable QC thresholds. A dataset being available does not mean it is analysis-ready; uncertain mappings should be flagged rather than guessed. Follow the [QC guide](quality_control.md) for release decisions.

For each execution, retain or reference the **source and version, approved input location, configuration, Git commit, Pixi lockfile, R package versions (if applicable), annotation resources, logs, QC decisions, and output path**.

**Restricted data:** Keep private/controlled patient-level data and restricted outputs within approved institutional environments. Do not commit them, secrets, or sensitive local paths to the public repository. Share only approved code, metadata, synthetic examples, and permitted results.

## 7. Troubleshooting

| Issue | What to check |
| --- | --- |
| `pixi` or `snakemake` not found | Install Pixi, run `pixi install`, then `pixi run snakemake --version` |
| Workflow/input file not found | Run from repository root; check the relevant `config/*.yaml` and approved source paths |
| R/Bioconductor error | Check the Hwang prerequisites, R package versions, and execution log |
| Snakemake reports “nothing to be done” | Declared outputs may already be up to date; inspect them or rerun a dry-run |
| Unexpected values or duplicate IDs | Review source mapping, clinical definitions and QC reports; do not silently overwrite |
| RNA/DNA mismatch | Verify assay availability, feature annotations, sample mapping and genome build |
| Restricted input cannot be shared | Execute in approved local infrastructure; share only authorized outputs |

## Document history

| Version | Date | Summary |
| --- | --- | --- |
| 1.0 | November 20, 2026 | Initial guide and proposed general molecular examples |
