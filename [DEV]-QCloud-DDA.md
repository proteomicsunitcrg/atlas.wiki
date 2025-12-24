QCloud DDA monitors data-dependent acquisition (DDA) proteomics quality control using two standards:
- **QC01**: BSA (Bovine Serum Albumin) tryptic digest - single protein standard
- **QC02**: HeLa digest - complex proteome standard

Data is processed using **FragPipe v22.0** (MSFragger + IonQuant + ProteinProphet).

---

## Metrics extracted from `mzML` file

| QC Metric | Calculation Method | Source Data | Formula/Logic | Units | Notes |
|-----------|-------------------|-------------|---------------|-------|-------|
| **Total Ion Current (TIC)** | Sum of all TIC values from mzML | mzML file, CV term MS:1000285 | `grep 'MS:1000285' mzML \| sum all values / 1e10` | ×10¹⁰ units | Extracted using grep from mzML, summed and scaled |
| **Median Ion Injection Time MS1** | Median of all MS1 injection times | mzML file, MS level 1 scans | `grep MS:1000511.*value="1" \| grep MS:1000927 \| median` | Milliseconds | Uses grep to find MS1 scans, then computes the median injection time |
| **Median Ion Injection Time MS2** | Median of all MS2 injection times | mzML file, MS level 2 scans | `grep MS:1000511.*value="2" \| grep MS:1000927 \| median` | Milliseconds | Uses grep to find MS2 scans, then computes the median injection time |

---

## FragPipe v22.0 Specific Metrics

### QC01 Metrics (BSA Standard)

| QC Metric | Calculation Method | Source Data | Formula/Logic | Units | Notes |
|-----------|-------------------|-------------|---------------|-------|-------|
| **Peptide Area (log2)** | Log2 transformation of median peptide intensities | ion.tsv, Intensity column | `log2(median(Intensity))` | log2 scale | Quantitative measure of overall peptide detection sensitivity |
| **LVN Peptide Area (log2)** | Log2 transformation of LVNELTEFAK peak area | ion.tsv, Modified Sequence = LVNELTEFAK | `grep "LVNELTEFAK" \| log2(Intensity)` | log2 scale | Specific monitoring peptide for BSA; primary QC peptide |
| **Mass Accuracy (ppm)** | Median absolute mass error | psm.tsv, Delta Mass column | `median(\|Delta Mass\| / Calculated Peptide Mass * 1e6)` | ppm | Precursor mass measurement accuracy |
| **RT Drift (min)** | Median absolute RT deviation from expected values | psm.tsv or ion.tsv, Retention column | `median(\|observed_RT - expected_RT\|)` for reference peptides | Minutes | Chromatographic reproducibility |

### QC02 Metrics (HeLa Standard)

| QC Metric | Calculation Method | Source Data | Formula/Logic | Units | Notes |
|-----------|-------------------|-------------|---------------|-------|-------|
| **# PSM** | Row count excluding header | psm.tsv | `wc -l psm.tsv - 1` | Count | Total peptide-spectrum matches passing 1% FDR |
| **# Proteins** | Row count excluding header | protein.tsv | `wc -l protein.tsv - 1` | Count | Protein groups after ProteinProphet parsimony |
| **MS2 Spectral Count** | Row count excluding header | psm.tsv | `wc -l psm.tsv - 1` | Count | Same as # PSM; represents MS2 spectra identified |
| **# Peptides** | Row count excluding header | peptide.tsv | `wc -l peptide.tsv - 1` | Count | Unique peptide sequences identified |
| **Identified Peptides** | Row count excluding header | peptide.tsv | `wc -l peptide.tsv - 1` | Count | Alternative display of # Peptides |
| **Mass Accuracy (ppm)** | Median absolute mass error | psm.tsv, Delta Mass column | `median(\|Delta Mass\| / Calculated Peptide Mass * 1e6)` | ppm | Precursor mass measurement accuracy |
| **RT Drift (min)** | Median absolute RT deviation from expected values | psm.tsv or ion.tsv, Retention column | `median(\|observed_RT - expected_RT\|)` for reference peptides | Minutes | Chromatographic reproducibility |

---

## QC01 Reference Peptides

| Sequence | m/z | RT (sec) | Charge | Notes |
|----------|-----|----------|--------|-------|
| LVNELTEFAK | 582.31897 | 762 | 2 | **Primary QC peptide** - early elution, hydrophilic |
| HLVDEPQNLIK | 653.3617 | 726 | 2 | Mid-hydrophobicity peptide |
| VPQVSTPTLVEVSR | 756.4250 | 756 | 2 | Mid-hydrophobicity peptide |
| EAC(Carbamidomethyl)FAVEGPK | 554.2606 | 720 | 2 | Contains modified cysteine |
| EYEATLEEC(Carbamidomethyl)C(Carbamidomethyl)AK | 751.81052 | 714 | 2 | Contains two modified cysteines |
| EC(Carbamidomethyl)C(Carbamidomethyl)HGDLLEC(Carbamidomethyl)ADDR | 583.89236 | 714 | 3 | Multiple modified cysteines, charge +3 |
| SLHTLFGDELC(Carbamidomethyl)K | 710.35048 | 750 | 2 | Late-eluting peptide |
| TC(Carbamidomethyl)VADESHAGC(Carbamidomethyl)EK | 488.5345 | 624 | 3 | Multiple charge states possible |
| YIC(Carbamidomethyl)DNQDTISSK | 722.32466 | 702 | 2 | Contains Asp, Asn residues |
| NEC(Carbamidomethyl)FLSHK | 517.73983 | 684 | 2 | Short, basic peptide |

**Note**: All cysteines are carbamidomethylated (fixed modification). RT drift is calculated relative to these expected values.

### QC02 Reference Peptides

QC02 monitors 15 representative HeLa peptides spanning hydrophobicity range:

| Peptide Sequence | Expected m/z | Expected RT (sec) | Charge | Purpose |
|------------------|-------------|-------------------|--------|---------|
| YAEAVTR | 405.21124 | 846 | 2 | Early elution, low hydrophobicity |
| TPAQFDADELR | 631.80422 | 2334 | 2 | Mid-range peptide |
| STLTDSLVC(Carbamidomethyl)K | 562.28681 | 2214 | 2 | Contains modified cysteine |
| SLADELALVDVLEDK | 815.43272 | 3978 | 2 | Late-eluting, hydrophobic |
| NPDDITNEEYGEFYK | 917.39432 | 2964 | 2 | Acidic peptide (Asp, Glu) |
| LGDLYEEEMR | 627.78718 | 2526 | 2 | Contains Met (oxidation-prone) |
| LAVDEEENADNNTK | 781.35246 | 1344 | 2 | Multiple acidic residues |
| FEELNMDLFR | 657.31336 | 3780 | 2 | Late retention, hydrophobic |
| EAALSTALSEK | 560.29824 | 1050 | 2 | Early elution |
| DDVAQTDLLQIDPNFGSK | 988.484 | 3798 | 2 | Very late elution |
| RFPGYDSESK | 593.28038 | 1164 | 2 | Contains Arg |
| EVSTYIK | 420.22909 | 1440 | 2 | Short peptide |