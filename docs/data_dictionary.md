# MAR-40 Data Dictionary and Harmonization Guide

**Version:** 1.0  
**Scope:** Clinical, sample, treatment, outcome, and molecular metadata curated by participating MAR-40 centres

## 1. Purpose and conventions

This guide defines common MAR-40 variable names and basic harmonization rules. It focuses on key immuno-oncology variables rather than converting entire source datasets into another data model. Detailed procedures are provided in the [Data Curation SOP](data_curation_SOP.md), [Clinical Metadata Standardization](clinical_metadata_standardization.md), and [Molecular Data Standardization](molecular_data_standardization.md) guides.

- **Keep the source meaning:** Record original names, definitions, units, coding, and any transformations. Do not infer values that are not supported by the source.
- **Distinguish record levels:** One patient may have multiple samples, treatment episodes, response assessments, and molecular assays. Use `(cohort, patientid)` for patient-level identification and `(cohort, sampleid)` for samples, unless a verified linkage requires otherwise.
- **Handle missing values consistently:** Use `NA` for unavailable or unresolved values. `No` and `0` are valid negatives only when verified from the source.
- **Keep data local:** Clinical and molecular datasets, mappings that expose source-level information, QC results, and site-specific outputs remain within each centre's approved environment. Only reproducible pipelines, documentation, generic configurations, and synthetic examples are shared between centres.

**Field availability:** Identifiers are required for the records they link. Other fields are populated when supported by each source; missing optional data do not automatically make a cohort ineligible.

## 2. Core clinical and sample variables

Use the following names in harmonized outputs. Preserve identifiers as text to avoid losing leading zeros.

| Variable | Meaning / accepted values | Key notes |
| --- | --- | --- |
| `cohort` | Stable cohort name or ID | Match the cohort registry; unique across sources |
| `patientid` | Pseudonymous patient ID | Unique within `cohort`; do not use direct identifiers |
| `sampleid` | Sample ID | Retain the link to `patientid`; multiple samples per patient are allowed |
| `tissueid` | Specimen or tissue ID, if available | Distinguish tissue/specimen from assay sample |
| `treatmentid` | Treatment episode ID, if available | Important when a patient has multiple regimens |
| `age` | Age in years | Preserve source age reference (e.g., diagnosis or treatment start) |
| `sex` | `F`, `M`, another source-supported value, or `NA` | Do not guess unsupported categories |
| `cancer_type` | Broad cancer type; OncoTree Level 1 | Record source term and OncoTree version |
| `cancer_subtype` | OncoTree Level 2, where supported | Leave missing if subtype is unclear |
| `histo` | Source-reported histology | Preserve original description |
| `stage` | Source-reported or verified standardized stage | Record staging system and assessment context |
| `treatment` | MAR-40 treatment category (Section 3) | Keep original regimen and drug components separately |
| `target` | Drug target(s), e.g., `PD-1`, `PD-L1`, `CTLA-4` | Do not confuse individual targets with treatment categories |
| `regimen` | Source regimen / drug names | Preserve combination components |
| `sample_timing` | `Pre`, `On`, `Post`, or `NA` | State which treatment episode defines timing |
| `sample_type` | Specimen material, e.g., tumour tissue, plasma, PBMC | Use only when source-supported |
| `sample_source` | `Primary`, `Metastatic`, other supported value, or `NA` | Separate from anatomical site and sampling time |
| `recist` | `CR`, `PR`, `SD`, `PD`, `NE`, or `NA` | Keep assessment criteria/version and timepoint; do not relabel other scales as RECIST |
| `response` | `R`, `NR`, or `NA` | Apply a documented binary-response rule (Section 3) |
| `survival_time_os` | Overall survival duration in months | Verify source units and time origin |
| `event_occurred_os` | `1` = event, `0` = censored, or `NA` | Confirm source coding before conversion |
| `survival_time_pfs` | Progression-free survival duration in months | Verify source endpoint and time origin |
| `event_occurred_pfs` | `1` = event, `0` = censored, or `NA` | Confirm source coding before conversion |
| `survival_unit` | Source / harmonized time unit | Harmonized survival durations use months; retain conversion rule |

Values not supplied by a cohort may remain missing. Longitudinal measurements should not be collapsed to a single patient record unless the selection rule is documented.

## 3. Treatment, response, and survival rules

### Treatment categories

Use the same MAR-40 category labels across documentation and workflows:

| Category | Meaning |
| --- | --- |
| `PD-1/PD-L1` | PD-1- or PD-L1-directed treatment category |
| `CTLA4` | CTLA-4-directed treatment category |
| `IO+combo` | Immunotherapy combination (record specific components) |
| `IO+chemo` | Immunotherapy plus chemotherapy |
| `IO+targeted` | Immunotherapy plus targeted therapy |

