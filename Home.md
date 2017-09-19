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

For more details read the [Installation and Requirements](Installation-and-Requirements) page.

## Your first Information Network Inference with IDTxl

You can test your installation of IDTxl and run your first Information Network Inference on a small simulated dataset.

```python
# Import classes
from idtxl.multivariate_te import MultivariateTE
from idtxl.data import Data
from idtxl.visualise_graph import print_res_to_console, plot_network

# a) Generate test data
data = Data()
data.generate_mute_data(n_samples=1000, n_replications=5)

# b) Initialise analysis object and define settings
network_analysis = MultivariateTE() 
settings = {'cmi_estimator': 'JidtGaussianCMI',
            'max_lag_sources': 5,
            'min_lag_sources': 1}

# c) Run analysis
results = network_analysis.analyse_network(settings=settings, data=data)

# d) Plot inferred network to console and via matplotlib
print_res_to_console(data=data, results=results)
plot_network(results=results, n_nodes=data.n_processes)

```

In order to run a meaningful analysis on your dataset, make sure you understand the key theoretical concepts underlying IDTxl algorithms.

## Theoretical background

Start with a [short theoretical introduction](Theoretical-Introduction) before continuing to the tutorial below.

If you are looking for a full and detailed picture of the theoretical background, refer to the [Literature](https://github.com/pwollstadt/IDTxl#references).

## Tutorials

* Algorithms for network inference
    * Multivariate Transfer Entropy / Granger causality
        1) Import data
            * [The Data Class](The-Data-Class)
        2) Define analysis settings
            * [CMI Estimators](CMI-Estimators)
            * [Source and Target Lags](Source-and-Target-Lags)
            * [Statistical Significance Tests](Statistical-Significance-Tests)
            * [Conditioning on specific variables](Conditioning-on-specific-variables)
        3) Run analysis
            * [Single Target _mTE_ analysis](Single-Target-mTE-analysis)
            * [Network _mTE_ analysis](Network-mTE-analysis)
            * [Results Dictionary](Results-Dictionary)
        4) Plot inferred network
            * networkx interface

    * Bivariate TE / Granger causality

* Algorithms for node dynamics
    * Active Information Storage
    * Entropy

* Core estimators
    * [General usage](https://github.com/pwollstadt/IDTxl/wiki/Usage-of-core-estimators)

* Input/Output
    * MATLAB importer
    * FieldTrip importer
    * Neo importer
    * Export networkx graph object
    * Export to BrainNet viewer

* [Generate Synthetic Test Data](Synthetic-Test-Data)
    * Coupled Autoregressive processes
    * MuTE network
    * Coupled Logistic maps

## Documentation

Refer to the [Documentation](http://pwollstadt.github.io/IDTxl/) for class structure, methods and parameters.




Developer's section
-------------------

* [Testing](https://github.com/pwollstadt/IDTxl/wiki/Testing)
* [Package IDTXL](https://github.com/pwollstadt/IDTxl/wiki/IDTxl-Packaging)
* [Adding a new estimator to IDTxl](https://github.com/pwollstadt/IDTxl/wiki/Adding-a-new-estimator-to-IDTxl)
* Generate UML structure
* List of variable names

Misc
----

* [Setting up virtual environments on Ubuntu 14.04](https://github.com/pwollstadt/IDTxl/wiki/Virtual-environments-on-Ubuntu-14.04)