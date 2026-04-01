## Overview

After running a MeshFL simulation, the system produces:

* training logs per site
* saved model checkpoints
* a structured simulation workspace

These outputs allow users to monitor training progress, verify correctness, and debug issues.

### Output Directory Structure

After execution, results are stored under:
``` 
simulator_workspace/simulate_job/
``` 
Typical structure:
``` 
simulate_job/
├── app_server/
├── app_site-1/
│   ├── config/
│   ├── log.txt
│   ├── meshnet_executor.log
├── app_site-2/
│   ├── config/
│   ├── log.txt
│   ├── meshnet_executor.log
├── pool_stats/
``` 

### 1.Training Logs (Per Site)

Each site produces a detailed log file:
``` 
app_site-*/meshnet_executor.log
``` 
**These logs include:**

* Training and validation loss
* Dice scores
* Learning rate
* Epoch and round progression
* Federated learning events

### 2. Model Checkpoints

Model weights are saved periodically during training:

test_output/simulate_job/site-1/model_epoch_X.pth

Example:
``` 
model_epoch_5.pth
model_epoch_9.pth
``` 
These files can be used for:

* Evaluation
* Inference
* Resuming training

### Example Training Output

Excerpt from site-1 meshnet_executor.log:
``` 
2026-04-01 00:34:54,829 - INFO - Loaded initial weights from file for this site.
2026-04-01 00:34:55,490 - INFO - Loaded split file. Subset 'train' has 11 samples.
2026-04-01 00:34:55,631 - INFO - Loaded split file. Subset 'train' has 11 samples.
2026-04-01 00:34:55,764 - INFO - Loaded split file. Subset 'valid' has 2 samples.
2026-04-01 00:34:55,908 - INFO - Loaded split file. Subset 'test' has 2 samples.
2026-04-01 00:34:55,909 - INFO - Data loader initialized for site site-1
2026-04-01 00:34:55,909 - INFO - Train size :11 samples, Valid size: 2 samples
2026-04-01 00:34:55,909 - INFO - Total epochs: 10, Total iterations: 110, lr: 0.0005
2026-04-01 00:34:55,909 - INFO - site-1-train_and_get_gradients called 
2026-04-01 00:34:57,828 - INFO - Training image shape: torch.Size([1, 256, 256, 256])
2026-04-01 00:34:57,829 - INFO - Training label shape: torch.Size([1, 256, 256, 256])
2026-04-01 00:34:57,829 - INFO - Training output shape: torch.Size([1, 3, 256, 256, 256])
2026-04-01 00:34:58,442 - INFO - Unique values in training GT label: [0.0, 0.5, 1.0]
2026-04-01 00:34:58,442 - INFO - Unique values in training sequeezed long scaled labels: [0, 1, 2]
2026-04-01 00:35:31,390 - INFO - site-1 - Epoch [1/10],   Train Loss: 1.5513, Val Loss: 1.0877,   Train Dice: 0.3117,   Val Dice: 0.4112, lr: 0.004949
2026-04-01 00:35:31,391 - INFO - site-1 Preparing payload after epoch 0
2026-04-01 00:35:33,440 - INFO - site-1-accept_aggregated_gradients called 
2026-04-01 00:35:33,446 - INFO - site-1 Aggregated gradients applied to the model.
2026-04-01 00:35:33,452 - INFO - Model saved at /content/MeshFL/test_output/simulate_job/site-1/model_epoch_0.pth
2026-04-01 00:35:35,469 - INFO - site-1-train_and_get_gradients called 
2026-04-01 00:36:09,617 - INFO - site-1 - Epoch [2/10],   Train Loss: 0.9015, Val Loss: 0.9274,   Train Dice: 0.4692,   Val Dice: 0.4373, lr: 0.004394
2026-04-01 00:36:09,617 - INFO - site-1 Preparing payload after epoch 1
2026-04-01 00:36:11,703 - INFO - site-1-accept_aggregated_gradients called 
2026-04-01 00:36:11,707 - INFO - site-1 Aggregated gradients applied to the model.
2026-04-01 00:36:13,726 - INFO - site-1-train_and_get_gradients called 
2026-04-01 00:36:47,869 - INFO - site-1 - Epoch [3/10],   Train Loss: 0.7242, Val Loss: 0.6208,   Train Dice: 0.5715,   Val Dice: 0.5711, lr: 0.003838
2026-04-01 00:36:47,869 - INFO - site-1 Preparing payload after epoch 2
2026-04-01 00:36:49,924 - INFO - site-1-accept_aggregated_gradients called 
2026-04-01 00:36:49,928 - INFO - site-1 Aggregated gradients applied to the model.
2026-04-01 00:36:49,933 - INFO - Model saved at /content/MeshFL/test_output/simulate_job/site-1/model_epoch_2.pth
2026-04-01 00:36:51,951 - INFO - site-1-train_and_get_gradients called 
2026-04-01 00:37:26,276 - INFO - site-1 - Epoch [4/10],   Train Loss: 0.6459, Val Loss: 0.5161,   Train Dice: 0.5749,   Val Dice: 0.5738, lr: 0.003283
2026-04-01 00:37:26,277 - INFO - site-1 Preparing payload after epoch 3
``` 
https://github.com/Mmasoud1/MeshFL/blob/main/simulator_workspace/simulate_job/app_site-1/meshnet_executor.log


## Federated Learning Events

The logs also capture key federated learning steps:
```
accept_aggregated_gradients called
Aggregated gradients applied to the model
train_and_get_gradients called
```
These indicate:

* Server aggregation has completed
* Gradients are applied locally
* A new training round begins