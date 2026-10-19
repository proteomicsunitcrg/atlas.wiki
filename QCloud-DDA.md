## Metrics extracted from `mzML`

| QC Metric | Calculation Method | Source Data | Formula/Logic | Units | Notes |
|-----------|-------------------|-------------|---------------|-------|-------|
| **Total Ion Current (TIC)** | Sum of all TIC values from mzML | mzML file, CV term MS:1000285 | `xmllint --xpath '//*[@accession="MS:1000285"]/@value' \| awk sum / 1e10` | ×10¹⁰ | Extracted using xmllint, summed and scaled |
| **Total Ion Current time series (TIC curve)** | Single streaming `awk` pass over the mzML; one point per spectrum carrying a TIC | mzML file, CV terms MS:1000285 (TIC), MS:1000016 (retention time, unit-normalized to ms), MS:1000511 (MS level) | `awk -f extract_tic_series.awk mzML > <uuid>_<context>_<checksum>_TIC.json` → compact JSON `[[rt_ms, msLevel, tic], ...]` in document (time) order | [ms, MS level, intensity] | **Stored in QCloud2, not QSample**: uploaded with `PUT /api/file/tic/{checksum}` as a gzip+base64 blob (`gz1:` prefix) into the QCloud2 `tic` table and rendered in the QCloud2 "Total Ion Current view" (XCalibur-style plot, X time in min, Y relative abundance). The series sum is cross-checked against the Sum TIC above with a 0.1% tolerance — on mismatch the series is discarded (stored as empty `[]`) and only the Sum TIC is reported. Upload is best-effort: a failure only loses the curve view, never the QC data. |
| **Median Ion Injection Time MS1** | Median of all MS1 injection times | mzML file, MS level 1 scans | `xmllint MS:1000511 value="1" \| grep MS:1000927 \| datamash median` | Milliseconds | Uses xmllint to find MS1 scans, then computes median injection time |
| **Median Ion Injection Time MS2** | Median of all MS2 injection times | mzML file, MS level 2 scans | `xmllint MS:1000511 value="2" \| grep MS:1000927 \| datamash median` | Milliseconds | Uses xmllint to find MS2 scans, then computes median injection time |
| **MS2 Scan Count** | Count of MS2 scans | mzML file, MS level 2 scans | `xmllint count MS:1000511 value="2"` | Count | Total number of MS2 spectra acquired |

---

## FragPipe v22.0 Specific Metrics

### QC01 Metrics (BSA Standard) - IonQuant, MSFragger

| QC Metric | Calculation Method | Source Data | Formula/Logic | Units | Notes |
|-----------|-------------------|-------------|---------------|-------|-------|
| **Peptide Area (per-peptide)** | Log2 transformation of individual peptide peak areas | combined_ion.tsv, Intensity column (22) | `log2(Intensity)` for each reference peptide | log2 scale | log2 area values tracked for each of the 10 BSA reference peptides separately. |
| **LVN Peptide Area (log2)** | Log2 transformation of LVNELTEFAK peak area | combined_ion.tsv, Modified Sequence = LVNELTEFAK | `grep "LVNELTEFAK" \| log2(Intensity)` | log2 scale | Specific monitoring peptide for BSA; primary QC peptide. One of 10 individual peptide area metrics tracked separately. |
| **Mass Accuracy (ppm)** | Per-peptide mass error | psm.tsv, columns 14 & 16 | `((Observed M/Z - Calculated M/Z) / Calculated M/Z) × 10⁶` | ppm | Calculated per monitored peptide using best PSM (sorted by Hyperscore) |
| **Retention Time (RT)** | Observed retention time | combined_ion.tsv, Apex RT column (20) | Direct extraction | Seconds | Chromatographic retention time for each monitored peptide. Converted to min when inserted into the database. |

### QC02 Metrics (HeLa Standard) - MSFragger, ProteinProphet, IonQuant

| QC Metric | Calculation Method | Source Data | Formula/Logic | Units | Notes |
|-----------|-------------------|-------------|---------------|-------|-------|
| **# PSM** | Row count excluding header | psm.tsv | `wc -l psm.tsv - 1` | Count | Total peptide-spectrum matches passing 1% FDR |
| **# Proteins** | Row count excluding header | protein.tsv | `wc -l protein.tsv - 1` | Count | Protein groups after ProteinProphet parsimony |
| **# Peptides** | Row count excluding header | peptide.tsv | `wc -l peptide.tsv - 1` | Count | Unique peptide sequences identified |
| **Mass Accuracy (ppm)** | Per-peptide mass error | psm.tsv, columns 14 & 16 | `((Observed M/Z - Calculated M/Z) / Calculated M/Z) × 10⁶` | ppm | Calculated per monitored peptide using best PSM (sorted by Hyperscore) |
| **Retention Time (RT)** | Observed retention time | combined_ion.tsv, Apex RT column (20) | Direct extraction | Seconds | Chromatographic retention time for each monitored peptide. Converted to min when inserted into the database. |

---

## QC01 Reference Peptides (BSA)

| Short Name | Sequence | m/z  |
|------------|----------|----------|
| LVN | LVNELTEFAK | 582.31897 |
| HLV | HLVDEPQNLIK | 653.3617 |
| VPQ | VPQVSTPTLVEVSR | 756.4250 |
| EAC | EAC(Carbamidomethyl)FAVEGPK | 554.2606 |
| EYE | EYEATLEEC(Carbamidomethyl)C(Carbamidomethyl)AK | 751.81052 |
| ECC | EC(Carbamidomethyl)C(Carbamidomethyl)HGDLLEC(Carbamidomethyl)ADDR | 583.89236 |
| SLH | SLHTLFGDELC(Carbamidomethyl)K | 710.35048 |
| TCV | TC(Carbamidomethyl)VADESHAGC(Carbamidomethyl)EK | 488.5345 |
| YIC | YIC(Carbamidomethyl)DNQDTISSK | 722.32466 |
| NEC | NEC(Carbamidomethyl)FLSHK | 517.73983 |

---

## QC02 Reference Peptides (HeLa)

| Short Name | Sequence | m/z  |
|------------|----------|----------|
| YAE | YAEAVTR | 405.21124 |
| TPA | TPAQFDADELR | 631.80422 |
| STL | STLTDSLVC(Carbamidomethyl)K | 562.28681 |
| SLA | SLADELALVDVLEDK | 815.43272 |
| NPD | NPDDITNEEYGEFYK | 917.39432 |
| LGD | LGDLYEEEMR | 627.78718 |
| LAV | LAVDEEENADNNTK | 781.35246 |
| FEE | FEELNMDLFR | 657.31336 |
| EAA | EAALSTALSEK | 560.29824 |
| DDV | DDVAQTDLLQIDPNFGSK | 988.484 |
| RFP | RFPGYDSESK | 593.28038 |
| EVS | EVSTYIK | 420.22909 |
| EAT | EATTEFSVDAR | 612.29188 |
| FAF | FAFQAEVNR | 536.77422 |
| EQF | EQFLDGDGWTSR | 710.31956 |