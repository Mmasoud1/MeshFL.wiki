We use [GitHub Actions](https://github.com/features/actions) to automatically run our tests whenever code is pushed to the repository or a Pull Request is opened. This ensures that the codebase remains stable and that new contributions meet our quality standards before being merged.

``` 
MeshFL/
  ├─ app/
  │   └─ code/
  │       └─ executor/
  │           ├─ meshnet_executor.py
  │           ├─ meshnet.py
  │           ├─ loader.py
  │           ├─ dist.py
  │           ├─ dice.py
  │           └─ paths.py
  ├─ tests/
  │   ├─ test_meshnet_executor.py
  │   ├─ test_meshnet.py
  │   ├─ test_loader.py
  │   ├─ test_dist.py
  │   ├─ test_dice.py
  │   └─ test_paths.py
  ├─ requirements.txt
  └─ ...

``` 

###  Workflow Configuration
Below is a snippet of our pytest.yml workflow file located in .github/workflows/pytest.yml within the repository:


``` 
name: Run Tests with pytest

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Check out the repository
        uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: 3.8

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run tests with pytest
        run: pytest

``` 

We testing here for Python (v3.8), caching also can be used to speedup the testing with next push or PR. 

### Example of Successful Test Run

Below is a run showing that all tests passed successfully (screenshot from the GitHub Actions log):

![Screenshot 2025-02-10 at 02-53-18 Fix testing path · Mmasoud1_MeshFL@60d120f](https://github.com/user-attachments/assets/294692df-9a5a-4c04-ba5a-712dbb3415c5)


To view the full Actions history, visit our [Actions tab](https://github.com/Mmasoud1/MeshFL/actions/runs/13236052177/job/36941046045).