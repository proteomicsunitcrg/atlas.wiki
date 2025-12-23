## Metrics extracted from `mzML` file

| QC Metric | Calculation Method | Source Data | Formula/Logic | Units | Notes |
|-----------|-------------------|-------------|---------------|-------|-------|
| **Total Ion Current (TIC)** | Sum of all TIC values from mzML | mzML file, CV term MS:1000285 | `grep 'MS:1000285' mzML \| sum all values` | Intensity units | Extracted using grep from mzML, summed as integer |
| **Median Injection Time MS1** | Median of all MS1 injection times | mzML file, MS level 1 scans | `grep MS:1000511.*value="1" \| grep MS:1000927 \| median` | Milliseconds | Uses grep to find MS1 scans, then computes the median injection time |
| **Median Injection Time MS2** | Median of all MS2 injection times | mzML file, MS level 2 scans | `grep MS:1000511.*value="2" \| grep MS:1000927 \| median` | Milliseconds | Uses grep to find MS2 scans, then computes the median injection time |
| **MS1 Scans** | Total count of MS1 scans | mzML file, MS level 1 scans | `grep -c MS:1000511.*value="1"` | Count | Total number of MS1 scans in the run |
| **MS2 Scans** | Total count of MS2 scans | mzML file, MS level 2 scans | `grep -c MS:1000511.*value="2"` | Count | Total number of MS2 scans in the run |

## FragPipe v22.0 Specific Metrics

### Metrics from `protein.tsv`

| QC Metric | Calculation Method | Source Data | Formula/Logic | Units | Notes |
|-----------|-------------------|-------------|---------------|-------|-------|
| **Number of Protein Groups** | Row count excluding header | protein.tsv | `wc -l protein.tsv - 1` | Count | Each row represents a protein group identified by ProteinProphet |
| **Protein Group with Max Peptides** | Maximum value in Peptide Count column | protein.tsv, column: Peptide Count | `max(Peptide Count)` | Count | Protein group with most supporting peptides |
| **Median Protein Coverage** | Median of Coverage column | protein.tsv, column: Coverage | `median(Coverage)` | Percentage | Median sequence coverage across all protein groups |
| **Proteins with Single Peptide** | Count of protein groups with 1 peptide | protein.tsv, column: Peptide Count | `count(Peptide Count == 1)` | Count | Number of one-hit wonders |
| **Median Protein Probability** | Median of Protein Probability column | protein.tsv, column: Protein Probability | `median(Protein Probability)` | Probability (0-1) | Median ProteinProphet probability score |

### Metrics from `peptide.tsv`

| QC Metric | Calculation Method | Source Data | Formula/Logic | Units | Notes |
|-----------|-------------------|-------------|---------------|-------|-------|
| **Number of Peptides** | Row count excluding header | peptide.tsv | `wc -l peptide.tsv - 1` | Count | Total unique peptide sequences identified |
| **Number of Modified Peptides** | Count of peptides with modifications | peptide.tsv, Modified Peptide column | `count(contains modifications)` | Count | Peptides containing any post-translational modifications |
| **Median Peptide Length** | Median peptide sequence length | peptide.tsv, Peptide column | `median(length(Peptide))` | Amino acids | Median length of identified peptides |
| **Peptides with Missed Cleavages** | Count of peptides with missed cleavages | peptide.tsv or derived from sequence | `count(contains K or R not at C-term)` | Count | Peptides with incomplete tryptic cleavage |
| **Median Peptide Probability** | Median of Probability column | peptide.tsv, column: Probability | `median(Probability)` | Probability (0-1) | Median PeptideProphet probability score |

### Metrics from `psm.tsv` (Peptide-Spectrum Matches)

