# Figure Generation Guide

This page provides step-by-step instructions for generating all figures from the publication.

## Quick Reference

| Figure | Script | Description |
|--------|--------|-------------|
| Fig 2b | `main_COPE_session1_TestandPlot.m` | COPE comparison TPH blue vs yellow |
| Fig 3c | `main_COPE_session34_TestandPlot.m` | Session 3-4 COPE comparison |
| Fig 3d | `visualizeAllTimeSeriesSession3vs4.m` | Anesthesia vs awake time series |
| Fig 4b-c | `main_corr5HTprojAndCOPE.m` | 5-HT projection correlation |
| Fig 5a | `main_COPE_session1_TestandPlot.m` | Single condition COPE |
| Fig 5b-d | `main_corr5HTprojAndCOPE.m` | Receptor expression correlation |
| Fig S4 | `main_COPE_session1_TestandPlot.m` | Control group COPE |
| Fig S5-S6 | `visualizeAllTimeSeriesSession1st.m` | Session 1 time series |
| Fig S7 | `supp_contrastBetweenSession1vs2.m` | Session 1 vs 2 contrast |
| Fig S8a-b | `supp_consistencyBetweenSession1AndSession2.m` | Consistency analysis |
| Fig S8c-d | `supp_peaktimingANDBOLDconsistency.m` | Peak timing |
| Fig S11 | `visualizeAllTimeSeriesSession3vs4.m` | Extended time series |
| Fig S14 | `suppS14_extraction_TSdata_madino.m` | Mandino comparison |
| Fig S15 | `5HTR_correlation/5HTR_correlation_plot.ipynb` | Receptor correlation heatmap |

## Detailed Instructions

### Figure 2b & Figure 5a: Session 1 COPE Results

**Script**: `main_COPE_session1_TestandPlot.m`

```matlab
% Run from project root
main_COPE_session1_TestandPlot
```

**Outputs**:
- `figures/Figure2/session1_COPE_blueVSyellow_TPHandCONT_Figure2.png`
- `figures/Figure2/session1_COPE_blue_TPHandCONT_Figure5.png`

**Description**: 
- Violin plots comparing COPE values between blue (ChR2 activation) and yellow (control) stimulation
- Includes all 28 ROIs
- Statistical comparison with FDR correction

---

### Figure 3c: Session 3-4 Comparison

**Script**: `main_COPE_session34_TestandPlot.m`

```matlab
main_COPE_session34_TestandPlot
```

**Description**: 
- Comparison between anesthesia (Session 3) and recovery (Session 4)
- Demonstrates reversal of activation pattern under anesthesia

---

### Figure 3d & Supplementary Figure S11: Time Series Comparison

**Script**: `visualizeAllTimeSeriesSession3vs4.m`

```matlab
visualizeAllTimeSeriesSession3vs4
```

**Outputs**: 
- Time series plots for each ROI
- Comparison between awake and anesthetized states

---

### Figures 4 & 5: 5-HT Projection and Receptor Correlation

**Script**: `main_corr5HTprojAndCOPE.m`

```matlab
main_corr5HTprojAndCOPE
```

**Description**:
- Figure 4b-c: Correlation between COPE and serotonergic projection density
- Figure 5b-d: Correlation between COPE and 5-HT receptor expression
- Table 3: Regression coefficients

**Data Sources**:
- `5HTR/htrproj.nii`: Projection density map
- `5HTR/htr1a.nii`, `htr1b.nii`, etc.: Receptor expression maps

---

### Supplementary Figures S5 & S6: Session 1 Time Series

**Script**: `visualizeAllTimeSeriesSession1st.m`

```matlab
visualizeAllTimeSeriesSession1st
```

**Outputs**:
- `figures/FigureS5/`: TPH vs Control, blue stimulation
- `figures/FigureS5/`: TPH vs Control, yellow stimulation

**Description**:
- Full time series for all 28 ROIs
- Separate plots for each experimental condition
- Mean ± SEM shaded regions

---

### Supplementary Figure S7: Session 1 vs 2 Contrast

**Script**: `supp_contrastBetweenSession1vs2.m`

```matlab
supp_contrastBetweenSession1vs2
```

**Description**: Replication analysis between Session 1 and Session 2

---

### Supplementary Figures S8 & S9: Consistency Analysis

**Script**: `supp_consistencyBetweenSession1AndSession2.m`

```matlab
supp_consistencyBetweenSession1AndSession2
```

**Additional Script**: `supp_peaktimingANDBOLDconsistency.m`

```matlab
supp_peaktimingANDBOLDconsistency
```

**Description**:
- S8a-b: Correlation of COPE values between sessions
- S8c-d: Peak timing consistency
- S9: Additional consistency metrics

---

### Supplementary Figure S14: Mandino Dataset Comparison

**Script**: `suppS14_extraction_TSdata_madino.m`

```matlab
suppS14_extraction_TSdata_madino
```

**Description**: 
- Comparison with published CBV-fMRI dataset
- Validation of activation patterns

**Data Source**: `Mandino2022/` folder

---

### Supplementary Figure S15: Receptor Correlation Heatmap

**Script**: `5HTR_correlation/5HTR_correlation_plot.ipynb` (Jupyter Notebook)

**Requirements**:
- Python 3.x
- pandas, numpy, seaborn, matplotlib

**Data Files**:
- `5HTR_correlation/htRmatrix.csv`: Correlation coefficients
- `5HTR_correlation/htPmatrix.csv`: P-values

**Description**: 
- Heatmap of correlations between different 5-HT receptor subtypes
- Generated using seaborn

---

## Motion Artifact Analysis (Appendix)

```matlab
cd motion_artefacts
run_session1MACheck
run_session2MACheck
run_session3MACheck
run_session4MACheck
run_comparison_ane1stVSane2nd
```

**Outputs**: Motion parameters and quality control reports

---

## Running All Analyses

To generate all figures at once:

```matlab
run_allcodes
```

**Note**: This will take significant time and require all dependencies to be properly installed.

## Output Directory Structure

```
figures/
├── Figure2/
│   ├── session1_COPE_blueVSyellow_TPHandCONT_Figure2.png
│   └── session1_COPE_blue_TPHandCONT_Figure5.png
├── FigureS4/
│   └── session1_COPE_blueVSyellow_TPHandCONT_FigureS4.png
├── FigureS5/
│   ├── Blue/
│   ├── Yellow/
│   ├── TPH/
│   ├── CONT/
│   ├── TPHvsCont_blue/
│   └── TPHvsCont_yellow/
└── ...
```

## Customizing Figures

### Changing Colors

Edit color arrays in the main scripts:

```matlab
% Example from main_COPE_session1_TestandPlot.m
blue = [0, 1, 1];
gray = [235, 186, 26]/255;
color(1,:) = blue;
color(2,:) = gray;
```

### Adjusting Plot Settings

Visualization functions in `programs/` can be modified:
- `plotONOFFStim.m`: Violin plot settings
- `stdshade.m`: Shaded error region parameters
- `visualizeBOLDresponses.m`: Time series plot formatting
