We use [GitHub Actions](https://github.com/features/actions) to automatically run our tests whenever code is pushed to the repository or a Pull Request is opened. This ensures that the codebase remains stable and that new contributions meet our quality standards before being merged.

``` 
MeshFL/
  ├─ app/
  │   └─ code/
  │       └─ executor/
  │       |    ├─ meshnet_executor.py
  │       |    ├─ meshnet.py
  │       |    ├─ loader.py
  │       |    ├─ dist.py
  │       |    ├─ dice.py
  │       |    └─ paths.py
  |       |
  │       └─ aggregator/
  │       |    └─ gradient_aggregator.py
  |       |
  │       └─ workflow/
  │           └─ gradient_aggregation_workflow.py
  |
  ├─ tests/
  │   ├─ test_meshnet_executor.py
  │   ├─ test_meshnet.py
  │   ├─ test_loader.py
  │   ├─ test_dist.py
  │   ├─ test_dice.py
  │   └─ test_paths.py
  │   └─ test_gradient_aggregation_workflow.py
  │   └─ test_gradient_aggregator.py
  |   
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
    strategy:
      matrix:
        python-version: [3.8]

    steps:
      - name: Check out the repository
        uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: ${{ matrix.python-version }}

      - name: Cache pip dependencies
        uses: actions/cache@v3
        with:
          path: ~/.cache/pip
          key: ${{ runner.os }}-pip-${{ hashFiles('requirements.txt', 'requirements-dev.txt') }}
          restore-keys: |
            ${{ runner.os }}-pip-

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install -r requirements-dev.txt

      - name: Set PYTHONPATH
        run: echo "PYTHONPATH=${PYTHONPATH}:$(pwd)" >> $GITHUB_ENV

      - name: Run tests with pytest
        run: pytest

``` 

We testing here for Python (v3.8), caching also can be used to speedup the testing with next push or PR. 

### Example of Successful Test Run

Below is a run showing that all tests passed successfully (screenshot from the GitHub Actions log):

![Screenshot 2025-02-10 at 16-25-19 Add testing file · Mmasoud1_MeshFL@3f9a6e2](https://github.com/user-attachments/assets/3fb55475-8d3c-4614-afad-106b73b7c9e7)

To view the full Actions history, visit our [Actions tab](https://github.com/Mmasoud1/MeshFL/actions/runs/13238313243/job/36947865808).