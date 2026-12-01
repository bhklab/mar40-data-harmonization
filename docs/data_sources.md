# MAR-40 Data Sources and Cohort Registry

**Version:** 1.0  
**Scope:** Cohort source inventory and provenance across participating MAR-40 sites  

## 1. Overview

This guide describes how to register MAR-40 cohorts and document their source, availability, and access conditions. The registry is a cohort-level inventory, not a patient-level dataset. Detailed clinical definitions, molecular processing, and QC rules are covered in the [Data Dictionary](data_dictionary.md), [Molecular Data Standardization](molecular_data_standardization.md), and [Quality Control](quality_control.md) guides.

**Data stay local:** Each site retains its clinical and molecular datasets, harmonized outputs, and site-specific QC records within its approved environment. Across centres, only reproducible pipelines, documentation, generic configurations, and approved synthetic examples are shared.

## 2. Registering a cohort

Use [`cohort_registry_template.csv`](https://github.com/bhklab/mar40-data-harmonization/blob/main/config/cohort_registry_template.csv) as the starting template. Maintain the populated registry locally at the contributing site. Record one entry per cohort and source release, using stable identifiers. Do not combine patient, sample, and assay-profile counts.

Keep the registry focused on the following information:

| Information | What to record |
| --- | --- |
| **Identification** | Stable cohort identifier, cohort name, contributing site |
| **Source and version** | Publication/DOI or accession (when available), source release, retrieval date |
| **Access** | `Public`, `Controlled access`, or `Private`; applicable restrictions |
| **Cohort overview** | Verified patient and sample counts, cancer type(s), treatment category/categories, sampling timepoints |
| **Clinical availability** | Whether age, sex, stage, response, OS, and PFS are available |
| **Molecular availability** | RNA/DNA availability, assay types, and whether inputs are raw or processed |
| **Tracking** | Curator, review/status information, and important caveats |

Use `Yes`, `No`, or `Unknown` for availability when supported by the registry schema. **Unknown is not No.** A reported field is not necessarily complete or ready for analysis. For treatment grouping, use the agreed categories (`PD-1/PD-L1`, `CTLA4`, `IO+combo`, `IO+chemo`, `IO+targeted`) only when supported by source information.

The table above is a minimum-information guide, not an exact list of CSV column headers. Follow the actual template for field names, and document any proposed schema changes before implementation.

## 3. Source details and assay information

Keep details that do not fit clearly in a cohort-level row in **site-local supporting records**, as appropriate:

- **Source manifest:** Original files, source versions, local locations, and permitted checksums.
- **Assay manifest:** RNA/DNA assay type, sample coverage, file format, reference genome, annotation release, and processing method.
- **Mapping and QC records:** Source-to-target decisions, unresolved issues, validation results, and reviewer decisions.

Preserve source-reported information. Record unknown genome builds or annotation versions as `Unknown` rather than assigning an assumed GENCODE release. Refer to [Molecular Data Standardization](molecular_data_standardization.md) for annotation guidance.

## 4. Review and maintenance

When a cohort or source release changes, update its provenance, counts, availability, and local status; recheck relevant mappings and QC. Keep previous source versions and decisions traceable. Review access conditions before working with new inputs.

**Do not commit** source data, clinical records, site-specific output files, credentials, restricted paths, or populated local registries to the shared repository. Share only pipeline code, documentation, generic templates, and synthetic examples approved for that purpose.

For workflow instructions, see [Usage](usage.md). For curation procedures, see the [Data Curation SOP](data_curation_SOP.md).

## Document history

| Version | Date | Summary |
| --- | --- | --- | 
| 1.0 | November 20, 2026 | Cohort registry and source-inventory guidance. |