| QC Metric | Calculation Method | Source Data | Formula/Logic | Units | Notes |
|-----------|-------------------|-------------|---------------|-------|-------|
| **Total PSMs** | Row count excluding header | psm.tsv | `wc -l psm.tsv - 1` | Count | Total peptide-spectrum matches passing FDR threshold |
| **Median Hyperscore** | Median of Hyperscore column | psm.tsv, column: Hyperscore | `median(Hyperscore)` | Score | MSFragger search engine score; higher is better |
| **Median Delta Mass** | Median absolute mass error | psm.tsv, column: Calibrated Observed Mass - Calculated Peptide Mass | `median(abs(delta mass))` | Da or ppm | Precursor mass accuracy |
| **Median Retention Time** | Median RT of all PSMs | psm.tsv, column: Retention | `median(Retention)` | Minutes | Median peptide retention time |
| **PSMs per Protein** | Average PSMs per protein group | Derived: Total PSMs / Total Protein Groups | `count(PSMs) / count(Protein Groups)` | Ratio | Average spectral count per protein |
| **Median Number of Matched Ions** | Median matched fragment ions | psm.tsv, column: Number of Matched Ions | `median(Number of Matched Ions)` | Count | Fragment ion matching quality |

### Metrics from `ion.tsv` (for LFQ quantification)

| QC Metric | Calculation Method | Source Data | Formula/Logic | Units | Notes |
|-----------|-------------------|-------------|---------------|-------|-------|
| **Quantified Ions** | Row count excluding header | ion.tsv | `wc -l ion.tsv - 1` | Count | Precursor ions successfully quantified by IonQuant |
| **Median Ion Intensity** | Median of Intensity column | ion.tsv, column: Intensity | `median(Intensity)` | Intensity units | Median precursor ion intensity |
| **Ions with MBR** | Count of ions quantified via match-between-runs | ion.tsv, MBR flag column | `count(MBR == 1)` | Count | Ions quantified through transfer learning |
| **Median Ion RT Width** | Median chromatographic peak width | ion.tsv, RT End - RT Start | `median(RT End - RT Start)` | Minutes | Chromatographic peak quality |

### Metrics from `combined_protein.tsv` (Multi-experiment summary)

| QC Metric | Calculation Method | Source Data | Formula/Logic | Units | Notes |
|-----------|-------------------|-------------|---------------|-------|-------|
| **Combined Protein Identifications** | Row count excluding header | combined_protein.tsv | `wc -l combined_protein.tsv - 1` | Count | Unique proteins across all experiments in the dataset |
| **Median MaxLFQ Intensity** | Median of MaxLFQ Intensity column | combined_protein.tsv, column: MaxLFQ Intensity | `median(MaxLFQ Intensity)` | Intensity units | Median protein abundance using MaxLFQ algorithm |
| **Median Spectral Count** | Median of Total Spectral Count | combined_protein.tsv, column: Total Spectral Count | `median(Total Spectral Count)` | Count | Median number of PSMs per protein |

## QCloud DDA Specific Quality Metrics

### QC01 - BSA Single Protein Standard

For QC01 (BSA tryptic digest), specific peptides are monitored:

| Peptide | Expected m/z | Expected RT (sec) | Purpose |
|---------|-------------|-------------------|---------|
| LVNELTEFAK | 582.3189 | 762 | Hydrophilic peptide, early elution |
| HLVDEPQNLIK | 653.3617 | 726 | Mid-hydrophobicity |
| VPQVSTPTLVEVSR | 756.4250 | 756 | Mid-hydrophobicity |
| EACFAVEGPK | 554.2606 | 720 | Contains carbamidomethyl-Cys |
| EYEATLEECCAK | 751.8105 | 714 | Contains two Cys residues |
| ECCHGDLLECADDR | 583.8924 | 714 | Multiple Cys, charge state +3 |
| SLHTLFGDELCK | 710.3505 | 750 | Late-eluting peptide |
| TCVADESHAGCEK | 488.5345 | 624 | Multiple charge states |
| YICDNQDTISSK | 722.3247 | 702 | Contains Asp, Asn |
| NECFLSHK | 517.7398 | 684 | Short, basic peptide |

**Key QC Metrics for QC01:**
- **Peptide Detection Rate**: % of expected peptides identified
- **RT Deviation**: Difference between expected and observed RT
- **Mass Accuracy**: ppm error for each monitored peptide
- **Peak Width**: FWHM of chromatographic peaks
- **Signal Intensity**: Peak area/height for quantitative tracking

### QC02 - HeLa Complex Proteome Standard

For QC02 (HeLa digest), representative peptides are monitored:

