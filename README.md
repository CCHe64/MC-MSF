# MC-MSF

**Multichannel-Based Multiview Shallow Fusion** for univariate time series classification.

Changchun He, Xin Huo, Yuchen Jiang, and Chao Zhu. *IEEE Transactions on Systems, Man, and Cybernetics: Systems*, 55(6), 4052–4063, 2025. [Paper](https://doi.org/10.1109/TSMC.2025.3548662)

## Method

1. MC-MSF derives nine channels from each input series and applies a shared MiniRocket transform to extract proportion-of-positive-values features.
2. It groups convolution features into three views and fuses them using adaptive power transformations and linear discriminant analysis.
3. Seven ridge classifiers fit on the resulting feature sets and combine their predictions by hard voting.

## Repository files

| File | Purpose |
| --- | --- |
| [MC-MSF.ipynb](MC-MSF.ipynb) | aeon-style `MCMSFClassifier` implementation with a Numba-accelerated Hilbert transform and an ArrowHead example. |

## Quick start

Clone the repository and install the dependencies in the Python 3.10 environment used by Jupyter.

~~~bash
git clone https://github.com/CCHe64/MC-MSF.git
cd MC-MSF
python -m pip install notebook "numpy==1.24.4" "scipy==1.9.1" "scikit-learn==1.0.2" "numba==0.58.1" "aeon==0.8.1" "pandas==1.5.3"
jupyter notebook MC-MSF.ipynb
~~~

Run the notebook in order. The example fits `MCMSFClassifier(random_state=0)` on the predefined ArrowHead training split and reports test accuracy. The first run includes Numba compilation.

The classifier accepts finite, equal-length univariate series with at least nine time points. Supply arrays of shape `(n_cases, 1, n_timepoints)` or `(n_cases, n_timepoints)` and one label per series. Set `store_intermediates=True` to inspect the channels, fused features and per-view predictions.

## Benchmark results

The figure compares MC-MSF with representative convolution-based classifiers on 85 UCR datasets.

![Critical difference diagram comparing MC-MSF with convolution-based classifiers on 85 UCR datasets](https://github.com/user-attachments/assets/96595c6d-cd61-4205-abbd-88d2a3ae5f97)

## Citation

~~~bibtex
@article{he2025mcmsf,
  author  = {He, Changchun and Huo, Xin and Jiang, Yuchen and Zhu, Chao},
  title   = {Multichannel-Based Multiview Shallow Fusion for Time Series Classification and Its Application in Fault Diagnosis},
  journal = {IEEE Transactions on Systems, Man, and Cybernetics: Systems},
  year    = {2025},
  volume  = {55},
  number  = {6},
  pages   = {4052--4063},
  doi     = {10.1109/TSMC.2025.3548662}
}
~~~
