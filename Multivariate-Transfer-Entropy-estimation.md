## Import Multivariate TE class from IDTxl

```python
from idtxl.multivariate_te import MultivariateTE
```

## Import or generate data

```python
from idtxl.data import Data
```
IDTxl uses its own class to handle data. Read the dedicated tutorial on [The Data Object](tutorial_data_object.md)


## Set up dictionary with analysis options

The following sections will guide you through the set up of a dictionary with the analysis options.

### Set CMI estimator
For _mTE_ estimation the only required option is the name of the conditional mutual information (CMI) estimator. To learn how to set a specific estimator and for a list of the available estimators, read the dedicated tutorial on [CMI Estimators in IDTxl](tutorial_CMI_estimators.md).

### Set parameters for statistical tests

The parameters for the statistical significance tests are set to default values, unless specified by the user. Read the dedicated [Statistical Significance Tests](tutorial_statistical_significance.md) tutorial.

### Conditioning on specific variables

Read the dedicated [Conditioning on specific variables](tutorial_conditioning.md) tutorial.

## Set up analysis object

Once the options dictionary is defined, create an analysis object for _mTE_ estimation. 

### Set source and target lags

The class requires the setting of the maximum source lag _j_, minimum source lag _k_, in addition to the analysis options defined before. To learn how to set the lags, read the dedicated [Source and Target Lags](tutorial_lags.md) tutorial.

## Run analysis

It is both possible to run a [Single Target _mTE_ analysis](tutorial_analysis_single_target.md) or a [Network _mTE_ analysis](tutorial_analysis_network.md). Read the tutorials to learn how to set the source and target nodes.

## Results

`Multivariate_te` returns a dictionary with results for the _mTE_ estimation. In general, there is a results dictionary for each target. If multiple targets were analysed by calling `analyse_network()`, the output is a dictionary of dictionaries with one entry per analysed target. Read the [Results Dictionary](tutorial_results_dictionary.md) tutorial for examples and an explanation of the dictionalry entries.

