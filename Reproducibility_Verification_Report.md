# Reproducibility verification report

**Project:** FLT3-ITD-AML-Stromal-Signature  
**Scope:** Review of the supplied Phase VI source archive and targeted reruns against upstream datasets. This is not an independent reanalysis, a replication in a new cohort, or a full clean run of the notebooks.

## Verified by execution

| Check | Result |
|---|---|
| Original archive | SHA-256 `cea088f45033f870932c2b89700f488d193fce590b0d2a501c6e1b6a796d5627`, unchanged before and after staging. The archive contained 85 regular files. |
| Locked inputs | The signature and statistical analysis plan match `407d9da43e4f871f4d67c33e333634fc1ed92ab6887f10e2eb51e86f7b3fb36d` and `8b1e09db7337ef1f27c9ba58911200a5012d227feeac1b1fd2e08e414b3fe714`, respectively. Both original standalone analysis scripts and the original nine-file BeatAML manifest were copied byte-for-byte. |
| BeatAML acquisition | All **nine** downloads matched the recorded byte sizes and SHA-256 hashes. The media host returned HTTP 404 for two non-LFS files; the raw host supplied matching copies. No downloaded datasets are in the ZIP. |
| GEO acquisition | Successfully retrieved the supplementary files used for GSE202229, GSE202227, GSE168583 and GSE86021. The original archive did not contain expected GEO hashes; the observed digests are recorded below. |
| Phase III edgeR rebuild | Returned **166 genes with identical membership and direction** (165 up, one down). Across six shared numerical columns, the largest absolute difference was approximately `4.38e-13`. This verifies discovery candidates, not byte-for-byte regeneration of the annotated locked CSV. |
| Phase IV primary BeatAML model | Original script reran: SPS coefficient **+23.699** AUC units/SD (95% CI **−7.687 to +55.086**, **P = 0.1389**), partial *r* = 0.1695 and incremental R² = 0.0364. Original-script CV R² reproduced **−0.1237 / −0.1299** for M1/M2 under the full-sample variance benchmark. |
| External cell-line and PDX scoring | Replayed original Phase VI cells using explicit upstream inputs. GSE168583: all 14 group/score rows match the archived figure source after ignoring row labels and order. GSE86021: all 16 group/score rows match the archived supplementary table to `4.45e-16`; the prespecified SPS contrast reran at **−0.458 z**, **Welch P = 0.0540**. PDX-level outputs were checked locally and withheld from the ZIP. |
| Synthetic simulation | Replayed the original Phase V simulation cell with fixed seed; the resulting CSV was **byte-identical** to the archived simulation table. This is not empirical patient evidence. |

### Environment tested

- Python 3.13.14: NumPy 2.3.5, pandas 2.2.3, SciPy 1.17.1, statsmodels 0.14.6, scikit-learn 1.6.1, openpyxl 3.1.5. The delivered requirements pin direct dependencies from this environment, not all transitive dependencies or the historical production environment.
- R 4.5.0, Bioconductor 3.22, edgeR 4.8.2, limma 3.66.0, statmod 1.5.2. Phase III source comments describe R 4.5.3 and edgeR 4.10.7; those historical versions were not used for verification.

### Observed GEO input hashes (not historical locks)

| File | SHA-256 |
|---|---|
| `GSE202229_counts.txt.gz` | `f907487b585b6f48dc0d9af30c86e13d7f29f247c43f85d9bce133416af8ee7a` |
| `GSE202227_counts.txt.gz` | `9f5602d059e309784cec28859bc89edc1dadd1347898c64987f393d874469ec8` |
| `GSE168583_RNA210122ET_kallisto_abund.txt.gz` | `def90cebd964726a54100fc9d6377e025a0570ba76f9db11436d6038e1e9fd9a` |
| `GSE86021_PDX.UMI_matrix.txt.gz` | `c49b3c20288b97b3bc15b1758e58189961490a31a9b3ed06e0eea425ae40e170` |

## Not verified end-to-end

- Phase V was exported with only 31 of 131 historical code cells. Phase VI includes failed cells, mixed R/Python and disjoint sessions. The historical helper files, serialized session state, some intermediate files and the complete environment lock were unavailable. No notebook-wide replay, complete missingness/imputation battery, full sensitivity analysis, alternate CV benchmark, or all-figure regeneration is claimed. The supplied aggregate outputs are retained as archived results, not fresh reruns.
- The Phase IV standalone script runs 1,000 draws in its permutation loop and printed t-scale P = 0.0920 (coefficient-scale P = 0.0030). The historical README describes 2,000 self-contained draws elsewhere. The standalone script also printed TOST P = 0.7663 versus 0.767 in the supplied manuscript. These are not asserted to be identical implementations; reconcile the analysis version associated with each reported endpoint. The original script references a separate Amendment 1 (deliverable 31), which was not supplied in the archive under that reference; no amendment was reconstructed.
- The archive has six figure exports and 19 BibTeX entries; the separately supplied BCJ manuscript has three main figures and reports 20 references. Confirm the final figure/source-data mapping and bibliography before publication. The archived FIMM validation plan was not executed.

## Privacy and redistribution audit

- Classified archive members by role, inspected tabular headers and flagged row-level/regimen fields, inspected workbook structure, and screened notebook sources, outputs and metadata for sample IDs, patient information, credentials, local paths and internal content. This was a targeted manual/pattern audit, not a formal disclosure review or proof that no sensitive value exists. Stored outputs included BeatAML sample-like strings. No obvious credential literals remained in the released source scan.
- Sanitized notebooks remove **235 output records** and harness metadata; 11 Phase VI cells were replaced with placeholders for unrelated legacy inventory, prior-work or overlap-review content. Portable relative substitutions and named missing-helper placeholders replace managed-machine paths. Original notebook hashes are recorded; original bytes remain in the untouched archive. Both sanitized notebooks passed notebook-format validation.
- Withheld participant-level scatter source tables, raw treatment text and curated patient-exposure rows, rare regimen combinations, and PDX replicate-level score tables. Archive Figures 2–4 were conservatively withheld with their point-level panels pending clearance. No source clinical workbook, raw patient dataset, serialized state, or reconstructed notebook output is bundled. Publicly reachable source input is not the same as permission to redistribute linked outputs.
- The upstream BeatAML repository's public license endpoint reports CC BY 4.0; no affirmative release clearance for the joined clinical outputs was established. MSigDB generally licenses v7.5.1 under CC BY 4.0 subject to individual collection exceptions; only the locked comparator subset is included, with attribution and source provenance. No full release is bundled. Author-owned code and figures have no approved license in this package.
- Excluded cover letters, manuscript drafts, internal reviewer/editorial assessments, journal selection, publication-overlap workbooks, submission-readiness files and internal FIMM planning. No original submission archive or nested ZIP is included. The archive-provenance CSV records original and shipped SHA-256 hashes for included source artifacts.

**Release decision:** Suitable for private GitHub staging. Before public release, approve the author license and citation metadata; reconcile figures, references and analysis-version notes; and obtain any necessary disclosure or redistribution approval. Nothing was uploaded or made publicly available by this audit.