| Peptide | Expected m/z | Expected RT (sec) | Purpose |
|---------|-------------|-------------------|---------|
| YAEAVTR | 405.2112 | 846 | Early elution, low hydrophobicity |
| TPAQFDADELR | 631.8042 | 2334 | Mid-range peptide |
| STLTDSLVC(Carb)K | 562.2868 | 2214 | Contains modification |
| SLADELALVDVLEDK | 815.4327 | 3978 | Late-eluting, hydrophobic |
| NPDDITNEEYGEFYK | 917.3943 | 2964 | Acidic peptide |
| LGDLYEEEMR | 627.7872 | 2526 | Contains Met (oxidation-prone) |
| LAVDEEENADNNTK | 781.3525 | 1344 | Multiple acidic residues |
| FEELNMDLFR | 657.3134 | 3780 | Late retention, hydrophobic |
| EAALSTALSEK | 560.2982 | 1050 | Early elution |
| DDVAQTDLLQIDPNFGSK | 988.4840 | 3798 | Very late elution |
| RFPGYDSESK | 593.2804 | 1164 | Contains Arg |
| EVSTYIK | 420.2291 | 1440 | Short peptide |
| EATTEFSVDAR | 613.2884 | 2898 | Mid-range |
| FAFQAEVNR | 541.2749 | 1704 | Contains Phe |
| EQFLDGDGWTSR | 705.8179 | 2994 | Contains Trp (rare AA) |

**Key QC Metrics for QC02:**
- **Total Protein Groups Identified**: Typically 3,000-3,500 groups
- **Total Peptides Identified**: Typically 15,000-20,000 peptides
- **Peptide Detection Rate**: % of monitored peptides detected
- **RT Correlation**: Correlation of observed vs. expected RTs
- **Identification Rate**: % of MS2 spectra resulting in peptide IDs
- **Dynamic Range**: Ratio of highest/lowest protein abundance

## Percolator-Specific Metrics

When using Percolator for PSM validation (instead of PeptideProphet):

| QC Metric | Source | Description |
|-----------|--------|-------------|
| **PSM q-value** | psm.tsv, column: PeptideProphet Probability or Percolator q-value | FDR-adjusted confidence score |
| **Peptide q-value** | peptide.tsv | Peptide-level FDR |
| **Posterior Error Probability (PEP)** | psm.tsv | Probability that PSM is incorrect |

## Philosopher-Specific Metrics

FragPipe uses Philosopher toolkit for post-processing:

| QC Metric | Source | Description |
|-----------|--------|-------------|
| **Protein FDR** | protein.tsv filtering | False discovery rate at protein level (default 1%) |
| **Peptide FDR** | peptide.tsv filtering | False discovery rate at peptide level (default 1%) |
| **PSM FDR** | psm.tsv filtering | False discovery rate at PSM level (default 1%) |
| **Razor Peptides** | Assignment logic | Peptides assigned to single protein based on Occam's razor |

---

## Annex 1 – FragPipe protein.tsv Key Columns

| Column Name | Description | Type |
|------------|-------------|------|
| Protein | Primary protein accession | Text |
| Protein ID | UniProt accession number | Text |
| Entry Name | UniProt entry name | Text |
| Gene | Gene symbol | Text |
| Length | Protein sequence length | Integer |
| Organism | Species | Text |
| Protein Existence | Evidence level (1-5, 1=experimental) | Integer |
| Description | Protein name/function | Text |
| Protein Probability | ProteinProphet probability | Float (0-1) |
| Top Peptide Probability | Best supporting peptide probability | Float (0-1) |
| Combined Total Peptides | All peptides mapped to protein | Integer |
| Combined Unique Peptides | Peptides unique to this protein | Integer |
| Combined Razor Peptides | Peptides assigned via parsimony | Integer |
| Combined Spectral Count | Total PSMs for this protein | Integer |
| Combined Unique Spectral Count | PSMs from unique peptides | Integer |
| Combined Total Intensity | Sum of precursor intensities | Float |
| Indistinguishable Proteins | Other proteins with identical peptide sets | Text (list) |

## Annex 2 – FragPipe peptide.tsv Key Columns

