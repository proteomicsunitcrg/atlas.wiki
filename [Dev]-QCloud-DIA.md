# Atlas Pipeline – QCloud DIA Documentation

## Table of Contents
1. [Pipeline Architecture](#pipeline-architecture)
2. [DDA Branch](#dda-branch)
3. [DIA Branch](#dia-branch)
4. [Subworkflow Organization](#subworkflow-organization)
5. [QC Metrics and Calculations](#qc-metrics-and-calculations)
6. [Annex 1 – report.stats.tsv Parameters](#annex-1--reportstatstsv-parameters)
7. [Annex 2 – report.tsv Parameters](#annex-2--reporttsv-parameters)
8. [Annex 3 - QSample paper](#annex-3--qsample-paper)
9. [Annex 4 - Sample prep](#annex-4--sample-prep)

---

## Pipeline Architecture

```
Raw MS Files (.raw/.d)
        ↓
    File Conversion
    (ThermoRawFileParser)
        ↓
    ┌───────────────────────────────┐
    │     CONDITIONAL BRANCHING     │
    └───────────────────────────────┘
        ↓                ↓
    DDA Branch        DIA Branch
        ↓                ↓
Search Engines       DIA-NN Engine
(Comet/Mascot/       (Spectral Library Matching)
 Fragpipe)
```

---

## DDA Branch

### Search Engine Layer

**Supported Search Engines:** Comet, Mascot, Fragpipe

```
DDA Raw Files → mzML Conversion
                    ↓
        ┌───────────┼───────────┐
        ↓           ↓           ↓
    COMET       MASCOT      FRAGPIPE
```

| Engine | Type | Notes |
|--------|------|-------|
| Comet | Open-source | Fast, integrated with OpenMS |
| Mascot | Commercial | Industry standard, online |
| Fragpipe | Modern suite | Comprehensive quant/ID analysis |

---

### Identification Pipeline

```
Search Results (.idXML)
    ↓
PeptideIndexer → FalseDiscoveryRate → IDFilter → ProteinInference
    ↓
FileInfo + QCCalculator (QC metrics)
```

---

### Quantification Pipeline

**Label-Free Quantification (LFQ):**

```
mzML → FeatureFinderMultiplex → IDMapper → ProteinQuantifier
```

Produces `.csv` results including feature-based quantification and QC metrics.

---

## DIA Branch

**Data-Independent Acquisition Workflow (DIA-NN Engine):**

```
DIA Raw (.raw/.d)
        ↓
    Format Detection
        ↓
     DIA-NN Process
        ↓
Spectral Library (Existing or Generated)
        ↓
    Report Generation (.tsv)
```



---

## Subworkflow Organization

```
subworkflows/
├── conversion/          # Raw file processing
├── search_engine/       # DDA engines
├── dia/                 # DIA processing (DIA-NN)
├── identification/      # Post-search
├── quantification/      # LFQ modules
└── report/              # Output + QCloud integration
```



---

## QC Metrics and Calculations

This table documents how every QC metric is computed in the Atlas pipeline, based on the extract_metadata.nf and extract_diann_metrics.nf modules.

## General MS Metrics (extract_metadata.nf)

| QC Metric | Calculation Method | Source Data | Formula/Logic | Units | Notes |
|-----------|-------------------|-------------|---------------|-------|-------|
| **Total Ion Current (TIC)** | Sum of all TIC values from mzML | mzML file, CV term MS:1000285 | `grep 'MS:1000285' mzML \| sum all values` | Intensity units | Extracted using grep from mzML, summed as integer |
| **Median Injection Time MS1** | Average of all MS1 injection times | mzML file, MS level 1 scans | `grep MS:1000511.*value="1" \| grep MS:1000927 \| average` | Milliseconds | Uses grep to find MS1 scans, then averages injection times |
| **Median Injection Time MS2** | Average of all MS2 injection times | mzML file, MS level 2 scans | `grep MS:1000511.*value="2" \| grep MS:1000927 \| average` | Milliseconds | Uses grep to find MS2 scans, then averages injection times |
| **MS2 Scan Count** | Count of MS2 spectra | mzML file, MS level 2 scans | `grep -c 'MS:1000511.*value="2"'` | Count | Direct count using grep |

## DIA-NN Specific Metrics (extract_diann_metrics.nf)

### Individual Peptide Metrics from report.tsv

| QC Metric | Calculation Method | Source Data | Formula/Logic | Units | Notes |
|-----------|-------------------|-------------|---------------|-------|-------|
| **Peptide Area** | Direct extraction from DIA-NN report | report.tsv, column 27 (Precursor.Quantity) | `awk -F'\t' '{print $27}'` per peptide | Intensity | Converted to E-notation format (e.g., 2.2683E8) |
| **Peptide Retention Time** | RT conversion from minutes to seconds | report.tsv, column 30 (RT) | `RT_minutes * 60` | Seconds | Original RT in minutes multiplied by 60 |

### Global DIA-NN Metrics from report.stats.tsv

| QC Metric | Calculation Method | Source Data | Formula/Logic | Units | Notes |
|-----------|-------------------|-------------|---------------|-------|-------|
| **Points per Peak** | FWHM scans multiplied by 3 | report.stats.tsv, FWHM.scans column | `FWHM.scans * 3` | Points | Calculated using awk |
| **Median FWHM** | FWHM RT converted to seconds | report.stats.tsv, FWHM.RT column | `FWHM.RT * 60` | Seconds | RT in minutes converted to seconds |
| **Median Mass Accuracy MS1** | Direct extraction | report.stats.tsv, Median.Mass.Acc.MS1 | Direct value | ppm | Raw value from DIA-NN stats |
| **Median Mass Accuracy MS2** | Direct extraction | report.stats.tsv, Median.Mass.Acc.MS2 | Direct value | ppm | Raw value from DIA-NN stats |
| **Proteins Identified** | Direct count | report.stats.tsv, Proteins.Identified | Direct value | Count | Total protein identifications |
| **Precursors Identified** | Direct count | report.stats.tsv, Precursors.Identified | Direct value | Count | Total precursor identifications |

## FragPipe Specific Metrics (extract_fragpipe_metrics.nf)

| QC Metric | Calculation Method | Source Data | Formula/Logic | Units | Notes |
|-----------|-------------------|-------------|---------------|-------|-------|
| **Number of Proteins** | Row count excluding header | protein.tsv | `wc -l protein.tsv - 1` | Count | Total lines minus header |
| **Number of Peptides** | Row count excluding header | peptide.tsv | `wc -l peptide.tsv - 1` | Count | Total lines minus header |
| **Number of PSMs** | Row count excluding header | psm.tsv | `wc -l psm.tsv - 1` | Count | Total lines minus header |


---

## Annex 1 – report.stats.tsv Parameters

report.stats.tsv, version 1.9.2

| Parameter                        | Description                                                            | Calculation type          |
|:---------------------------------|:-----------------------------------------------------------------------|:--------------------------|
| File.Name                        | Name of the analyzed raw file (run).                                   | -                         |
| Precursors.Identified            | Number of identified precursors (Q ≤ 0.01).                            | Count                     |
| Proteins.Identified              | Number of identified proteins (proteotypic, Q ≤ 0.01).                 | Count                     |
| Total.Quantity                   | Total aggregated intensity across all precursors.                      | Sum                       |
| MS1.Signal                       | Total intensity of MS1-level signal.                                   | Sum                       |
| MS2.Signal                       | Total intensity of MS2-level signal.                                   | Sum                       |
| FWHM.Scans                       | Average full width at half maximum (FWHM) in MS scans.                 | Arithmetic mean           |
| FWHM.RT                          | Average full width at half maximum (FWHM) in retention time (minutes). | Arithmetic mean           |
| Median.Mass.Acc.MS1              | Median mass accuracy for MS1 before correction.                        | Median                    |
| Median.Mass.Acc.MS1.Corrected    | Median mass accuracy for MS1 after correction.                         | Median                    |
| Median.Mass.Acc.MS2              | Median mass accuracy for MS2 before correction.                        | Median                    |
| Median.Mass.Acc.MS2.Corrected    | Median mass accuracy for MS2 after correction.                         | Median                    |
| MS2.Mass.Instability             | Variation of MS2 mass accuracy over time (stability measure).          | Undocumented (dispersion) |
| Normalisation.Instability        | Instability of signal normalization between runs.                      | Undocumented (dispersion) |
| Median.RT.Prediction.Acc         | Median retention time prediction accuracy.                             | Median                    |
| Average.Peptide.Length           | Average peptide length in amino acids.                                 | Arithmetic mean           |
| Average.Peptide.Charge           | Average charge state of identified peptides.                           | Arithmetic mean           |
| Average.Missed.Tryptic.Cleavages | Average number of missed tryptic cleavages per peptide.                | Arithmetic mean           |

---

## Annex 2 – report.tsv Parameters


| # | Parameter                 | Description                                                  | Type / Calculation   |
|:--|:--------------------------|:-------------------------------------------------------------|:---------------------|
| 1 | File.Name                 | Name of the analyzed file (.mzML).                           | -                    |
| 2 | Run                       | Run identifier (file name without extension).                | -                    |
| 3 | Protein.Group             | Main protein accession of the group.                         | Text identifier      |
| 4 | Protein.Ids               | All protein IDs in the group.                                | List                 |
| 5 | Protein.Names             | Protein names associated with the IDs.                       | Text                 |
| 6 | Genes                     | Gene name(s) corresponding to the proteins.                  | Text                 |
| 7 | PG.Quantity               | Protein group quantity (summed precursor intensity).         | Sum                  |
| 8 | PG.Normalised             | Normalized quantity of the protein group.                    | Scaled value         |
| 9 | PG.MaxLFQ                 | MaxLFQ protein quantity (from DIA-NN MaxLFQ algorithm).      | MaxLFQ algorithm     |
| 10 | Genes.Quantity            | Aggregated quantity per gene.                                | Sum                  |
| 11 | Genes.Normalised          | Normalized gene quantity.                                    | Scaled value         |
| 12 | Genes.MaxLFQ              | MaxLFQ gene quantity.                                        | MaxLFQ algorithm     |
| 13 | Genes.MaxLFQ.Unique       | Unique MaxLFQ gene quantity (proteotypic only).              | Filtered MaxLFQ      |
| 14 | Modified.Sequence         | Peptide sequence including modifications.                    | Text                 |
| 15 | Stripped.Sequence         | Peptide sequence without modifications.                      | Text                 |
| 16 | Precursor.Id              | Unique precursor identifier.                                 | Text / number        |
| 17 | Precursor.Charge          | Charge state of the precursor ion.                           | Integer              |
| 18 | Q.Value                   | Local peptide-spectrum match (PSM) Q-value.                  | Probability (0–1)    |
| 19 | PEP                       | Posterior error probability for identification.              | Probability (0–1)    |
| 20 | Global.Q.Value            | Global (run-wide) Q-value.                                   | Probability (0–1)    |
| 21 | Protein.Q.Value           | Protein-level FDR estimate.                                  | Probability (0–1)    |
| 22 | PG.Q.Value                | Protein group-level Q-value.                                 | Probability (0–1)    |
| 23 | Global.PG.Q.Value         | Global protein group-level Q-value.                          | Probability (0–1)    |
| 24 | GG.Q.Value                | Gene group-level Q-value.                                    | Probability (0–1)    |
| 25 | Translated.Q.Value        | Translated precursor Q-value.                                | Probability (0–1)    |
| 26 | Proteotypic               | Flag indicating if the peptide is proteotypic (unique).      | Boolean (0/1)        |
| 27 | Precursor.Quantity        | Intensity of this precursor.                                 | Sum                  |
| 28 | Precursor.Normalised      | Normalized precursor intensity.                              | Scaled value         |
| 29 | Quantity.Quality          | Quality score of the intensity measurement.                  | Score (0–1)          |
| 30 | RT                        | Observed retention time (minutes).                           | Float                |
| 31 | RT.Start                  | Start time of the elution peak.                              | Float                |
| 32 | RT.Stop                   | End time of the elution peak.                                | Float                |
| 33 | iRT                       | Normalized retention time (indexed RT).                      | Float                |
| 34 | Predicted.RT              | Predicted retention time from library or model.              | Float                |
| 35 | Predicted.iRT             | Predicted normalized retention time.                         | Float                |
| 36 | First.Protein.Description | Description of the first protein in the group.               | Text                 |
| 37 | Lib.Q.Value               | Library-level Q-value for the match.                         | Probability (0–1)    |
| 38 | Lib.PG.Q.Value            | Library-level protein group Q-value.                         | Probability (0–1)    |
| 39 | Ms1.Profile.Corr          | Correlation between MS1 profiles of fragments.               | Correlation (0–1)    |
| 40 | Ms1.Area                  | Area under the MS1 chromatographic peak.                     | Sum                  |
| 41 | Ms1.Normalised            | Normalized MS1 area.                                         | Scaled value         |
| 42 | Normalisation.Factor      | Normalization factor applied to the precursor.               | Float                |
| 43 | Evidence                  | Number of fragment ions supporting the identification.       | Integer              |
| 44 | Spectrum.Similarity       | Spectral similarity to library spectrum.                     | Score (0–1)          |
| 45 | Averagine                 | Fit of isotopic distribution to theoretical averagine model. | Score (0–1)          |
| 46 | Mass.Evidence             | Support of mass accuracy for the match.                      | Score (0–1)          |
| 47 | CScore                    | Combined confidence score for identification.                | Score (0–1)          |
| 48 | Fragment.Quant.Raw        | Raw intensities of fragment ions.                            | List of floats       |
| 49 | Fragment.Correlations     | Correlations between fragment ions.                          | List of floats       |
| 50 | MS2.Scan                  | MS2 scan number used for identification.                     | Integer              |
| 51 | PTM.Informative           | Flag if PTM contributes to identification.                   | Boolean (0/1)        |
| 52 | PTM.Specific              | Flag if PTM is site-specific.                                | Boolean (0/1)        |
| 53 | PTM.Localising            | Flag if localization score is available.                     | Boolean (0/1)        |
| 54 | PTM.Q.Value               | PTM-level Q-value.                                           | Probability (0–1)    |
| 55 | PTM.Site.Confidence       | Confidence in PTM site assignment.                           | Probability (0–1)    |
| 56 | Lib.PTM.Site.Confidence   | PTM site confidence from spectral library.                   | Probability (0–1)    |
| 57 | IM                        | Experimental ion mobility (1/K0).                            | Float                |
| 58 | iIM                       | Normalized ion mobility (index).                             | Float                |
| 59 | Predicted.IM              | Predicted ion mobility.                                      | Float                |
| 60 | Predicted.iIM             | Predicted normalized ion mobility.           

## Annex 3 – QSample paper

[qsample-an-automated-system-for-rapid-monitoring-of-quality-indicators-in-proteomics-samples.pdf](https://github.com/user-attachments/files/22905229/qsample-an-automated-system-for-rapid-monitoring-of-quality-indicators-in-proteomics-samples.pdf)

## Annex 4 – Sample prep

µPAC NEO HPLC 50cm Nano LC Thermo P/N cCOL-nano050NeoB
Easy-Spray nanoFlowEmitter 10 µm ID W/o Transfer Line

<img width="328" height="309" alt="Image" src="https://github.com/user-attachments/assets/4bb688d9-9ff4-4490-ba55-3786316df61c" />
<img width="473" height="247" alt="Image" src="https://github.com/user-attachments/assets/6885bcbc-5260-416a-9e32-559673771c3b" />

[EXP-A1-DIA-60SPD-uPAC50cm_2Th_3ms.pdf](https://github.com/user-attachments/files/22886330/EXP-A1-DIA-60SPD-uPAC50cm_2Th_3ms.pdf)
