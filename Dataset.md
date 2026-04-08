
## Overview

MeshFL is demonstrated using the **Mindboggle dataset** (Klein & Tourville, 2012), a widely used neuroimaging dataset for brain segmentation tasks.

---

## Dataset Description

- **Dataset:** Mindboggle
- **Modality:** 3D Brain MRI
- **Task:** Gray Matter (GM) and White Matter (WM) segmentation
- **Number of samples:** 15 MRI volumes

Each sample includes:
- MRI scan (NIfTI format)
- Corresponding segmentation labels

---

## Labels

The segmentation task includes three classes:
- 0: Background
- 1: Gray Matter (GM)
- 2: White Matter (WM)

---

## Usage in MeshFL

The dataset is distributed across multiple sites to simulate a decentralized (federated) setting:

- Each site trains locally on its subset of data
- Model updates (gradients) are shared
- No raw MRI data is exchanged between sites

This setup reflects real-world constraints in medical imaging, where data sharing is limited by privacy and governance.

---

## Data Access

The dataset used in the examples is provided via **Git LFS**.

### To download:

```bash
git lfs install
git lfs pull


## Implementation Notes

### Label Normalization

The ground truth (GT) labels in the dataset are initially normalized to the range:

- `[0.0, 0.5, 1.0]`

Before training, they are transformed into integer class labels:

```python
labels = (labels * 2).round().long()