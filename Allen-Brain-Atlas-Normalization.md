# Allen Brain Atlas Normalization

## Overview

This module normalizes the Allen Brain Atlas data to the mouse T2 brain template (Hikishima et al., 2017) using **ANTsR** in R. It enables spatial registration between the Allen Brain Atlas coordinate space and the fMRI template space, allowing overlay of atlas annotations, gene expression data (e.g., 5-HT receptor maps), and structural projection data onto the fMRI results.

Two R scripts handle complementary normalization directions:

| Script | Direction | Purpose |
|--------|-----------|---------|
| `AllenAtlasNorm.r` | Allen Atlas → T2 Template | Register atlas/annotation/receptor maps into fMRI template space |
| `TemplateNorm..R` | T2 Template → Allen Atlas | Register the fMRI template into Allen Atlas space |

## Directory Structure

```
AllenBrainAtlas/normalization/
├── AllenAtlasNorm.r                # Main normalization script (Atlas → Template)
├── TemplateNorm..R                 # Reverse normalization script (Template → Atlas)
├── AllenAtlas/                     # Subfolder with normalized output
│   └── NormalizedAnno2.nii         # Normalized annotation volume (copy)
├── atlasVolume.nii                 # Allen Brain Atlas reference volume (CCFv3)
├── T2_brain_template_mouse.nii     # T2-weighted mouse brain template (Hikishima et al.)
├── annotation_100.nrrd             # Allen CCF annotation at 100μm resolution
├── resampledAtlas.nii              # Resampled atlas volume (intermediate)
├── resampledAnno.nii               # Resampled annotation volume (intermediate)
├── reoritentedprojection.nii       # Reoriented serotonergic projection density
├── NormalizedAtlas2.nii            # Final normalized atlas volume
├── NormalizedAnno2.nii             # Final normalized annotation volume
├── HTR1a.nii                       # 5-HT1A receptor expression map
├── HTR1b.nii                       # 5-HT1B receptor expression map
├── HTR1f.nii                       # 5-HT1F receptor expression map
├── HTR2a.nii                       # 5-HT2A receptor expression map
└── HTR2c.nii                       # 5-HT2C receptor expression map
```

## Data Availability

All files in this directory are included in the repository.

| File | Size | Storage |
|------|------|---------|
| `atlasVolume.nii` | 588 MB | Git LFS |
| Other NIfTI files | 1–18 MB each | Standard git |
| R scripts | < 5 KB each | Standard git |

`atlasVolume.nii` is stored via **Git LFS** (Large File Storage) and is not automatically downloaded with a standard `git clone`. To obtain this file:

1. **Install Git LFS**: `git lfs install`
2. **Pull LFS files**: `git lfs pull`

## Prerequisites

### Required Software

