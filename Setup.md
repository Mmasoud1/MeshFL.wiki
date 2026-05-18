## Getting Started

### Supported Operating Systems

MeshFL relies on NVFlare, which requires a Unix-based environment.

#### Supported and Tested:
- Linux (recommended)

#### Expected to Work (not explicitly tested in this release):
- macOS
- Windows via WSL (Windows Subsystem for Linux)

#### Not supported:
- Native Windows Python environment

> Note:
> Running MeshFL directly in Windows (PowerShell or Command Prompt) is not supported due to NVFlare dependencies (e.g., the `resource` module, which is Unix-only).

If you are using Windows, it is recommended to install WSL:
https://learn.microsoft.com/en-us/windows/wsl/install

### 1. Clone the Repository

First, clone the repository from GitHub or the relevant location to your machine:

``` 
git clone https://github.com/Mmasoud1/MeshFL.git

cd MeshFL
```

### 2. Install Git LFS (Required)

This repository uses Git LFS for large files (e.g., Mindboggle dataset).

If Git LFS is installed, files will be downloaded automatically during `git clone`.

If not installed, some files will appear as small pointer files instead of actual data.

Install Git LFS from this link:
https://git-lfs.github.com/


Then run:

```
git lfs install
git lfs pull
```
If skipped, dataset files may not download correctly.

### 3. Create Python Environment (Recommended)

#### Important:
> Use Python 3.8–3.10 (Python 3.9 recommended), NVFlare 2.4.0 is not compatible with Python 3.11+


#### Linux / macOS (or WSL)
```
python3.9 -m venv .venv
source .venv/bin/activate
python --version
```

### 4. Upgrade pip
```
python -m pip install --upgrade pip setuptools wheel
```

### 5. Install Dependencies

Install required packages:
```
pip install -r requirements.txt
```

Optional (for development/testing):

```
pip install -r requirements-dev.txt
```

#### 5.1 Verify Installation (Recommended)

```
python -c "import torch; import nibabel; import pandas; import nvflare; print('All imports successful')"
```
> Note:
> If nvflare fails to import on OS, ensure you are using Linux (Verified), macOS, or WSL.

### 6. Check for PyTorch with CUDA Support 

In the terminal, check if CUDA and torch is installed:
```
nvcc --version

python -c "import torch; print(torch.cuda.is_available())"
```

This should return true. 

> Note:
> CUDA is highly recommended. MeshFL can run on CPU but will be slow without CUDA and GPU. 

> Some newer NVIDIA GPUs may require a newer PyTorch/CUDA build than the pinned version in `requirements.txt` (e.g., PyTorch 2.8.0 + CUDA 12.8).

### 7. Set Required Environment Variables

#### Linux / macOS (or WSL)
```
export PYTHONPATH=$PYTHONPATH:$(pwd)/app/code
export NVFLARE_POC_WORKSPACE=$(pwd)/poc-workspace
```
> Note:
> These variables must be set in every new terminal session.

### 8. Run nvflare simulator
```
nvflare simulator -c site-1,site-2 ./jobs/job
```
OR
```
nvflare simulator -w ./simulator_workspace -n 2 -t 2 ./jobs/job
```
> where:
> n 2 → create 2 clients automatically, 
> t 2 → use 2 threads, 
> w → workspace path


#### 8.1 Expected Output

After running, you should see:

* Training logs printed in the console
* Logs saved per site
* Model checkpoints generated

Example output:
```
Epoch [10/350], Train Loss: 0.4622, Val Loss: 0.4067, Train Dice: 0.6532, Val Dice: 0.6398
```
#### 8.2 Where Results Are Stored
```
simulator_workspace/simulate_job/
```
**Key files:**

* app_site-*/meshnet_executor.log → training logs
* test_output/.../model_epoch_X.pth → saved models
<br>

### Resource note:

> The full MeshFL simulation with 256×256×256 MRI volumes is memory-intensive.

> On laptops or low-memory machines, the simulator may terminate due to insufficient RAM/VRAM, especially when running multiple clients in parallel.

> For reliable execution, a GPU-enabled workstation with large memory or cluster environment is recommended.
<br>

#### Optional GPU Memory Configuration

In some environments (e.g., Colab or limited GPU memory), PyTorch may raise CUDA out-of-memory errors due to memory fragmentation.

MeshFL supports an optional setting to improve memory handling:

```bash
export MESHFL_EXPANDABLE_SEGMENTS=1
