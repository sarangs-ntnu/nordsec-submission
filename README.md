# Anonymous Artifact: CTI-Driven Threat Modeling for an Autonomous Vessel

This repository contains anonymized research artifacts prepared for double-blind review of a case study that operationalizes a layered PASTA-based autonomous-vessel threat model in ThreatSpider.

The artifact contains the system model, CTI mappings, risk inputs and outputs, mitigation data, implementation-audit material, and the reproducibility package for the reported impact-sensitivity analysis.

## Artifact at a Glance

| Artifact element | Records |
|---|---:|
| Components | 34 |
| Layer 1 / Layer 2 / Layer 3 components | 22 / 8 / 4 |
| System graph relations | 41 |
| Component-to-attack mapping rows | 85 |
| Attack-to-MITRE mapping rows | 46 |
| Component-to-vulnerability mapping rows | 63 |
| Existing mitigation records | 34 |
| Component-specific mitigation records | 212 |
| Consequence mappings | 66 |
| Raw Batch 12 risk records | 1,513 |
| Retained threat-related paper baseline | 1,453 |

The raw Batch 12 risk export contains 1,513 records. For the quantitative baseline reported in the paper, 60 GNSS/GPS vulnerability-context rows sharing one vulnerability identifier were excluded because they are not distinct vulnerability observations. The resulting paper baseline contains 1,453 retained threat-related risk instances. The excluded rows remain preserved in the raw artifact for traceability.

The system graph contains 41 directed security-relevant relations, reconciled against the evaluated ThreatSpider database snapshot.

## Repository Structure

```text
data/
  autonomous_vessel_case_study_tables.xlsx
  01_system_model/
  02_cti_mappings/
  03_mitigations/
  04_risk_inputs/
  05_risk_outputs/
  06_summary/
  07_sensitivity_analysis/

docs/
evidence/
scripts/
```

## Sensitivity Analysis

`data/07_sensitivity_analysis/` contains:

- `ThreatSpider_Sensitivity_Analysis_10000_Runs.xlsx`
- `ThreatSpider_Sensitivity_Analysis_Reproducibility_Package.zip`

The sensitivity-analysis input contains the same 1,453 retained threat-related records used by the paper baseline. The reproducibility package uses NumPy PCG64 with seed `20260730`, 10,000 runs, and independent component-level multipliers sampled from `Uniform(0.75, 1.25)`.

Reproduced headline results include:

- Layer 3 has the highest High/Critical rate in 10,000 of 10,000 randomized runs.
- Mean Spearman rank correlation is 0.915698 (reported as 0.916).
- The directional stress test yields High/Critical counts of 26 / 14 / 10 for Layers 1 / 2 / 3, corresponding to approximately 2.7% / 4.4% / 5.6% over the retained baseline.

## Risk-Formula Audit

The `docs/` and `data/05_risk_outputs/` folders preserve the implementation-audit material used to document and reproduce the evaluated ThreatSpider build's stored risk calculations. These files are retained for transparency and traceability; they do not replace the stored evaluated-build baseline.

## Data Formats

The Excel workbooks are included for convenient human review. CSV files provide machine-readable representations of the corresponding datasets. CSV files use UTF-8 encoding and comma-separated fields.

## Validation

From the repository root, the base artifact can be checked with:

```powershell
.\scripts\validate_base_artifact.ps1
```

A successful execution ends with:

```text
BASE ARTIFACT VALIDATION PASSED
```

Checksums can be verified with:

```powershell
.\scripts\validate_checksums.ps1
```

## Excluded Material

The repository does not contain:

- personal data
- author or institutional identifiers
- credentials or access tokens
- production-system data
- raw database backups
- Docker images
- the complete ThreatSpider source code
- the submitted manuscript

## Anonymity

This artifact is prepared for double-blind peer review. Author names, affiliations, acknowledgements, local file paths, personal account information, and other identifying information are intentionally excluded.
