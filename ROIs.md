# Regions of Interest (ROIs)

## Overview

This study uses **28 bilateral brain regions** for ROI-based analysis. Each ROI is defined as a binary NIfTI mask aligned to the mouse brain template.

## ROI List

### Cortical Regions

| ID | Abbreviation | Full Name | Description |
|----|--------------|-----------|-------------|
| 01 | FP | Frontal Pole | Most anterior frontal cortex |
| 02 | OFC | Orbitofrontal Cortex | Ventral prefrontal region, reward processing |
| 03 | mPFC | Medial Prefrontal Cortex | Decision-making, cognitive control |
| 04 | M2 | Secondary Motor Cortex | Motor planning and preparation |
| 05 | ACC | Anterior Cingulate Cortex | Conflict monitoring, error detection |
| 06 | M1 | Primary Motor Cortex | Motor execution |
| 07 | SS | Somatosensory Cortex | Tactile processing |
| 08 | vRSC | Ventral Retrosplenial Cortex | Spatial navigation, memory |
| 09 | dRSC | Dorsal Retrosplenial Cortex | Spatial cognition |
| 10 | TAA | Temporal Association Area | Higher-order auditory processing |
| 11 | A1 | Primary Auditory Cortex | Auditory processing |
| 12 | S1 | Primary Somatosensory Cortex | Somatosensory processing |
| 13 | PPA | Posterior Parietal Association | Visuospatial processing |
| 14 | V1 | Primary Visual Cortex | Visual processing |

### Subcortical Regions - Basal Ganglia

| ID | Abbreviation | Full Name | Description |
|----|--------------|-----------|-------------|
| 15 | NAc | Nucleus Accumbens | Reward, motivation |
| 16 | CPu | Caudate Putamen | Motor control, habit learning |
| 17 | BST | Bed Nucleus of Stria Terminalis | Anxiety, stress response |
| 18 | GPe | Globus Pallidus External | Indirect pathway of basal ganglia |
| 19 | GPi | Globus Pallidus Internal | Direct pathway output |
| 20 | RT | Reticular Thalamus | Thalamic gating |
| 21 | VP | Ventral Pallidum | Reward, motivation |

### Hippocampal Formation

| ID | Abbreviation | Full Name | Description |
|----|--------------|-----------|-------------|
| 22 | DG | Dentate Gyrus | Memory encoding |
| 23 | CA1 | CA1 | Memory consolidation, spatial memory |

### Diencephalon & Brainstem

| ID | Abbreviation | Full Name | Description |
|----|--------------|-----------|-------------|
| 24 | LHb | Lateral Habenula | Aversion, negative reward |
| 25 | SNr | Substantia Nigra pars reticulata | Basal ganglia output |
| 26 | VTA | Ventral Tegmental Area | Dopamine, reward |
| 27 | MRN | Median Raphe Nucleus | Serotonin, arousal |
| 28 | DRN | Dorsal Raphe Nucleus | **Target of optogenetic stimulation** |

## ROI File Format

### Location
```
ROIs/
├── ID01_FP.nii
├── ID02_OFC.nii
├── ...
└── ID28_DRN.nii
```

### Technical Specifications

- **Format**: NIfTI-1 (.nii)
- **Data type**: Binary mask (0 or 1)
- **Space**: Mouse brain template (Hikishima et al., 2017)
- **Resolution**: 0.2 × 0.2 × 0.5 mm³ (matching functional data)
- **Coverage**: Bilateral (both hemispheres combined)

## Usage in Analysis

### Loading ROI Masks

```matlab
% Load all ROI masks
ROIpath = fullfile(pwd, '/ROIs');
ROIlist = makeList(ROIpath, 'ID*.nii');

% Load individual ROI
tempROI = load_untouch_nii(ROIlist(1).name);
ROI_indices = find(tempROI.img);  % Get voxel indices
```

### Extracting ROI Names

```matlab
roipath = fullfile(pwd, '/ROIs');
[ROIname] = ExtROIname(roipath);

% ROIname contains:
% {'FP', 'OFC', 'mPFC', 'M2', 'ACC', ...}
```

### COPE Extraction from ROIs

```matlab
% Extract mean COPE value for each ROI
[COPE] = extCOPE(ContrastList, ROIlist);

% Output: [nSubjects × nROIs] matrix
```

## ROI Selection Rationale

### Reward Network
- **NAc, VTA, mPFC, OFC**: Core reward processing regions
- Strong serotonergic innervation
- Expected to show robust activation

### Serotonergic Nuclei
- **DRN**: Target of optogenetic stimulation
- **MRN**: Related serotonergic nucleus

### Cortical Areas
- Distributed representation of frontal to posterior gradient
- Different levels of serotonergic innervation

### Limbic System
- **ACC, CA1, DG, LHb**: Mood and emotion regulation
- Strong 5-HT receptor expression

## Visualization

ROI locations can be visualized using:
- **MRIcroGL**: 3D rendering of ROI masks
- **SPM**: Overlay on anatomical template
- **MATLAB**: Using `load_untouch_nii` and `imagesc`

## References

ROI definitions based on:
1. Allen Mouse Brain Atlas (https://portal.brain-map.org/)
2. Paxinos and Franklin Mouse Brain Atlas
3. Functional relevance to serotonergic system from literature
