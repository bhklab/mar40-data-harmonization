# MAR-40 Molecular Data Standardization and Annotation

**Version:** 1.0  
**Scope:** RNA and DNA data preprocessing, annotation, harmonization, and quality control across MAR-40 cohorts.

## Overview

This document outlines shared molecular data standards for MAR-40. Snakemake is used for reproducible local preprocessing and harmonization: a Hwang clinical/RNA example has been tested locally, while broader RNA/DNA standardization workflows remain in progress.

UHN coordinates RNA-focused workflows, while UCL coordinates DNA-focused workflows. Both sites may curate multiple assay types. **Clinical and molecular datasets and site-specific outputs remain within each institution's approved environment.** Participating centres share reproducible pipelines, documentation, generic configurations, and synthetic examples—not cohort data.

Cohort-specific processing decisions and implementation details should be documented alongside the relevant scripts and configurations.

## Molecular Data Inventory

For each cohort and assay, document:

- Cohort, patient and sample identifiers, specimen type, and collection timepoint.
- Molecular assay, data source, input format, and raw/processed data availability.
- Reference genome, gene annotation release, and molecular feature identifiers.
- Quantification or variant-calling method, normalization, and measurement units.
- Software versions, access restrictions, and QC status.

## RNA Data Processing and Harmonization

1. **Input data:** Identify FASTQ, raw counts, TPM, FPKM, log-transformed expression, microarray, or targeted expression profiles.
2. **Expression quantification:** Document the reference transcriptome, quantification method, and gene-level summarization when processing raw RNA-seq data.
3. **Expression standardization:** Preserve original measurement scales and transformations. Apply appropriate normalization and filtering for each cohort; do not assume all assays can be compared on the same scale.
4. **Gene annotation:** Record source gene identifiers, reference genome, and annotation release. Use an agreed reference for standardized reprocessing when applicable, documenting all identifier mappings, duplicates, and unmapped features. Do not assign an annotation release to a processed dataset unless verified.
5. **Sample matching:** Link molecular profiles to clinical metadata using validated patient and sample identifiers, preserving specimens and collection timepoints.
6. **Quality control:** Assess sample and feature completeness, duplicate identifiers, annotation coverage, and assay-specific QC metrics.

## DNA Data Processing and Harmonization

1. **Input data:** Document sequencing modality (panel, WES, or WGS), reference genome, variant-calling pipeline, and input format.
2. **Variant annotation:** Record the reference build, annotation tools/releases, variant identifiers, consequences, and coordinate conventions. Any genome-build or identifier conversion must be traceable.
3. **Genomic alterations:** Document representations of SNVs, indels, and copy-number alterations, including rules for deriving gene-level features. Do not assume every cohort has all alteration types.
4. **Tumor mutational burden:** Record whether TMB is source-reported or calculated, including mutation inclusion criteria, assay coverage, and callable territory; avoid directly comparing values calculated with incompatible methods.
5. **Sample matching:** Verify patient and tumor sample identifiers and review potential duplicate samples within or across cohorts using locally permitted information.
6. **Quality control:** Document sequencing coverage, tumor purity, variant filtering, and other assay-specific metrics when available.

## Annotation Tools and Reference Resources

The following BHK Lab resources can guide molecular annotation and cohort processing:

- **[AnnotationGx](https://github.com/bhklab/AnnotationGx):** Reference tools for molecular feature annotation and identifier mapping.
- **[ICB_Common](https://github.com/BHKLAB-DataProcessing/ICB_Common):** Shared conventions and scripts for immunotherapy cohort processing and harmonization.

Document releases for reference resources such as GENCODE, Ensembl, and HGNC. Retain source annotation information when known. For standardized reprocessing, select a reference genome and compatible annotation release (for example, GENCODE v40 with GRCh38) according to the approved workflow; do not infer GENCODE v19 for published datasets with undocumented annotation.

Pin and validate the exact version or commit of any external tool or script adopted into MAR-40. Listing a reference resource does not mean its functions have already been implemented in this repository.

## Quality Control and Reproducibility

For each locally processed cohort, record input/output sample counts, molecular feature counts, clinical matching, annotation coverage, filtering decisions, and unresolved discrepancies. Validate assay-specific results and patient–sample linkages before downstream use.

Preserve input versions, processing configurations, software and reference versions, Git commit, workflow commands, and QC decisions. Use configurable paths instead of hard-coded local directories; see the [Usage Guide](usage.md) and [Quality Control Guide](quality_control.md).

**All cohort-level clinical and molecular data, processed objects, and site-specific outputs remain local.** Only version-controlled pipelines, documentation, generic configuration templates, and synthetic examples are shared across centres.
