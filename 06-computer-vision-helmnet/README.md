# Project 6 — HelmNet: Helmet Detection with Computer Vision

**Problem:** Automatically check whether workers in site images are wearing safety helmets.

**Approach:** Image preprocessing, then four models compared: a simple CNN, VGG-16 as a frozen base, VGG-16 with a feed-forward head, and VGG-16 with a feed-forward head plus data augmentation. All reached about 99%+ validation accuracy.

**Files**
- `helmnet_helmet_detection.ipynb` — analysis and modeling notebook
- `data/Labels_proj.csv` — image labels
- `presentation.pdf` — business presentation

**Note:** The image array (`images_proj.npy`, about 75 MB) is too large for this repo and isn't included.
