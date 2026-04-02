In MeshFL, training is performed using federated learning rounds. Each round consists of:

1. Local training on each site
2. Gradient sharing and aggregation
3. Model update

### Important Design Detail

In the current MeshFL implementation:

- Each **round corresponds to exactly one local training epoch**
- The executor does **one full pass over the dataset per round**
- The variable `total_epochs` is used for:
  - logging
  - learning rate scheduling
  - checkpointing

However, `total_epochs` does **not** represent multiple local epochs per round.

### Critical Requirement

To ensure correct and stable training behavior,**num_rounds** in **gradient_aggregation_workflow.py** must equal **self.total_epochs** in **meshnet_executor.py**:  

```python
num_rounds = N
self.total_epochs = N
```

so that:

* Each round = one local epoch
* Scheduler and logging remain consistent
* Training behaves as expected