# Neural-lam Roadmap Proposal

This roadmap is in rapid development. If you have carried out development on
neural-lam and would like to contribute to a common community fork, please add
your name and email address and comment below.

- Leif Denby, [lcd@dmi.dk](mailto:lcd@dmi.dk) (@leifdenby github)
- Simon Adamov, [simon.adamov@meteoswiss.ch](mailto:simon.adamov@meteoswiss.ch)
  (@sadamov)
- Kasper Hintz, [kah@dmi.dk](mailto:kah@dmi.dk) (@khintz)
- Simon Kamuk Christiansen, [skc@dmi.dk](mailto:skc@dmi.dk) (@SKamuk)
- Joel Oskarsson, [joel.oskarsson@liu.se](mailto:joel.oskarsson@liu.se) (@joeloskarsson)

## Table of Contents

- [v0.2.0](#v020)
- [v0.3.0](#v030)
- [Other Issues](#other-issues)

**Legend:** completed, ongoing

## v0.2.0

**Overall aim:** Set up repository and codebase to allow for collaboration. No
new functionality.

### Add a Changelog

- [x] **What:** Add a `CHANGELOG.MD` to the root of the repository to communicate
  changes in the code.
    - **Why:** Human understandable changes over time, grouping changes (add
      features, changed functionality, bugfixes, etc). Please read
      [https://keepachangelog.com/en/1.0.0/](https://keepachangelog.com/en/1.0.0/)
    - **Who:** leifdenby
    - **PR:**
      [https://github.com/joeloskarsson/neural-lam/pull/28](https://github.com/joeloskarsson/neural-lam/pull/28)

### Add PR Template

- [ ] **What:** Ensure that we know for each contribution what the changes are.
    - **Why:** Having a template will ensure clarity.
    - **Who:** leifdenby

### Turn Repository Fully into Package

- [ ] **What:** Move all `*.py` into `neulam_lam` folder, replace absolute imports
  by relative.
    - **Why:** All files in source folder enable installation of code as package
      (this is how Python packages are organized). Absolute imports should not be
      used inside package (PEP).
    - **Who:** leifdenby
    - **In-support:** leifdenby, khintz

### Simplify Pre-commit Configuration and CI/CD Use

- [ ] **What:** Pin linter versions in pre-commit config, use GitHub action for
  running pre-commit.
    - **Why:** Without pinning versions, we rely on each user installing the correct
      version manually. CI/CD setup currently is less maintainable because we
      install pre-commit etc manually rather than using community GitHub action.
    - **Who:** leifdenby
    - **Issue:**
      [https://github.com/joeloskarsson/neural-lam/pull/29](https://github.com/joeloskarsson/neural-lam/pull/29)
    - **In-support:** leifdenby

### Replace `neural_lam/constants.py` with YAML-config File

- [ ] **What:** Currently `constants.py` is referenced many places in the code, but
  the definitions in here are actually specific to the dataset. We should
  generalize this so that constants can be defined for each dataset.
    - **Why:** Want to be tied.
    - **Who:** sadamov, review: thomas (Ireland), leif
    - **Issue:**
      [https://github.com/mllam/neural-lam/pull/31](https://github.com/mllam/neural-lam/pull/31)

### Add Tests for `WeatherDataset(pytorch.Dataset)`

- [ ] **What:** Add test that ensures `WeatherDataset` can be initiated and that
  return items have the correct shape.
    - **Why:** Currently the way that `WeatherDataset` is stored and what is
      returned is written in comments, but that doesn't check execution.
    - **Who:** SimonKamuk, leifdenby
    - **Issue:**
      [https://github.com/mllam/neural-lam/issues/30](https://github.com/mllam/neural-lam/issues/30)
    - **Relevant code:** [Test for
      MEPS](https://github.com/leifdenby/neural-lam/blob/mllam-dataloader/tests/test_mllam_dataset.py#L78)

### Handle Package Dependencies in `pyproject.toml` Instead of `requirements.txt`

- [ ] **What:** Put all dependencies in `pyproject.toml` with pdm and sync
  `pyproject.toml` to `requirements.txt` for pip-based installs.
    - **Why:** Handling dependencies by manually keeping `requirements.txt` updated
      is a tedious and error-prone task. `requirements.txt` don't fully describe a
      package (version, description) and are therefore no longer the recommended way
      of defining Python packages.
    - **Who:** leifdenby
    - **Pull-request:**
      [https://github.com/mllam/neural-lam/pull/32](https://github.com/mllam/neural-lam/pull/32)

## v0.3.0

**Aim:** Training based on general zarr-datasets with ability to experiment with
the graph architecture used.

### Reading Training Data from Zarr-files

- [ ] **What:** Replace npy-file based training datasets of v0.1.0 neural-lam and
  dataset-specific things stored in `neural_lam/constants.py` with zarr-based
  datasets that are self-contained. Should we completely replace the existing
  `WeatherDataset`? I would prefer making a class for say `NumpyWeatherDataset`.
    - **Why:** Need to be able to support more than just MEPS dataset so code needs
      to be made more flexible on what can be read into neural-lam.
    - **Who:** sadamov and leifdenby?
    - **Issues:** 
        - [https://github.com/joeloskarsson/neural-lam/issues/23](https://github.com/joeloskarsson/neural-lam/issues/23)
        - [https://github.com/joeloskarsson/neural-lam/issues/24](https://github.com/joeloskarsson/neural-lam/issues/24)
        - [https://github.com/joeloskarsson/neural-lam/issues/25](https://github.com/joeloskarsson/neural-lam/issues/25)
    - **Relevant code:** 
        - [https://github.com/mllam/mllam-data-prep](https://github.com/mllam/mllam-data-prep)
        - [https://github.com/mllam/neural-lam/pull/54](https://github.com/mllam/neural-lam/pull/54)
        - [https://github.com/mllam/neural-lam/pull/66](https://github.com/mllam/neural-lam/pull/66)

### Generalise Graph-construction to Allow Creation of Novel Graphs on Arbitrary LAM Domains

- [ ] **What:** Make it easier to experiment with graph construction that works on
  multiple input datasets.
    - **Why:** The current graph construction code in neural-lam has two types of
      graph architecture that can be created ("hierarchical" and GraphCast-LAM), but
      to experiment with different approaches for creating the g2m, m2m and m2g
      connections this code needs modularising. This is what `weather-model-graphs`
      sets out to achieve (by refactoring the current graph-generation code in
      neural-lam).
    - **Who:** leifdenby, …
    - **Issues:** [Separate MLP for encoding boundary input to hidden
      representation](https://trello.com/c/rNWYoBGQ/19-separate-mlp-for-encoding-boundary-input-to-hidden-representation)
        - https://github.com/mllam/neural-lam/issues/4
    - **Relevant code:**
      [https://github.com/mllam/weather-model-graphs](https://github.com/mllam/weather-model-graphs)
    - external tool for creating, visualising and writing graphs for data-driven
      weather models

## Other Issues

### Improved Support for Multi GPU Training

- [ ] **What:** Make sure that Neural-LAM is ready for multi-node training.
    - **Why:** The training of high-res 4D weather models takes a long time and
      requires a lot of virtual memory. Using DDP and Pytorch-Lightning, this
      functionality can easily be provided for various HPC systems. Model training
      and statistics calculations are the obvious tasks that benefit from running on
      many GPUs in parallel. The choice to use SLURM seemed obvious, but maybe the
      issues below should also cover other schedulers?
    - **Who:** sadamov
    - **Issues:** 
        - [https://github.com/joeloskarsson/neural-lam/pull/26](https://github.com/joeloskarsson/neural-lam/pull/26)
        - [https://github.com/joeloskarsson/neural-lam/pull/22](https://github.com/joeloskarsson/neural-lam/pull/22)
        - [https://github.com/joeloskarsson/neural-lam/pull/16](https://github.com/joeloskarsson/neural-lam/pull/16)
        - [https://github.com/joeloskarsson/neural-lam/pull/17](https://github.com/joeloskarsson/neural-lam/pull/17)

### Probabilistic Model

- [ ] **What:** Include latent variable model capable of ensemble forecasting. Best
  way to do this is to re-structure model class hierarchy into deterministic and
  probabilistic models.
    - **Why:** Ensemble forecasting is valuable, need uncertainty in predictions.
    - **Who:** joeloskarsson
    - **Issue:** https://github.com/mllam/neural-lam/issues/62
    - **Relevant code:** https://github.com/mllam/neural-lam/tree/prob_model_lam

### Global Forecasting

- [ ] **What:** Include features that enable running global forecast models using
  neural-LAM. Using mesh-graphs from GraphCast code in neural-LAM models.
  Area-weighted loss functions and metrics.
    - **Why:** Global forecasting can be viewed as just a special case of the
      neural-LAM setup (without any boundary forcing). To be able to experiment with
      models both in a LAM and global setting it would be nice to allow also for
      global forecasting using the same codebase.
    - **Who:** joeloskarsson
    - **Issue:** https://github.com/mllam/neural-lam/issues/63
    - **Relevant code:** https://github.com/mllam/neural-lam/tree/prob_model_global

### Simplified Plotting for Atmospheric Case Studies

- [ ] **What:** Make it easier to generate a NeuralLAM forecast for a specific
  datetime in the test dataset and plot it + animate it.
    - **Why:** Often in atmospheric research we are interested in a specific event
      over a specific region. Using the newly introduced
      [batch_times](https://github.com/joeloskarsson/neural-lam/issues/24) and the
      feature requests listed below, it would become straightforward to plot such
      forecasts efficiently.
    - **Who:** ?
    - **Relevant code:**
        - [https://github.com/joeloskarsson/neural-lam/issues/18](https://github.com/joeloskarsson/neural-lam/issues/18)
        - [https://github.com/joeloskarsson/neural-lam/issues/20](https://github.com/joeloskarsson/neural-lam/issues/20)
        - [https://github.com/joeloskarsson/neural-lam/issues/21](https://github.com/joeloskarsson/neural-lam/issues/21)

### Model class hierarchy refactoring

- [ ] **What:** Refactor the model class hierarchy to be more understandable and easier to extend with new models.
    - **Why:** Currently the model class hierarchy is confusing and not very modular. Most things are handled by `ARModel`, rather than responsibilities being split up into logical components.
    - **Who:** joeloskarsson
    - **Issue:** https://github.com/mllam/neural-lam/issues/49

### Structured documentation

- [ ] **What:** Set up a more robust and structured documentation solution
    - **Why:** As Neural-LAM grows and we make changes to it there is an increasing need for documentation. Already now the README is quite long, and some things are not that easy to find in it.
    - **Who:** joeloskarsson (?)
    - **Issue:** https://github.com/mllam/neural-lam/issues/61
    - **Relevant code:**
        - https://github.com/mllam/neural-lam/blob/main/docs/notebooks/create_reduced_meps_dataset.ipynb

### General scripts for creating forcing and static features
- [ ] **What:** Generalize scripts for pre-computing forcing and static features
    - **Why:** Currently this is specific for the MEPS area
    - **Who:** sadamov, TomasLandelius
    - **Issue:** https://github.com/mllam/neural-lam/issues/34
    - **Relevant code:**
        - https://github.com/mllam/neural-lam/tree/feature_calculate_forcings
        - https://github.com/mllam/neural-lam/issues/34
        - https://github.com/mllam/neural-lam/pull/57

