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

## Citation

If you want to cite IDTxl in your publication, please use
> P. Wollstadt, J. T. Lizier, R. Vicente, C. Finn, M. Martinez-Zarzuela, P. Mediano, L. Novelli, M. Wibral (2019). _IDTxl: The Information Dynamics Toolkit xl: a Python package for the efficient analysis of multivariate information dynamics in networks._ Journal of Open Source Software, 4(34), 1081. [https://doi.org/10.21105/joss.01081](https://doi.org/10.21105/joss.01081)

Also have a look at a list of [Publications using IDTxl](Publications-using-IDTxl).

## Your first Information Network Inference with IDTxl

You can test your installation of IDTxl and run your first Information Network Inference on a small simulated dataset.

```python
# Import classes
from idtxl.multivariate_te import MultivariateTE
from idtxl.data import Data
from idtxl.visualise_graph import plot_network
import matplotlib.pyplot as plt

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
results.print_edge_list(weights='max_te_lag', fdr=False)
plot_network(results=results, weights='max_te_lag', fdr=False)
plt.show()
```

In order to run a meaningful analysis on your dataset, make sure you understand the key theoretical concepts underlying IDTxl algorithms. To learn more about the data class, analysis settings, and the output format, have a look at the [Tutorials Section](Home#tutorials) as well as the full [Documentation](http://pwollstadt.github.io/IDTxl/).

## Theoretical background

### Why *multivariate* transfer entropy estimation?

Multivariate transfer entropy (mTE) is an extension of transfer entropy (TE), a directed measure of information transfer between a source and a target process, introduced by Thomas Schreiber ([2000, Phys. Rev. Lett.](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.85.461), see also [Bossomaier, 2016](https://www.springer.com/de/book/9783319432212)). Schreiber formulated the TE for the bivariate case, i.e., between a single source and a single target. In a multivariate setting, however, bivariate analysis may lead to false positive or false negative results. In particular:
* bivariate analysis may infer spurious or redundant interactions, where multiple sources provide the same information about the target;
* bivariate analysis may miss synergistic interactions between multiple relevant sources and the target, where these multiple sources jointly transfer more information into the target than what could be detected from examining source contributions individually.

Hence, tools for multivariate TE estimation are required to account for all relevant sources of a target. Yet, an exhaustive multivariate approach is computationally intractable, even for a small number of potential sources in the data. Thus, a suitable approximation algorithm is needed.

IDTxl implements a greedy, iterative algorithm for mTE estimation that has been proposed individually by Lizier [(2012, Max Planck Preprint No. 25)](https://www.mis.mpg.de/preprints/2012/preprint2012_25.pdf) and Faes [(2011, Phys. Rev. E)](https://journals.aps.org/pre/abstract/10.1103/PhysRevE.83.051112). The algorithm infers all relevant sources of a target by iteratively including variables from a source's past that maximise a conditional mutual information criterion. IDTxl thus builds the set of parent sources for each target node in the network [(Lizier, 2012, Max Planck Preprint No. 25](https://www.mis.mpg.de/preprints/2012/preprint2012_25.pdf); [Faes, 2011, Phys. Rev. E)](https://journals.aps.org/pre/abstract/10.1103/PhysRevE.83.051112). This iterative conditioning is designed to both remove redundancies and capture synergistic interactions in building each parent set, thus addressing the two aforementioned shortcomings of bivariate analysis. The inclusion of source variables requires repeated statistical testing of each investigated past variable in each iteration. IDTxl handles this multiple testing, in particular the family-wise error rate (FWER), by implementing a so-called maximum statistic test. Further statistical tests are aimed at pruning the selected parent set and providing control of the FMER also at the network level (see below). At the same time, IDTxl automates the optimization of parameters necessary for the estimation of mTE.

### Want to know more?

We encourage you to read our [short theoretical introduction](Theoretical-Introduction).

If you are looking for a full and detailed picture of the theoretical background, refer to the [Literature](https://github.com/pwollstadt/IDTxl#key-references).

For theoretical run times and some benchmarks, refer to the [Runtimes and Benchmarking](Runtimes-and-Benchmarking) page.

## Tutorials

### Algorithms for network inference
  * Demo scripts
      * [Multivariate Transfer Entropy / Granger causality](https://github.com/pwollstadt/IDTxl/blob/master/demos/demo_multivariate_te.py)
      * [Bivariate TE / Granger causality](https://github.com/pwollstadt/IDTxl/blob/master/demos/demo_bivariate_te.py)
      * [Multivariate mutual information](https://github.com/pwollstadt/IDTxl/blob/master/demos/demo_multivariate_mi.py)
      * [Bivariate mutual information](https://github.com/pwollstadt/IDTxl/blob/master/demos/demo_bivariate_mi.py)
      * [MPI-supported (C)MI-estimation](https://github.com/pwollstadt/IDTxl/blob/master/demos/demo_multivariate_te_mpi.py) with [SLURM script](https://github.com/pwollstadt/IDTxl/blob/master/demos/demo_multivariate_te_mpi_slurm.sh)
  * Details
      1) Import data
          * [The Data Class](The-Data-Class)
      2) Define analysis settings
          * [CMI estimators](CMI-Estimators)
          * [Source and target lags](Source-and-Target-Lags)
          * [Statistical significance tests](Statistical-Significance-Tests)
          * [Strategies for Generating Surrogate Data](Generation-of-Surrogate-Data)
          * [Conditioning on specific variables](Conditioning-on-Specific-Variables)
      3) Run analysis
          * [Single target analysis](Single-Target-analysis)
          * [Whole network analysis](Whole-Network-Analysis)
          * [Parallel analysis on a computing cluster using PBS](Parallel-Analysis-Using-PBS-Job-Scheduler)
          * [Parallel analysis using MPI](https://github.com/pwollstadt/IDTxl/wiki/MPI-Parallelization)
          * [Combine single target results](Combine-Single-Target-Results)
          * [The Results class](The-Results-Class#resultsnetworkinference)
      4) Plot and export inferred network
          * [Plot inferred networks](Visualise-Network)
          * Export results as [networkx graph object](Export-networkx-Graph) or as input to [Brain Net Viewer](Export-Brain-Net-Viewer)
      5) Statistical comparison of inferred networks
          * [Compare (sets of) inferred networks](Statistical-comparison-between-sets-of-networks)
          * [Compare individual links within the same network](Statistical-comparison-between-individual-links-within-the-same-network)
          * [Visualization of comparison results](Plotting-of-network-comparison-results)

### Algorithms for node dynamics

  * Demo scripts
      * [Active Information Storage](https://github.com/pwollstadt/IDTxl/blob/master/demos/demo_active_information_storage.py)
      * [Bivariate partial Information decomposition (BROJA estimator)](https://github.com/pwollstadt/IDTxl/blob/master/demos/demo_bivariate_pid.py)
      * [Multivariate partial Information decomposition (SxPID estimator)](https://github.com/pwollstadt/IDTxl/blob/master/demos/demo_multivariate_pid.py)
      * [History-dependence estimator](https://github.com/pwollstadt/IDTxl/blob/master/demos/demo_hd_estimator.py)
  * Details: Active Information Storage
      1) Import data
          * [The Data class](The-Data-Class)
      2) Define analysis settings
          * [CMI estimators](CMI-Estimators)
          * [Maximum lag](Maximum-Lag)
          * [Statistical significance tests](Statistical-Significance-Tests)
      3) Run analysis
          * [Single process analysis](Single-Process-analysis)
          * [Whole network analysis](Whole-Network-Analysis-(AIS))
          * [The Results Class](The-Results-Class#resultssingleprocessanalysis)
  * Details: Partial Information Decomposition
      1) Import data
          * [The Data class](The-Data-Class)
      2) Define analysis settings
          * [Lags](Lags-PID)
          * [PID estimators](PID-Estimators)
      3) Run analysis
          * [Single target analysis](Single-Target-analysis-(PID))
          * [Whole network analysis](Whole-Network-Analysis-(PID))
          * [The Results Class](The-Results-Class#resultspartialinformationdecomposition)
  * Details: History-dependence estimator (HDE) for neural spiking data
      1) [Installation](Installation-of-history-dependence-(HDE)-estimator)
      2) Import data
          * [The Spiketime Data class](The-Spiketime-Data-Class)
      3) Define analysis settings
      4) Run analysis

### Core estimators

IDTxl's core estimators (for mutual information, partial information decomposition, etc.) may be accessed directly, i.e., independently of the network inference algorithms:

  * [General usage](Usage-of-core-estimators)

> [!TIP]
> If you intend to use the $I^\text{sx}$ (SxPID) Partial Information Decomposition estimator for larger datasets, beware that there is a significantly faster implementation available at [https://github.com/Abzinger/SxPID](https://github.com/Abzinger/SxPID). We are currently in the process of incorporating this improved implementation into IDTxl.

### Input/Output

  * [MATLAB importer](Matlab-Importer)
  * [FieldTrip importer](FieldTrip-Importer)
  * [Export networkx graph object](Export-networkx-graph)
  * [Export to BrainNet viewer](Export-Brain-Net-Viewer)
  * [Visualise inferred networks](Visualise-Network)
  * [Generate Synthetic Test Data](Synthetic-Test-Data)
      * MuTE network
      * Coupled Autoregressive processes
      * Coupled Logistic maps

## Documentation

Refer to the [Documentation](http://pwollstadt.github.io/IDTxl/) for class
structure, methods and parameters.


## Developer's section

* [Contributing to IDTxl](Contributing-to-IDTxl)
* Install IDTxl in [editable mode](Editable-installation)
* [Testing](Testing)
* [Adding a new estimator to IDTxl](Adding-a-new-estimator-to-IDTxl)
<!-- [List of variable names](Variable-names-used-in-IDTxl) [TODO] -->
* [How to auto-generate class diagrams](Auto-generate-class-diagrams-for-IDTxl)
<!-- * [How to write and auto-generate documentation with Sphinx](Documentation-and-Sphinx) [TODO] -->

Misc
----
* [Setting up virtual environments on Ubuntu 14.04](https://github.com/pwollstadt/IDTxl/wiki/Virtual-environments-on-Ubuntu-14.04)