| Column Name | Description | Type |
|------------|-------------|------|
| Peptide | Stripped peptide sequence | Text |
| Modified Peptide | Sequence with modification annotations | Text |
| Prev AA | Amino acid before peptide | Char |
| Next AA | Amino acid after peptide | Char |
| Peptide Length | Number of amino acids | Integer |
| Charge | Precursor charge state | Integer |
| Retention | Retention time | Float (minutes) |
| Observed Mass | Measured precursor mass | Float (Da) |
| Calculated Peptide Mass | Theoretical mass | Float (Da) |
| Delta Mass | Mass error | Float (Da) |
| Probability | PeptideProphet or Percolator probability | Float (0-1) |
| Intensity | Precursor ion intensity | Float |
| Assigned Modifications | Modification details | Text |
| Observed Modifications | Modifications detected | Text |
| Protein | Mapped protein(s) | Text |
| Protein ID | UniProt accession(s) | Text |
| Gene | Gene symbol(s) | Text |
| Is Unique | Peptide unique to one protein | Boolean |

## Annex 3 – FragPipe psm.tsv Key Columns

| Column Name | Description | Type |
|------------|-------------|------|
| Spectrum | Spectrum identifier | Text |
| Spectrum File | Raw/mzML file name | Text |
| Peptide | Peptide sequence | Text |
| Modified Peptide | Sequence with modifications | Text |
| Prev AA | Previous amino acid | Char |
| Next AA | Next amino acid | Char |
| Peptide Length | Number of amino acids | Integer |
| Charge | Precursor charge | Integer |
| Retention | Retention time | Float (minutes) |
| Observed Mass | Measured mass | Float (Da) |
| Calibrated Observed Mass | Mass after calibration | Float (Da) |
| Calculated Peptide Mass | Theoretical mass | Float (Da) |
| Delta Mass | Calibrated mass error | Float (Da) |
| Expectation | Expectation value (E-value) | Float |
| Hyperscore | MSFragger search score | Float |
| Nextscore | Next best score | Float |
| PeptideProphet Probability | Peptide validation probability | Float (0-1) |
| Number of Enzymatic Termini | Tryptic cleavage sites (0,1,2) | Integer |
| Number of Missed Cleavages | Missed K/R sites | Integer |
| Protein Start | Position in protein | Integer |
| Protein End | End position in protein | Integer |
| Intensity | Precursor ion intensity | Float |
| Assigned Modifications | Modifications with positions | Text |
| Observed Modifications | Detected modifications | Text |
| Purity | Precursor isolation purity | Float (0-1) |
| Is Unique | Unique to one protein | Boolean |
| Protein | Mapped protein ID | Text |
| Protein ID | UniProt accession | Text |
| Entry Name | UniProt entry | Text |
| Gene | Gene symbol | Text |
| Protein Description | Protein name | Text |

## Annex 4 – FragPipe ion.tsv Key Columns (IonQuant)

| Column Name | Description | Type |
|------------|-------------|------|
| Modified Sequence | Peptide sequence with modifications | Text |
| Precursor Charge | Charge state | Integer |
| Protein ID | Mapped protein | Text |
| Gene | Gene symbol | Text |
| Intensity | Quantified ion intensity | Float |
| MaxLFQ Intensity | MaxLFQ-normalized intensity | Float |
| RT | Retention time | Float (minutes) |
| RT Start | Peak start time | Float |
| RT End | Peak end time | Float |
| Spectral Count | Number of PSMs | Integer |
| Best Score | Best Hyperscore for this ion | Float |
| Delta Mass | Mass accuracy | Float (ppm) |
| Is Unique | Unique to one protein | Boolean |
| Match Between Runs | Quantified via MBR | Boolean |

---

## QCloud DDA Workflow Summary

### Workflow: QCloud DDA (QC01 and QC02)

1. **RAW file conversion** → mzML using msconvert (ProteoWizard)
2. **Database search** → MSFragger (FragPipe v22.0)
   - Search against human proteome + contaminants
   - Carbamidomethylation (C) as fixed modification
   - Oxidation (M) and Acetyl (Protein N-term) as variable modifications
   - 20 ppm precursor tolerance, 20 ppm fragment tolerance
   - Semi-tryptic peptides allowed
   - Maximum 3 missed cleavages
