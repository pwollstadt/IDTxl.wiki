# Home

Welcome to the IDTxl wiki!

## Installation

<!---
Once you have python3 (version >= 3.4.3) installed from [python.org](https://www.python.org/), you can easily install the latest version of IDTxl from the Python Package Index:

On Linux or OS X:
```shell
pip install idtxl(???)
```

On Windows:
```
python -m pip install idtxl(???)
```
--->

For more details read the [Installation and Requirements](installation_and_requirements.md) page.

## Your first Information Network Inference with IDTxl

You can test your installation of IDTxl and run your first Information Network Inference on a small simulated dataset.

```python
# Import classes
from idtxl.multivariate_te import MultivariateTE
from idtxl.data import Data

# 1) Generate test data
dat = Data()
dat.generate_mute_data(n_samples=1000, n_replications=10)

# 2) Define analysis options
analysis_opts = {'cmi_estimator': 'JidtKraskovCMI'}

# Set up analysis and define lags
network_analysis = MultivariateTE(
        max_lag_sources=5,
        min_lag_sources=1,
        options=analysis_opts)

# Run analysis on whole network
res = network_analysis.analyse_network(dat)

# Set up analysis and define lags
#network_analysis = MultivariateTE()
# Run analysis on whole network
#res = network_analysis.analyse_network(dat, analysis_opts)

# Plot inferred network

```

In order to run a meaningful analysis on your dataset, make sure you understand the key theoretical concepts underlying IDTxl algorithms.

## Theoretical background

Start with a [short theoretical introduction](theoretical_intro.md) before continuing to the tutorial below.

If you are looking for a full and detailed picture of the theoretical background, refer to the [Literature](#literature).

## Tutorials

* [Multivariate Transfer Entropy](tutorial_multivariate_te.md)
    1) Generate test data
        * [The Data Object](tutorial_data_object.md)
    2) Define analysis options
        * [CMI Estimators in IDTxl](tutorial_CMI_estimators.md)
        * [Statistical Significance Tests](tutorial_statistical_significance.md)
        * [Conditioning on specific variables](tutorial_conditioning.md)
        * [Source and Target Lags](tutorial_lags.md)
        * [Single Target _mTE_ analysis](tutorial_analysis_single_target.md)
        * [Network _mTE_ analysis](tutorial_analysis_network.md)
        * [Results Dictionary](tutorial_results_dictionary.md)
        * 
* [Generate Synthetic Test Data](tutorial_synthetic_data.md)
    *

## Documentation

Refer to the [Documentation](http://pwollstadt.github.io/IDTxl/) for class structure, methods and parameters

## Literature

* The minimum lag for the target is always set to 1 sample to ensure self-prediction optimality ([Wibral, 2013, PLOS 8(2)](https://www.ncbi.nlm.nih.gov/pubmed/23468850))

* Additionally, the dictionary contains an entry `'fdr'`, which contains the results dictionary after [FDR-correction]() over targets ([Benjamini, 1995, J Royal Stat  Soc B, 57(1)](http://www.math.tau.ac.il/~ybenja/MyPapers/benjamini_hochberg1995.pdf))

* By setting `'add_conditionals'` to 'faes', the algorithm adds the current value of all sources to **Z** to correct for instantaneous mixing in the sources ([Faes, 2013, Entropy 15(1)](http://www.mdpi.com/1099-4300/15/1/198))


Developer's section
-------------------

* [Testing](https://github.com/pwollstadt/IDTxl/wiki/Testing)
* [Package IDTXL](https://github.com/pwollstadt/IDTxl/wiki/IDTxl-Packaging)
* [Adding a new estimator to IDTxl](https://github.com/pwollstadt/IDTxl/wiki/Adding-a-new-estimator-to-IDTxl)

Misc
----

* [Setting up virtual environments on Ubuntu 14.04](https://github.com/pwollstadt/IDTxl/wiki/Virtual-environments-on-Ubuntu-14.04)