| Software | Purpose |
|----------|---------|
| [R](https://www.r-project.org/) | Script execution environment |
| [ANTsR](https://github.com/stnava/ANTsR) | Image registration and resampling |
| [ITK-SNAP](http://www.itksnap.org/) | Manual image reorientation (interactive step) |

### Input Data

- **Allen Brain Atlas volumes**: Downloaded from the [Allen Institute](http://atlas.brain-map.org/)
  - `atlasVolume.nii` — Reference atlas volume (CCFv3)
  - `annotation_100.nrrd` — Annotation labels at 100 μm
- **T2 brain template**: `T2_brain_template_mouse.nii` from Hikishima et al. (2017)
- **5-HT receptor expression maps**: `HTR1a.nii`, `HTR1b.nii`, `HTR1f.nii`, `HTR2a.nii`, `HTR2c.nii`

## Known Issues in Scripts

The R scripts contain several issues from iterative development. Users should be aware of these before running:

### `AllenAtlasNorm.r`

- **Uncommenting required**: Lines 26–29 (`fi2`–`fi5` for HTR receptor maps) are commented out, but lines 35–38 and 49–52 reference these variables without comments. To process receptor maps, uncomment the variable definitions on lines 26–29.
- **Variable overwrite**: `mi` is assigned on line 24 (`T2_template_revised.nii`) and immediately overwritten on line 31 (`T2_brain_template_mouse.nii`). The actually used template is `T2_brain_template_mouse.nii`.

### `TemplateNorm..R`

- **Syntax error on line 29**: `fin < - resampleImage(...)` has a space in the assignment operator (`< -` instead of `<-`). This will cause a parse error.
- **Filename typo**: Line 32 writes `"resampledTempalte.nii"` (typo) but line 35 reads `"resampledTemplate.nii"` (correct spelling). The write filename must be corrected to match.

## Pipeline: Allen Atlas → T2 Template (`AllenAtlasNorm.r`)

This is the primary normalization used in the study. It brings Allen Brain Atlas data (atlas volume, annotation labels, receptor expression maps) into the fMRI template space.

### Step 1: Resampling

Resample images to match the target geometry using `resampleImage()` and `resampleImageToTarget()`:

```r
library(ANTsR)

mi <- antsImageRead("T2_brain_template_mouse.nii")   # Fixed (target template)
fi <- antsImageRead("atlasVolume.nii")                # Atlas volume (for registration)

# Resample atlas to target dimensions and match geometry
resampled <- resampleImageToTarget(fi, mi)
antsImageWrite(resampled, "resampledAtlas.nii")

# Similarly for annotation volume
# resampled1 <- resampleImageToTarget(annotation, mi)
# antsImageWrite(resampled1, "resampledAnno.nii")
```

**Note**: The actual script resamples the template (`mi`) rather than the atlas, then uses `resampleImageToTarget` to align geometries. The key output files are `resampledAtlas.nii` and `resampledAnno.nii`.

### Step 2: Reorientation (Manual)

**Important**: After resampling, the images must be manually reoriented using ITK-SNAP before proceeding:

1. Open the resampled image in ITK-SNAP
2. Go to **Tools → Reorient Image...**
3. Adjust orientation to match the T2 template
4. Save the reoriented image

This step is necessary because ANTsR requires identical geometry and orientation between the fixed and moving images.

### Step 3: Non-linear Registration

Register the resampled atlas to the T2 template using Elastic SyN (symmetric normalization):

```r
nfi <- antsImageRead("resampledAtlas.nii")    # Resampled + reoriented atlas
nfi1 <- antsImageRead("resampledAnno.nii")    # Resampled + reoriented annotation

# ElasticSyN provides diffeomorphic registration with elastic regularization
mytx <- antsRegistration(fixed = mi, moving = nfi, typeofTransform = c('ElasticSyN'))
```

### Step 4: Apply Transforms

Apply the computed transformation to all images that need to be brought into template space:

```r
# Atlas volume — uses default interpolation (linear)
mywarpedimage <- antsApplyTransforms(
  fixed = mi, moving = nfi,
  transformlist = mytx$fwdtransforms
)

# Annotation volume — uses nearest neighbor to preserve discrete labels
mywarpedimage1 <- antsApplyTransforms(
  fixed = mi, moving = nfi1,
  transformlist = mytx$fwdtransforms,
  interpolator = c("nearestNeighbor")
)

# Write output
antsImageWrite(mywarpedimage, "NormalizedAtlas2.nii")
antsImageWrite(mywarpedimage1, "NormalizedAnno2.nii")
```

**Interpolation note**: Nearest neighbor interpolation is used for annotation/label maps and receptor expression maps to preserve categorical values. Linear interpolation is used for the continuous-valued atlas volume.

### Optional: 5-HT Receptor Maps

The same transformation can be applied to receptor expression maps (HTR1b, HTR1f, HTR2a, HTR2c) to bring them into template space:

```r
# Example for HTR1b
fi2 <- antsImageRead("HTR1b.nii")
finht1b <- resampleImage(fi2, c(58, 67, 41), TRUE, 0)
# ... resample, reorient, then apply transforms with nearestNeighbor
```

## Pipeline: T2 Template → Allen Atlas (`TemplateNorm..R`)

This reverse normalization registers the fMRI template into Allen Atlas space, useful for mapping fMRI results back to the atlas coordinate system.

**Warning**: This script contains known bugs (see [Known Issues](#known-issues-in-scripts) above). Fix the assignment operator and filename typo before running.

```r
fi <- antsImageRead("atlasVolume.nii")               # Fixed (Allen Atlas)
mi <- antsImageRead("T2_brain_template_mouse.nii")    # Moving (T2 template)

# Resample template to atlas space
resampled <- resampleImageToTarget(mi, fi)
antsImageWrite(resampled, "resampledTemplate.nii")    # Note: fix typo in original script

# Register
nfi <- antsImageRead("resampledTemplate.nii")
mytx <- antsRegistration(fixed = fi, moving = nfi, typeofTransform = c('SyN'))

# Apply transform
mywarpedimage <- antsApplyTransforms(
  fixed = fi, moving = nfi,
  transformlist = mytx$fwdtransforms,
  interpolator = c("nearestNeighbor")
)
antsImageWrite(mywarpedimage, "NormalizedTemplate.nii")
```

## Output Files

| File | Description | Used For |
|------|-------------|----------|
| `NormalizedAtlas2.nii` | Allen atlas volume in T2 template space | Visual reference overlay |
| `NormalizedAnno2.nii` | Allen annotation labels in T2 template space | ROI definition for fMRI analysis |
| `NormalizedTemplate.nii` | T2 template in Allen atlas space | Reverse mapping of fMRI results |

## Relationship to Main Analysis

The normalized annotation volume (`NormalizedAnno2.nii`) is used downstream in the analysis pipeline for:

- **ROI definition**: Defining brain regions for time series extraction (see [ROIs](ROIs))
- **5-HT receptor correlation**: Mapping receptor expression to functional activation (see [Analysis Pipeline](Analysis-Pipeline), Section 6)
- **Figure generation**: Overlaying atlas boundaries on functional maps (see [Figure Generation](Figure-Generation))

## References

- Hikishima et al. (2017). Atlas of the developing brain of the cuprinotus mouse.
- [Allen Mouse Brain Atlas (CCFv3)](http://atlas.brain-map.org/)
- [ANTsR Documentation](https://github.com/stnava/ANTsR)
- [ITK-SNAP](http://www.itksnap.org/)
