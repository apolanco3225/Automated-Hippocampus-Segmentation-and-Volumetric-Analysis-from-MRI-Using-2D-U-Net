# Automated Hippocampus Segmentation and Volumetric Analysis from MRI Using 2D U-Net

Segments the hippocampus in cropped brain MRI volumes and measures its volume in mm³. A 2D U-Net labels each sagittal slice as background, anterior hippocampus or posterior hippocampus, and the slices are stacked back into a 3D mask.

Everything is in one notebook, [`notebook/pilot.ipynb`](notebook/pilot.ipynb), which covers data exploration, training, testing and inference on a single file.

## Results

Means over 39 held-out test volumes:

| Metric | Value |
| --- | --- |
| Dice, whole hippocampus | 0.896 |
| Dice, anterior | 0.874 |
| Dice, posterior | 0.858 |
| Jaccard | 0.813 |
| Sensitivity | 0.886 |
| Precision | 0.907 |
| Volume error (predicted − labelled) | −80 mm³ |
| Absolute volume error | 153 mm³ |

On average the model slightly underestimates volume. For scale, the mean labelled volume in the clean dataset is 3295 mm³.

![Training and validation loss per epoch](notebook/out/results/loss.png)

Validation loss was lowest at epoch 5, while the saved weights are from epoch 10.

## Data

The notebook expects NIfTI files in `data/TrainingSet`, with each label named the same as its image. The raw data is not included in this repository.

```
data/TrainingSet/
├── images/   hippocampus_001.nii.gz, ...
└── labels/   hippocampus_001.nii.gz, ...
```

Label values are 0 (background), 1 (anterior) and 2 (posterior).

The raw set has 263 images and 262 labels. Three samples are rejected, leaving 260:

| File | Reason |
| --- | --- |
| `hippocampus_010` | Image and label shapes differ |
| `hippocampus_118` | Image or label is missing |
| `hippocampus_281` | Image and label shapes differ |

The notebook asserts that exactly 260 clean samples remain, so change that check to use a different dataset.

## Setup

The notebook was last run with Python 3.13.

```bash
pip install torch nibabel numpy matplotlib jupyter
```

Start Jupyter from the project root or from `notebook/`, then run all cells:

```bash
jupyter notebook notebook/pilot.ipynb
```

It uses CUDA or an Apple Silicon GPU if available, and the CPU otherwise. The 10 training epochs took under 3 minutes on an Apple Silicon GPU.

## Method

- **Preprocessing:** intensities are divided by the volume maximum, and slices are zero-padded to 64 × 64.
- **Split:** 70 / 15 / 15 by volume (182 train, 39 validation, 39 test), so slices of one volume never appear in two sets.
- **Model:** recursive 2D U-Net with 4 downsampling steps, instance normalization and about 31 million parameters.
- **Training:** cross-entropy loss, Adam with learning rate 0.0002, batch size 8, 10 epochs, seed 42. The learning rate is reduced when validation loss plateaus.
- **Volume:** the number of anterior and posterior voxels multiplied by the voxel size from the NIfTI header.

## Outputs

Running the notebook writes to `notebook/out`:

| Path | Contents |
| --- | --- |
| `clean/` | The 260 accepted images and labels |
| `results/model.pth` | Trained weights (about 118 MB) |
| `results/results.json` | Overall and per-volume metrics, loss history, configuration and data split |
| `results/loss.png` | Loss curves |
| `results/*_prediction.nii.gz` | Predicted mask for the single-file example |

## Limitations

- Inputs must already be cropped around the hippocampus. Slices larger than 64 × 64 raise an error.
- Each slice is segmented on its own, without context from its neighbours.
- The model has only been tested on held-out volumes from the same dataset.
- This is a pilot for research and learning, not for clinical use.

## License

[Apache License 2.0](LICENSE). The U-Net implementation is from the Division of Medical Image Computing, German Cancer Research Center (DKFZ), copyright 2017, also under Apache 2.0.
