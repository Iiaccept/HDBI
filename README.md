# HDBI

This repository contains the code and benchmark datasets for HDBI, a higher-order dynamic disentangled framework for predicting ncRNA-drug resistance associations.


## Environment

The experiments in our study were run with:

- Python 3.8
- PyTorch 2.4.1
- CUDA 11.8
- NumPy
- SciPy
- scikit-learn
- matplotlib
- tqdm
- torch-geometric

A typical installation workflow is:

```bash
conda create -n hdbi python=3.8 -y
conda activate hdbi
pip install numpy scipy scikit-learn matplotlib tqdm
pip install torch==2.4.1
pip install torch-geometric
```

Please install a PyTorch build that matches your local CUDA version.

## Data preparation

The scripts in `code/main.py` and `code/main2.py` use relative paths and expect the benchmark folders to be placed **inside the `code/` directory** with the following names:

- `ncRNADRUG(599,91)` for Dataset 1
- `ncRNADRUG(249,62)` for Dataset 2

Before running the code, copy the provided dataset folders into `code/` and rename them as follows.

## Running the model

### Dataset 1

```bash
cd HDISBJU-main/code
python main.py
```

### Dataset 2

```bash
cd HDISBJU-main/code
python main2.py
```

## Output

At the end of each run, the script reports:

- AUC
- AUPR
- Precision
- Recall
- F1-score
- Accuracy
- MCC

in the form of averaged cross-validation performance.

## Notes

- `main.py` corresponds to Dataset 1 and `main2.py` corresponds to Dataset 2.
- The current uploaded code reproduces the main benchmark setting used in the manuscript.
- If you would like to evaluate additional settings such as 10-fold cross-validation, please modify the fold setting in the corresponding script before running.

## Citation

If you use this code or dataset, please cite the corresponding paper describing HDBI.
