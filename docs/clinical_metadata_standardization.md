# MAR-40 Clinical Metadata Standardization

**Version:** 1.0  
**Scope:** Clinical metadata curation, standardization, harmonization, and validation across MAR-40 immunotherapy cohorts.

## Overview

This document describes the clinical metadata standardization framework for MAR-40. The framework draws on selected oncology data elements and definitions from mCODE and ICGC-ARGO, adapted to the available source data and research objectives. It does not imply full compliance with either standard.

Each participating centre applies shared definitions and reproducible workflows within its approved computing environment. Clinical records and site-specific outputs remain local; only pipelines, documentation, generic configurations, and synthetic examples are shared between centres.

Preserve source variable names, original definitions, transformation rules, and mapping decisions to support reproducibility and FAIR-aligned data management. See the [Data Dictionary](data_dictionary.md) for the current target fields and the [Data Curation SOP](data_curation_SOP.md) for the overall procedure.

## Core Clinical Metadata

| Domain | Core information | Validation considerations |
| --- | --- | --- |
| Patient and sample | `cohort`, `patientid`, `sampleid`, specimen relationships | Distinguish patient-, specimen-, sample-, and assay-level records |
| Disease | Cancer type, histology, stage, metastatic status | Document classification standards; do not infer missing values |
| Therapy | Treatment agents, drug targets, combinations, treatment line, exposure dates | Keep individual drug targets distinct from standardized treatment categories (e.g., PD-1/PD-L1, CTLA4, IO+combo, IO+chemo, and IO+targeted). Preserve original drug names, targets, and regimens. |
| Sampling | Pre-, on-, and post-treatment sampling, specimen source and timepoint | Define timing relative to treatment and preserve longitudinal samples |
| Response | RECIST or study-defined criteria, response category, assessment time | Preserve original response and document derived R/NR classifications |
| Survival | OS/PFS time, event status, units, time origin, censoring | Validate endpoint definitions and event coding |
| Data access and provenance | Access classification, study identifier, data source and version | Preserve provenance and keep source records and outputs within approved local environments |

## Source-to-Standard Mapping

For each cohort, within the originating centre:

1. Document the source dataset, version, permissions, and clinical data structure.
2. Identify original variable names, definitions, and permitted values.
3. Map source variables to MAR-40 target fields using documented rules.
4. Retain missing, ambiguous, and unmapped values for review; do not infer them.
5. Validate patient and sample identifiers, specimen relationships, and collection timepoints.
6. Check completeness, consistency, duplicates, and endpoint definitions at the appropriate record level.
7. Generate and retain harmonized tables, mapping records, and QC summaries locally.

## Special Considerations

- **Treatment response:** Keep original RECIST or other study-defined response values separate from derived binary response (`R`/`NR`). For ICB cohorts using the agreed approach, refer to the [`Get_Response()` function in ICB_Common](https://github.com/BHKLAB-DataProcessing/ICB_Common): CR/PR map to R, PD to NR, and SD is evaluated using six-month PFS criteria. If RECIST is unavailable, use documented alternate response information or PFS as specified by the function; otherwise retain missing values. Verify PFS units, event coding, and the function version before applying it. Other assessment systems (e.g., RANO or pathological response) require source-specific interpretation.
- **Survival outcomes:** Preserve original time origins, units, event definitions, and censoring information. Document any conversion to harmonized units; analysis-specific censoring rules must not replace source metadata.
- **Patient and sample duplication:** Evaluate duplicates and repeated samples at the correct record level. Do not count repeated samples as independent patients; do not assume patient identities can be linked across cohorts without verified linkage.
- **Missing data:** Distinguish missing, unavailable, and not applicable values. Missing clinical information is not a negative observation.
- **Reproducibility and local retention:** Maintain versioned mapping decisions, software and configuration details, QC outcomes, and provenance at each centre. Share only the reusable pipeline and supporting non-sensitive materials, not clinical records or site-specific outputs.

For implementation instructions, see the [Usage Guide](usage.md); for detailed QC criteria, see [Quality Control](quality_control.md).
