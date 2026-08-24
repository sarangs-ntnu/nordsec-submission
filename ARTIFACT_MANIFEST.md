# Artifact Manifest

This document lists the main artifacts included in the anonymous review repository.

## 1. System Model

### `data/01_system_model/components.csv`
Contains the 34 autonomous-vessel components used in the case study: 22 in Layer 1, 8 in Layer 2, and 4 in Layer 3.

### `data/01_system_model/component_classes.csv`
Contains the primary and secondary ThreatSpider class assignments for the 34 components.

### `data/01_system_model/system_graph_relations.csv`
Contains the final 41 directed security-relevant relations between components.

### `data/autonomous_vessel_case_study_tables.xlsx`
Human-readable workbook containing the system-model and mapping tables, including the same 41-relation system graph.

## 2. CTI and Vulnerability Mappings

### `data/02_cti_mappings/component_attack_mapping.csv`
Contains 85 component-to-attack mapping rows.

### `data/02_cti_mappings/attack_mitre_mapping.csv`
Contains 46 exported mapping rows covering ATT&CK/ATT&CK ICS and ATLAS mappings used in the prepared artifact.

### `data/02_cti_mappings/component_vulnerability_mapping.csv`
Contains 63 exported component-to-vulnerability or weakness mapping rows.

## 3. Mitigations

### `data/03_mitigations/existing_mitigations.csv`
Contains 34 initial component-level mitigation records.

### `data/03_mitigations/component_specific_mitigations.csv`
Contains 212 analyst-reviewed component-specific mitigation records.

### `data/03_mitigations/component_specific_mitigations.xlsx`
Human-readable workbook version of the component-specific mitigation dataset.

## 4. Risk Inputs

### `data/04_risk_inputs/component_criticality.csv`
Contains stored component criticality values for 34 components.

### `data/04_risk_inputs/consequence_mapping.csv`
Contains 66 mappings between component-level findings and modeled consequences.

### `data/04_risk_inputs/failure_mode_metric_mapping.csv`
Contains the failure-mode-to-metric mappings used by the evaluated build.

### `data/04_risk_inputs/impact_factors.csv`
Contains configured impact-factor weights.

### `data/04_risk_inputs/risk_thresholds.csv`
Contains the stored ThreatSpider threshold configuration. The paper separately reports analytical severity bands used for its comparative presentation.

## 5. Risk Outputs and Audit

### `data/05_risk_outputs/risk_records.csv`
Contains 1,513 raw Batch 12 risk records. The paper quantitative baseline retains 1,453 threat-related records after excluding 60 GNSS/GPS vulnerability-context rows sharing one vulnerability identifier.

### `data/05_risk_outputs/rap_risk_analysis_results.xlsx`
Human-readable workbook containing the exported risk-analysis results.

### `data/05_risk_outputs/risk_formula_audit.csv`
### `data/05_risk_outputs/risk_formula_affected_records.csv`
Machine-readable implementation-audit outputs supporting the documented risk-formula checks.

## 6. Summary Data

The `data/06_summary/` directory contains validated dataset counts and risk/audit summaries, including `base_artifact_counts.csv` and `risk_output_summary.csv`.

## 7. Sensitivity Analysis

### `data/07_sensitivity_analysis/ThreatSpider_Sensitivity_Analysis_10000_Runs.xlsx`
Human-readable sensitivity-analysis workbook based on the 1,453 retained threat-related paper-baseline records.

### `data/07_sensitivity_analysis/ThreatSpider_Sensitivity_Analysis_Reproducibility_Package.zip`
Self-contained Python reproducibility package for the fixed-seed 10,000-run impact-sensitivity analysis and directional stress test.

## 8. Documentation

### `docs/DATA_QUALITY_NOTES.md`
Documents data-quality and interpretation notes relevant to the evaluated artifact.

### `docs/RISK_FORMULA_AUDIT.md`
Documents the implementation-audit procedure and observations for the evaluated ThreatSpider build.

## 9. Validation and Preparation Scripts

- `scripts/validate_base_artifact.ps1`
- `scripts/validate_checksums.ps1`
- `scripts/clean_component_classes.ps1`
- `scripts/clean_mapping_files.ps1`
- `scripts/export_component_mitigations.ps1`
- `scripts/export_risk_records.ps1`
- `scripts/reconcile_system_graph.ps1`

The scripts resolve the repository root relative to their own location rather than requiring a fixed local checkout path.

## 10. Excluded Material

The anonymous review repository does not include author identities, institutional affiliations, acknowledgements or funding information, credentials or access tokens, raw database backups, Docker images, private communications, the submitted manuscript, or the complete ThreatSpider source code.
