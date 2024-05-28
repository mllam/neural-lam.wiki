Neural-lam roadmap proposal
This roadmap is in rapid development, if you have carried out development on neural-lam and would like to contribute to a common community fork please add your name and email address and comment below

Leif Denby, [lcd@dmi.dk](mailto:lcd@dmi.dk) (@leifdenby github)
Simon Adamov, [simon.adamov@meteoswiss.ch](mailto:simon.adamov@meteoswiss.ch) (@sadamov)
Kasper Hintz, [kah@dmi.dk](mailto:kah@dmi.dk) (@khintz)
Simon Kamuk Christiansen, [skc@dmi.dk](mailto:skc@dmi.dk) (@SKamuk)

Table of contents:
[v0.2.0](https://docs.google.com/document/d/1csgMjyuE1Up2m262e-N7qMPmNJ-zHLguGyrgvnjTuBE/edit#heading=h.o1n24y7qhfro)
[v0.3.0](https://docs.google.com/document/d/1csgMjyuE1Up2m262e-N7qMPmNJ-zHLguGyrgvnjTuBE/edit#heading=h.xo7g026jx3pe)
[Other issues](https://docs.google.com/document/d/1csgMjyuE1Up2m262e-N7qMPmNJ-zHLguGyrgvnjTuBE/edit#heading=h.wsu1agp6sud8)
Legend: completed, ongoing
v0.2.0
Overall aim: set up repository and codebase to allow for collaboration. No new functionality
add a changelog
what: add a CHANGELOG.MD to root of repository so that we can communicate with each other and the outside world what has changed in the code
why: human understandable changes over time, grouping changes (add features, changed functionality, bugfixes, etc) - please read[ https://keepachangelog.com/en/1.0.0/](https://keepachangelog.com/en/1.0.0/)
who: leifdenby
PR: https://github.com/joeloskarsson/neural-lam/pull/28
add PR template
what: ensure that we know for each contribution what the changes are
why: having a template will ensure
Who: leifdenby
turn repository fully into package
what: move all *.py into neulam_lam folder, replace absolute imports by relative
why: all file in source folder enables installation of code as package (this is how) python packages are organised. absolute imports should not be used inside package (PEP)
who: leifdenby
In-support: leifdenby, khintz
simplify pre-commit configuration and ci/cd use
what: pin linter versions in pre-commit config, use github action for running pre-commit
why: without pinning versions we rely on each user installing correct version manually, ci/cd setup currently is less maintainable because we install pre-commit etc manually rather than using community github action
who: leifdenby
Issue: https://github.com/joeloskarsson/neural-lam/pull/29
In-support: leifdenby,
Replace neural_lam/constants.py with yaml-config file that is loaded into WeatherDataset attribute
What: currently constants.py is referenced many places in the code, but the definitions in here are actually specific to the dataset. We should generalise this so that constants can be defined for each dataset
Why: want to be tied
Who: sadamov, review: thomas (Ireland), leif
Issue:
https://github.com/mllam/neural-lam/pull/31
Trello cards:


add tests for WeatherDataset(pytorch.Dataset)
What: add test that ensures WeatherDataset can be initiated and that return items have the correct shape
Why: currently the way that WeatherDataset is stored and what is returned is written in comments, but that doesn’t check execution
Who: SimonKamuk, leifdenby
Issue: https://github.com/mllam/neural-lam/issues/30
Relevant code:
Test for MEPS: https://github.com/leifdenby/neural-lam/blob/mllam-dataloader/tests/test_mllam_dataset.py#L78
handle package dependencies in pyproject.toml instead of requirements.txt
what: put all dependencies in pyproject.toml with pdm and sync pyproject.toml to requirements.txt for pip-based installs
why: handling dependencies by manually keeping requirements.txt updated is tedious and errorprone task, requirements.txt don't fully describe a package (version, description) and are therefore no longer the recommended way of defining python packages.
who: leifdenby
Pull-request:
https://github.com/mllam/neural-lam/pull/32
v0.3.0
Aim: training based on general zarr-datasets with ability to experiment with the graph architecture used

Reading training data from zarr-files
What: replace npy-file based trianing datasets of v0.1.0 neural-lam and dataset-specific things are stored in neural_lam/constants.py with a zarr-based datasets that are self-contained
Should we completely replace the existing WeatherDataset? I would prefer making a class for say NumpyWeatherDataset
Why: need to be able to support more than just MEPS dataset so code needs to be made more flexible on what can be read into neural-lam
Who: sadamov and leifdenby ?
Issues:
https://github.com/joeloskarsson/neural-lam/issues/23
https://github.com/joeloskarsson/neural-lam/issues/24 
https://github.com/joeloskarsson/neural-lam/issues/25 
Relevant code:
https://github.com/mllam/mllam-data-prep
https://github.com/joeloskarsson/neural-lam/tree/feature_dataset_yaml 
Generalise graph-construction to allow creation of novel graphs on arbitrary LAM domains
What: make easier to experiment graph construction that works on multiple input datasets
Why: the current graph construction code in neural-lam has two types of graph architecture that can be created (“hierarchical” and GraphCast-LAM), but to experiment with different approaches for creating the g2m, m2m and m2g connections this code needs modularising. This is what `weather-model-graphs` sets out to achieve (by refactoring the current graph-generation code in neural-lam)
Who: leifdenby, …
Issues: 
[Separate MLP for encoding boundary input to hidden representation](https://trello.com/c/rNWYoBGQ/19-separate-mlp-for-encoding-boundary-input-to-hidden-representation)
Relevant code:
https://github.com/mllam/weather-model-graphs - external tool for creating, visualising and writing graphs for data-driven weather models
Other issues
improved support for multi GPU training


What: Make sure that Neural-LAM is ready for multi-node training


Why: The training of high-res 4D weather models takes a long time and requires a lot of virtual memory. Using DDP and Pytorch-Lightning, this functionality can easily be provided for various HPC systems. Model training and statistics calculations are the obvious tasks that benefit from running on many GPUs in parallel. The choice to use SLURM seemed obvious, but maybe the issues below should also cover other schedulers?
who: sadamov
issues:[ https://github.com/joeloskarsson/neural-lam/pull/26](https://github.com/joeloskarsson/neural-lam/pull/26),[ https://github.com/joeloskarsson/neural-lam/pull/22](https://github.com/joeloskarsson/neural-lam/pull/22),[ https://github.com/joeloskarsson/neural-lam/pull/16](https://github.com/joeloskarsson/neural-lam/pull/16),[ https://github.com/joeloskarsson/neural-lam/pull/17](https://github.com/joeloskarsson/neural-lam/pull/17)


Probabilistic model
What: Include latent variable model capable of ensemble forecasting. Best way to do this is to re-structure model class hierarchy into deterministic and probabilistic models
Why: Ensemble forecasting is valuable, need uncertainty in predictions
who: joeloskarsson
Relevant code: In private repository atm. It needs some clean-up before merging, but contact Joel if you want to have a look.


Global forecasting
What: Include features that enable running global forecast models using neural-LAM
Using mesh-graphs from GraphCast code in neural-LAM models
Area-weighted loss functions and metrics
Why: Global forecasting can be viewed as just a special case of the neural-LAM setup (without any boundary forcing). To be able to experiment with models both in a LAM and global setting it would be nice to allow also for global forecasting using the same codebase. 
who: joeloskarsson
Relevant code: In private repository atm. It needs some clean-up before merging, but contact Joel if you want to have a look.


Simplified plotting for atmospheric case studies
What: Make it easier to generate a NeuralLAM forecast for a specific datetime in the test dataset and plot it + animate it.
Why: Often in atmospheric research we are interested in a specific event over a specific region. Using the newly introduced [batch_times](https://github.com/joeloskarsson/neural-lam/issues/24) and the feature requests listed below, it would become straightforward to plot such forecasts efficiently.
Who: ?
Relevant code:
https://github.com/joeloskarsson/neural-lam/issues/18
https://github.com/joeloskarsson/neural-lam/issues/20 
https://github.com/joeloskarsson/neural-lam/issues/21