## Getting Started

### 1. Clone the Repository

First, clone the repository from GitHub or the relevant location to your machine:

``` 
git clone https://github.com/Mmasoud1/MeshFL.git

cd MeshFL
```

### 2. Install Git LFS (Required)

This repository uses Git LFS for large files (e.g., Mindboggle dataset).

Install Git LFS:

```
https://git-lfs.github.com/
```

Then run:

```
git lfs install
git lfs pull
```
If skipped, dataset files may not download correctly.




### 2. Check for PyTorch with CUDA Support 

In the terminal, check if CUDA and torch is installed :
```
nvcc --version

python -c "import torch; print(torch.cuda.is_available())"
```

This should return true. 


### 3. Install nvflare

```
pip install nvflare==2.4.0
```

Recommended: 
```
pip install numpy==1.22.0

pip install pandas==2.0.3
```

### 4. Set Required Environment Variables

```
export PYTHONPATH=$PYTHONPATH:[path to this dir]/app/code/

export NVFLARE_POC_WORKSPACE=[path to this dir]/poc-workspace/
```


### 5. Run nvflare simulator
```
nvflare simulator -c site1,site2 ./jobs/job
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