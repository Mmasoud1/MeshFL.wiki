## Getting Started

### Supported Operating Systems

MeshFL relies on NVFlare, which requires a Unix-based environment.

#### Supported:
- Linux (recommended)
- macOS
- Windows via WSL (Windows Subsystem for Linux)

#### Not supported:
- Native Windows Python environment

> Note:
> Running MeshFL directly in Windows (PowerShell or Command Prompt) is not supported due to NVFlare dependencies (e.g., the `resource` module, which is Unix-only).

If you are using Windows, please install WSL:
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
Use Python 3.8, 3.9 (Recommended), or 3.10 (NVFlare 2.4.0 is not compatible with Python 3.11+)

#### Windows (PowerShell)

```
py -3.10 -m venv .venv
.\.venv\Scripts\Activate.ps1
python --version
```

If activation is blocked with Windows, try this command first:
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```
Then activate again:
```
.\.venv\Scripts\Activate.ps1
```

####  Windows (Command Prompt)
```
py -3.10 -m venv .venv
.venv\Scripts\activate
python --version
```

#### Linux / macOS
```
python3.10 -m venv .venv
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

Optional (for testing):

```
pip install -r requirements-dev.txt
```

### 6. Check for PyTorch with CUDA Support 

In the terminal, check if CUDA and torch is installed:
```
nvcc --version

python -c "import torch; print(torch.cuda.is_available())"
```

This should return true. 


### 7. Set Required Environment Variables

#### Windows (PowerShell)
```
$env:PYTHONPATH = "$env:PYTHONPATH;$PWD\app\code"
$env:NVFLARE_POC_WORKSPACE = "$PWD\poc-workspace"
```
#### Windows (Command Prompt)
```
set PYTHONPATH=%PYTHONPATH%;%cd%\app\code
set NVFLARE_POC_WORKSPACE=%cd%\poc-workspace
```
#### Linux / macOS
```
export PYTHONPATH=$PYTHONPATH:$(pwd)/app/code
export NVFLARE_POC_WORKSPACE=$(pwd)/poc-workspace
```

### 8. Run nvflare simulator
```
nvflare simulator -c site-1,site-2 ./jobs/job
```
<br>
<br>
<br>
<br>

### Optional
To create Python environment and install above packages with it: 
```
$ which python3
/sysapps/ubuntu-applications/python/Python-3.9.9/Build/bin/python3

# create a virtual environment
$ mkdir -p /data/users*/<your directory>/<name of env>
$ python -m <name of env> /data/users*/<your directory>/<name of env>

# activate the environment
$ source /data/users*/<your directory>/<name of env>/venv/bin/activate

# run Python
$ python --version
```