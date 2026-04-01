### CUDA Out of Memory (OOM)

If you encounter errors such as:
```bash
RuntimeError: CUDA out of memory
``` 

this may be caused by memory fragmentation rather than total GPU usage.

#### Solution: Enable expandable segments

MeshFL includes an optional setting to improve memory allocation:

```bash
export MESHFL_EXPANDABLE_SEGMENTS=1
```