# Technical Audit and Reproducibility Notes

## Confirmed from supplied files
- The main MATLAB script computes loaded gain using cascaded ABCD matrices.
- It searches a stated preferred-value grid and evaluates nominal gain at 1 kHz and 10 kHz.
- Robust screening enumerates 2^N simultaneous ±5% component corners, plus the nominal case, at RL = 5 kΩ, 10 kΩ, and 20 kΩ.
- It includes one-at-a-time component sensitivity, a Design A vs Design B comparison, and an independent nodal equation check for Design B at 1 kHz.
- The plot script reads `SelectedDesign_Settings_Final.csv` and exports two PNG figures.
- Four CSV files are present; they are data rows without a header row.

## Findings / TODOs
1. **Run-time verification — Not run.** MATLAB is not established as available in this packaging session. Run both scripts in MATLAB and retain console output and generated figures as evidence.
2. **Output naming mismatch — review.** The main script writes `DesignA_NominalFeasibleCandidates_Final.csv`, `DesignB_NominalFeasibleCandidates_Final.csv`, and robust outputs with `_Final` suffixes, while the supplied input datasets use names without `_Final`. This may be intentional versioning but should be documented.
3. **Missing referenced file.** The report refers to `ECE2108_Core_Transfer_Function.m`, but this file is not present in the ZIP. A code excerpt is embedded in the report.
4. **Missing generated figures.** The plot script can create PNG figures, but none are included among the supplied files.
5. **No physical test evidence.** The ZIP does not contain a circuit build photo, measured response, instrument log, or bench-test result. Describe this as MATLAB simulation unless the user confirms physical verification.
6. **Shared authorship.** The report identifies two students. Individual work attribution is not documented in the available files; confirm before using first-person or solo resume claims.
7. **Personal identifiers.** The source report includes student roll numbers. They are omitted from this package's README and career copy; avoid publishing the unredacted report without reviewing privacy.
8. **License.** No license was supplied or selected. Do not add an open-source license without confirmation.

## QA status
- File inventory and source inspection: **Passed**
- Documentation generated against inspected MATLAB/report contents: **Passed**
- MATLAB execution: **Not run**
- MATLAB syntax/runtime checks: **Not run**
- Plot export verification: **Not run**
- Physical circuit validation: **Not applicable to available evidence / no evidence supplied**
