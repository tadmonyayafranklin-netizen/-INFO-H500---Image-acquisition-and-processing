# INFO-H500 — Image Acquisition and Processing

Lab notebooks for the INFO-H500 image acquisition and processing course. Each lab is a self-contained Jupyter notebook with short explanations, hands-on exercises, worked answers and checks.

## Repository structure

```
.
├── data/                                   # images shared by all labs
├── Lab1_Python_getting_started/
├── Lab2_Histograms_and_colour/
├── Lab3_Filtering_and_edges/
├── Lab4_Morphology_and_segmentation/
├── Lab5_Objects_and_features/
└── Lab6_Open_project/
```

## Labs

| Lab | Topic | Main subjects |
| --- | --- | --- |
| [Lab 1](Lab1_Python_getting_started/Lab1_Python_getting_started.ipynb) | Getting started with Python | NumPy arrays and indexing, displaying images, PNG/JPEG, DICOM and NIfTI files |
| [Lab 2](Lab2_Histograms_and_colour/Lab2_Histograms_and_colour.ipynb) | Pixels, histograms and colour | Histograms and entropy, look-up tables, RGB/HSV colour selection, lossless compression by a pyramid of remainders |
| [Lab 3](Lab3_Filtering_and_edges/Lab3_Filtering_and_edges.ipynb) | Filtering and edges | Convolution, mean and median filters, noise, Sobel and Canny edge detection, Fourier-domain filtering |
| [Lab 4](Lab4_Morphology_and_segmentation/Lab4_Morphology_and_segmentation.ipynb) | Morphology and segmentation | Binary morphology, thresholding, connected components, watershed, Dice coefficient |
| [Lab 5](Lab5_Objects_and_features/Lab5_Objects_and_features.ipynb) | Objects and features | Shape and texture features (GLCM), Hough lines/circles, Harris corners |
| [Lab 6](Lab6_Open_project/Lab6_Open_project.ipynb) | Open project | Complete image-analysis pipeline: loading, calibration, segmentation, measurement, checks and limits |

## Data

The `data/` folder contains files used by the notebooks:

- `anatomical.nii` — NIfTI volume (Lab 1)
- `brodatz.pgm` — mosaic of Brodatz textures (Lab 5)
- `cameraman.pgm`, `cameraman.png`, `pyr.png` — additional sample images

Some exercises also use images bundled with `scikit-image` (`data.camera()`, `data.coins()`, `data.immunohistochemistry()`, …) and the sample DICOM file provided by `pydicom`.

## Setup and usage

Install the Python dependencies and start Jupyter:

```bash
python -m pip install numpy scipy matplotlib scikit-image pydicom nibabel jupyterlab
jupyter lab
```

Open a notebook **from its own lab folder**: the notebooks refer to shared data as `Path('../data')`, so running them from the repository root would break those paths. Run the cells in order; several exercises build on earlier results.

## To hand in

Each lab notebook ends with a "To hand in" section listing the answers, measurements or project report expected for that exercise.
