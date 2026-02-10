# OptofMRI_5HT Wiki

Welcome to the **OptofMRI_5HT** project wiki!

This repository contains analysis code for the optogenetic fMRI study stimulating dorsal raphe serotonin neurons, published in **Nature Communications 2024** (Hamada et al.).

## Quick Links

- 📖 [Project Overview](Project-Overview)
- 📁 [Data Structure](Data-Structure)
- 🔬 [Analysis Pipeline](Analysis-Pipeline)
- 🧠 [Regions of Interest (ROIs)](ROIs)
- 📊 [Figure Generation Guide](Figure-Generation)
- 🗺️ [Allen Brain Atlas Normalization](Allen-Brain-Atlas-Normalization)
- 🏷️ [Allen Brain Atlas Annotation & ROI Extraction](Allen-Brain-Atlas-Annotation)

## External Resources

- **Paper**: [Hamada et al., Nat Commu 2024](https://doi.org/10.1038/s41467-024-48489-6)
- **Dataset**: [OpenNeuro (ds005077)](https://openneuro.org/datasets/ds005077)
- **DeepWiki Summary**: [DeepWiki Overview](https://deepwiki.com/Taiyou/OptofMRI_5HT/1-overview)
- **Preprint**: [bioRxiv](https://www.biorxiv.org/content/10.1101/2022.08.07.503074v6)

## Key Findings

1. **Functional activation map** - Optogenetic stimulation of DRN serotonin neurons produces brain-wide activation including reward-related networks
2. **Anesthesia effects** - General anesthetics (isoflurane) reverse the brain-wide activation pattern
3. **Structure-function correlation** - Functional maps correlate with structural density of serotonergic projections
4. **Receptor expression** - 5-HT receptor expression and structural density explain the observed functional maps
5. **Anesthetic modulation** - General anesthetics may modify receptor responses

## Getting Started

```matlab
% Add required toolboxes to path
addpath(genpath('path/to/gramm'))
addpath(genpath('path/to/spm12'))

% Run all analysis codes
run_allcodes
```

## Contact

**Hiro Taiyo Hamada**  
Email: hiroaki.hamada@oist.jp
