# MAR-40 Developer Notes

**Version:** 1.0  
**Scope:** Technical decisions, implementation notes, and reproducibility considerations for MAR-40 data standardization and harmonization.

## Overview

This document tracks technical decisions and implementation considerations for the MAR-40 repository. For scientific procedures and validation requirements, see the [Data Curation SOP](data_curation_SOP.md), [Clinical Metadata Standardization](clinical_metadata_standardization.md), [Molecular Data Standardization](molecular_data_standardization.md), and [Quality Control](quality_control.md) guides.

## Workflow Scope

- **Snakemake:** The ICB_Hwang clinical/RNA example and cohort visualization workflow are implemented. Broader clinical and RNA/DNA standardization workflows are in progress.
- **Nextflow:** Planned for downstream distributed analyses; not part of the currently implemented workflows in this repository.

## Implementation Notes

- **Clinical metadata:** Document source-to-standard mappings, definitions, and unresolved decisions. Selected mCODE and ICGC-ARGO concepts inform the mappings.
- **Molecular data:** Record reference genome, gene identifiers, annotation releases, assay-specific processing, and relevant QC decisions. [AnnotationGx](https://github.com/bhklab/AnnotationGx) and [ICB_Common](https://github.com/BHKLAB-DataProcessing/ICB_Common) are reference resources; document and pin any external code adopted into a workflow.
- **Reproducibility:** Pixi manages declared workflow tools. Record separately installed R/Bioconductor versions, external code revisions, configurations, and validation results.
- **Data governance:** Clinical and molecular datasets, including site-specific outputs and QC records, remain within each institution's approved environment. Only reproducible pipelines, documentation, generic configurations, and synthetic examples are shared between centres.

## Decision Log

Record significant changes to shared definitions, workflow behavior, dependencies, or output formats in Git or the relevant pull request. Include the date, decision, rationale, affected files, and validation status.