3. **PSM validation** → Percolator (integrated in FragPipe)
4. **Protein inference** → ProteinProphet (Philosopher toolkit)
   - Parsimony-based protein grouping
   - Handles indistinguishable and subsumable proteins
5. **Quantification** → IonQuant (integrated in FragPipe)
   - MS1-based label-free quantification
   - MaxLFQ normalization
   - Match-between-runs (MBR) for improved coverage
6. **QC metrics extraction** → Custom parsing scripts
   - Extract mzML metrics (TIC, injection times, scan counts)
   - Parse FragPipe TSV outputs
   - Calculate QCloud-specific metrics
   - Monitor expected peptides (QC01/QC02 standards)
7. **Data storage** → QCloud database
8. **Visualization** → QCloud web interface
   - Temporal trends (Levey-Jennings plots)
   - RT stability monitoring
   - Mass accuracy tracking
   - Protein/peptide identification rates

### Key FragPipe Settings for QCloud DDA

```
# Search engine
msfragger.run-msfragger=true

# PSM validation
percolator.run-percolator=true
percolator.cmd-opts=--only-psms --no-terminate --post-processing-tdc

# Protein inference
protein-prophet.run-protein-prophet=true
protein-prophet.cmd-opts=--maxppmdiff 2000000

# Quantification
ionquant.run-ionquant=true
ionquant.use-lfq=true
ionquant.maxlfq=0
ionquant.mbr=1  # Enable match-between-runs
ionquant.mbrrttol=1  # RT tolerance for MBR (minutes)
ionquant.minfreq=0  # Minimum frequency for MBR
```

### Expected Results

#### QC01 (BSA)
- **Protein Groups**: 1 (BSA + contaminants)
- **Unique Peptides**: 40-60
- **PSMs**: 200-400
- **Expected Peptides Detected**: >90% (9/10 monitored peptides)
- **RT Deviation**: <30 seconds
- **Mass Accuracy**: <5 ppm

#### QC02 (HeLa)
- **Protein Groups**: 3,000-3,500
- **Unique Peptides**: 15,000-20,000
- **PSMs**: 50,000-80,000
- **Expected Peptides Detected**: >80% (12/15 monitored peptides)
- **RT Deviation**: <60 seconds
- **Mass Accuracy**: <5 ppm
- **Identification Rate**: >30% of MS2 spectra

---

## Comparison: QCloud DDA vs QCloud DIA

| Metric | DDA (FragPipe) | DIA (DIA-NN) |
|--------|----------------|--------------|
| **Protein Groups** | 3,000-3,500 (QC02) | Similar range |
| **Peptides** | 15,000-20,000 | Higher (16,000-25,000) |
| **Reproducibility** | Moderate (stochastic sampling) | Higher (all precursors measured) |
| **Dynamic Range** | 3-4 orders of magnitude | 4-5 orders of magnitude |
| **Speed** | Standard | Faster acquisition |
| **Protein Grouping** | ProteinProphet (parsimony) | DIA-NN built-in inference |
| **Key Limitation** | Under-sampling of low-abundance | Requires spectral library or predicted spectra |
| **Best For** | Discovery, identification | Quantification, reproducibility |

---

## Notes

- **mzML extraction**: Uses grep-based parsing for speed; requires controlled vocabulary (CV) terms from PSI-MS standard
- **FragPipe v22.0**: Uses MSFragger 4.1, IonQuant 1.10.12, Philosopher 5.1.1, Percolator 3.06.5
- **ProteinProphet grouping**: Key parameter `protein-prophet.run-protein-prophet=true` enables parsimony-based protein grouping, explaining why DDA QC02 shows ~3,300 protein groups (grouped) vs ~4,000 individual proteins (old pipeline without grouping)
- **FDR thresholds**: Default 1% at PSM, peptide, and protein levels
- **Match-between-runs**: IonQuant MBR uses RT alignment and mass accuracy to transfer identifications between runs
- **MaxLFQ**: Delayed normalization algorithm that maximizes information from shared peptides while minimizing biases