Preserve source regimen, drug names, and individual drug targets. If a combination fits more than one category, use an agreed, documented precedence or multi-label rule; do not assign categories based on drug-name text matching alone. Do not assume these categories cover every source regimen.

### Binary response (`response`)

Keep `recist` and `response` separate. For R/NR, use the [`Get_Response()`](https://github.com/BHKLAB-DataProcessing/ICB_Common/blob/9d3297b69d182e459a25596971670020473a63a5/code/Get_Response.R) as the reference rule: CR/PR → `R`; PD → `NR`; SD is assessed using six-month PFS criteria. When RECIST is missing, use available source response information, then PFS as specified by the function; otherwise leave `NA`. **Verify PFS time units, event coding, and the function's exact version before applying it.** This binary classification is not identical to RECIST objective response.

### Survival

Use months for standardized OS/PFS durations. Verify original units, start time, event definition, and censoring convention. An outcome is analysis-ready only when its time/event pair and endpoint definition are valid; merely having a nonmissing field is not sufficient.

## 4. Molecular and assay metadata

The following fields describe assay availability and processing. Detailed processing parameters belong in a **site-local assay manifest**, not necessarily in every clinical metadata table.

| Variable | Meaning / accepted values | Key notes |
| --- | --- | --- |
| `rna` | RNA availability: `Yes`, `No`, or `NA` | `No` requires verified absence; do not infer from missing files |
| `rna_info` | RNA assay type and source processing summary | Distinguish RNA-seq, microarray, and expression scales |
| `dna` | DNA availability: `Yes`, `No`, or `NA` | Do not assume SNV and CNA are both available |
| `dna_info` | DNA assay type and source processing summary | Specify WES, WGS, panel, SNV, CNA, etc. as applicable |

For each assay, retain as applicable: assay/sample ID, measurement type (e.g., counts, TPM, variant calls), normalization or filtering, reference genome, gene annotation release, identifier type, software/pipeline version, and QC status. Keep these details in local provenance records or a separate assay manifest instead of adding many optional columns to a flat cohort table.

**Annotation strategy:** Preserve source-declared references and releases. For applicable historical processed data, GENCODE v19 may be a reference; do not assign it when the source annotation is unknown. For approved GRCh38-based raw-data reprocessing, GENCODE v40 may be used. Record any gene-ID or genome-build conversion and unmapped features. See [Molecular Data Standardization](molecular_data_standardization.md).

A `SummarizedExperiment` or `MultiAssayExperiment` may be produced where supported. Validate assay dimensions and clinical sample mapping; do not create assays for unavailable modalities.

## 5. Source mapping and QC

Map source values only where definitions are compatible. Record decisions in an approved **site-local mapping log**.

| Mapping status | Meaning |
| --- | --- |
| `Direct` | Equivalent meaning; only a verified rename/copy is needed |
| `Conditional` | Requires verified recoding, unit conversion, or other transformation |
| `Needs review` | Source meaning or compatibility remains uncertain |
| `Unmapped` | No defensible MAR-40 equivalent |

At minimum, the log should identify the cohort, source field, MAR-40 target field, transformation or rule, status, and evidence/decision. Add reviewer, date, and source coding details when needed. Keep source-level mapping values local.

For each curated cohort, check identifier uniqueness and linkage, supported categories, missingness, endpoint consistency, assay annotations, and outstanding mapping issues. Refer to [Quality Control](quality_control.md) for the full review procedure. A populated variable does not necessarily mean the variable is comparable across cohorts.

## 6. Repository compatibility and maintenance

The current synthetic visualization example uses a flat sample-level CSV, including fields such as `cohort`, `patientid`, `sampleid`, clinical descriptors, outcomes, and RNA/DNA availability. A flat export is suitable for descriptive summaries when sample/patient relationships and any aggregation rules are documented; it does not replace source-level longitudinal data.

Use `access_type` as the preferred name for access classification (`Public`, `Controlled access`, `Private`); if a source or existing visualization uses `access type`, document that alias in its mapping rather than silently changing script inputs. Keep source identifiers and access information in approved local records as applicable.

Updates to shared variable names, treatment categories, response rules, reference annotations, or QC definitions should be reviewed with participating sites and documented in Git. **Only the pipeline and non-sensitive supporting materials are shared; data and site-specific results remain local.**

## Document history

| Version | Date | Description |
| --- | --- | --- |
| 1.0 | 2026-11-20 | MAR-40 data dictionary and harmonization conventions. |
