# Analysis Pipeline

## Prerequisites

### Required Software

| Software | Version | Purpose |
|----------|---------|---------|
| MATLAB | 2020b+ | Main analysis platform |
| SPM12 | Latest | MRI data preprocessing |
| MarsBaR | Latest | ROI extraction |
| Gramm | Latest | Data visualization |
| pTFCE | Latest | Cluster enhancement |

### Installation

```matlab
% Add required toolboxes to MATLAB path
addpath(genpath('/path/to/spm12'))
addpath(genpath('/path/to/gramm'))
addpath(genpath('/path/to/marsbar'))
addpath(genpath('/path/to/pTFCE'))

% Add project-specific programs
addpath(fullfile(pwd, '/programs'))
```

## Analysis Workflow

### 1. Preprocessing (SPM12)

Preprocessing steps applied to raw fMRI data:

1. **Realignment**: Motion correction
2. **Slice timing correction**: Temporal interpolation
3. **Coregistration**: Alignment to anatomical reference
4. **Normalization**: Spatial transformation to mouse brain template
5. **Smoothing**: Spatial filtering (FWHM = 0.6 mm)

Templates located in `preprocessing_templates/`:
- SPM batch scripts for each preprocessing step
- Mouse brain template from Hikishima et al. (2017)

### 2. Time Series Extraction

```matlab
% Extract time series for all subjects in a session
datapath = fullfile(pwd, '/data/session1');
listing_tph = makeList(datapath, '*TPH*');
listing_cont = makeList(datapath, '*WT*');

% Extract ROI time series
timeseries_TPHB = extGroupTSROI(listing_tph, 'blue', 'tph');
timeseries_TPHY = extGroupTSROI(listing_tph, 'yellow', 'tph');
```

Key functions in `programs/`:
- `extGroupTSROI.m`: Extract group-level time series
- `extROITS.m`: Extract individual ROI time series
- `normOPTOtimeseries.m`: Normalize time series to baseline

### 3. BOLD Response Extraction

```matlab
% Extract BOLD responses from time series
BOLDresponse_tphb = extBOLDresponse(timeseries_TPHB);
BOLDresponse_tphy = extBOLDresponse(timeseries_TPHY);
```

Key functions:
- `extBOLDresponse.m`: Extract stimulus-locked BOLD responses
- `extSingleBOLDresponse.m`: Extract responses for individual subjects

### 4. COPE (Contrast of Parameter Estimates)

GLM analysis to compute activation contrast:

```matlab
% Extract COPE values for all ROIs
datafolder = '/data/COPEResults/session1';

% Load COPE results
tphskkblue = load(fullfile(pwd, datafolder, 'COPE_session1_tph_blue.mat'));
contblue = load(fullfile(pwd, datafolder, 'COPE_session1_cont_blue.mat'));

% Statistical comparison
[Pvalues_cope] = COPEComp(COPE1, COPE2, ROIname);
```

Key functions:
- `extCOPE.m`: Extract COPE values from NIfTI contrast maps
- `COPEComp.m`: Statistical comparison between conditions

### 5. Statistical Analysis

Multiple comparison correction using FDR:

```matlab
% Paired t-test with FDR correction
[sig_meanB, pvals_meanB] = ttest(meanTIME_TPH_B - meanTIME_TPH_Y);
MC_pvals_meanBOLD = fdr_bh(pvals_meanB);
```

Key functions:
- `fdr_bh.m`: Benjamini-Hochberg FDR correction

### 6. 5-HT Receptor Correlation

```matlab
% Correlation between COPE and receptor expression
% See: 5HTR/Corr5HTexpAndCOPE.m
main_corr5HTprojAndCOPE
```

## Main Analysis Scripts

### Figure Generation Scripts

| Script | Output | Description |
|--------|--------|-------------|
| `main_COPE_session1_TestandPlot.m` | Figure 2b, 5a, S4 | Session 1 COPE comparison |
| `main_COPE_session34_TestandPlot.m` | Figure 3c | Session 3-4 comparison |
| `visualizeAllTimeSeriesSession3vs4.m` | Figure 3d, S11 | Time series visualization |
| `main_corr5HTprojAndCOPE.m` | Figure 4b-c, 5b-d, Table 3 | Receptor correlation |
| `visualizeAllTimeSeriesSession1st.m` | Figure S5, S6 | Session 1 time series |
| `supp_contrastBetweenSession1vs2.m` | Figure S7 | Session 1 vs 2 contrast |
| `supp_consistencyBetweenSession1AndSession2.m` | Figure S8a-b, S9 | Consistency analysis |
| `supp_peaktimingANDBOLDconsistency.m` | Figure S8c-d | Peak timing analysis |
| `suppS14_extraction_TSdata_madino.m` | Figure S14 | Mandino dataset comparison |

### Running All Analyses

```matlab
% Run complete analysis pipeline
run_allcodes
```

This executes all main analysis scripts in sequence.

## Program Functions Reference

### Data Loading
| Function | Description |
|----------|-------------|
| `makeList.m` | Create file list from directory |
| `load_untouch_nii.m` | Load NIfTI files without header modification |
| `ExtROIname.m` | Extract ROI names from filenames |

### Time Series Analysis
| Function | Description |
|----------|-------------|
| `extGroupTSROI.m` | Extract group ROI time series |
| `extBOLDresponse.m` | Extract BOLD responses |
| `extSingleBOLDresponse.m` | Single subject BOLD extraction |
| `normOPTOtimeseries.m` | Normalize to baseline |

### Statistical Analysis
| Function | Description |
|----------|-------------|
| `extCOPE.m` | Extract COPE values |
| `COPEComp.m` | Compare COPE between conditions |
| `fdr_bh.m` | FDR correction |
| `zscore_forContrastCorr.m` | Z-score normalization |

### Visualization
| Function | Description |
|----------|-------------|
| `visualizeBOLDresponses.m` | Plot BOLD time courses |
| `plotONOFFStim.m` | Plot stimulation effects |
| `plotCORR.m` | Plot correlation results |
| `stdshade.m` | Plot mean with shaded error |

### Peak Analysis
| Function | Description |
|----------|-------------|
| `peaksearchBOLDresponses.m` | Find BOLD response peaks |
| `peaksearchBOLDresponses2.m` | Alternative peak search |

## Quality Control

### Motion Artifact Checking

```matlab
cd motion_artefacts
run_session1MACheck
run_session2MACheck
run_session3MACheck
run_session4MACheck
run_comparison_ane1stVSane2nd
```

Motion parameters are stored in `motion_artefacts/sessionX/` as text files.

### Subject Exclusion Criteria

- Framewise displacement > 0.2 mm
- Excessive signal dropout
- Failed normalization
