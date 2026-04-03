## Overview

This [demo](Examples/MeshFL_Demo.ipynb) and [Colab version](https://colab.research.google.com/drive/18xjmBMR7EhuFVyhqhHuoGoCLJUuCwUA2?usp=sharing) provides a complete walkthrough of decentralized training and inference using MeshFL for 3D MRI segmentation.

It demonstrates:
- Federated (decentralized) training across multiple sites
- Training convergence behavior (Loss and Dice)
- Learning rate scheduling
- Final segmentation output on MRI data

The goal is to show that MeshFL achieves stable and meaningful learning without centralizing data.

---

## Training Configuration

- Training rounds (epochs): **150**
- Batch size: **1**
- Multi-site decentralized setup

### Note on Performance

This demo uses **150 training rounds** for efficiency.

Increasing the number of rounds (e.g., **300–350**) typically results in:
- Higher Dice scores (often exceeding **0.93**)
- More stable convergence

---

## Training Behavior

<img width="530" height="606" alt="image" src="https://github.com/user-attachments/assets/0302d56e-09ee-45a7-bf16-c5c2222acdb7" />


In decentralized training with small datasets:

- Loss decreases steadily over time
- Dice score increases as the model learns
- Minor fluctuations are expected due to:
  - small batch size
  - distributed data across sites

We focus on overall trends rather than per-epoch noise.

---
<img width="547" height="301" alt="image" src="https://github.com/user-attachments/assets/8fbf15c3-a7d2-4054-8cc1-04fb83447339" />


The Demo plots illustrate:

- Train Loss convergence
- Train Dice improvement
- Learning rate schedule

Observations:
- Consistent loss reduction across sites
- Dice scores improve steadily
- Similar trends across sites indicate stable aggregation

---

## Inference and Visualization

A trained model is applied to a [sample](https://github.com/Mmasoud1/MeshFL/tree/main/test_data/site-1) MRI volume.

We visualize:
- Input MRI slice
- Predicted segmentations at different checkpoints during the training
- Overlay of segmentation on MRI

---
<img width="1017" height="579" alt="image" src="https://github.com/user-attachments/assets/f639e19e-c80b-43ed-8d74-fcd56a8ae3da" />

## Final Segmentation Result

- The model successfully identifies anatomical regions after 150 rounds with possibility to improve with increasing further the number of rounds. 
- Segmentation boundaries align with structural features
- Overlay confirms spatial consistency

This demonstrates that MeshFL produces meaningful segmentation in a decentralized setting.

---

## Notes

- Dataset is intentionally small for demonstration
- Validation curves may appear noisy due to:
  - batch size of 1
  - limited samples per site
- Despite this, overall trends confirm stable learning

---

## Key Takeaways

- MeshFL enables decentralized training without data sharing
- Training is stable across multiple sites
- The model achieves meaningful segmentation performance
- Performance improves further with longer training