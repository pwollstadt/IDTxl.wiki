
## Theoretical and practical runtimes

The number of TE calculations scales with _O(P<sup>2</sup> d S)_ where _P_ is the number
of processes, _d_ the average in-degree that is eventually inferred, and _S_
the number of surrogate calculations, assuming that d is independent of network
size _P_. Note that in the worst case of a fully connected network, _d=P_, which
leads to cubic runtimes.

IDTxl's network inference algorithm uses parallelisation to speed up network
inference (_N_ is number of time series samples):

- For __CPU estimators__ we parallelise over targets, with _O(P d S)_ TE
calculations per target for the KSG estimator and _O(P d)_ TE calculations for
the Gaussian estimator using analytical surrogates. Each calculation takes _O(K N log N)_
for the KSG estimator and _O(N)_ for the Gaussian estimator (_N_ is number of time series samples).
- For __GPU estimators__ we parallelise over targets and surrogates. For a single target we have
_O(P d)_ TE calculations including surrogates, assuming that all surrogates for
a source fit into the GPU's main memory and can be processed
in parallel. Each calculation on the GPU takes _O(N<sup>2</sup>)_ time. Note that we additionally
parallelise over points _N_ depending on available memory, which leads to
faster run times in practice.

For example, for network inference using the CPU and GPU KSG-implementation, we
obtain the following runtimes for a single target on one computing node (_S=200_
surrogates, indegree of _d=3_, coupled logistic map dynamics, [Novelli, Wollstadt, et al., CNS (2018)](https://abstracts.g-node.org/abstracts/9a0b5b62-0654-4ef0-9cf0-93b7f2a3872a)):

| _P_ | _N_ | Runtime in hours (CPU) | Runtime in hours (GPU) |
| :-: | :-: | ----------------------: | ----------------------: |
| 10  |  100 | 0.01 | 0.005 |
|     | 1000 | 0.25 |  0.05 |
| 100 |  100 | 0.15 |  0.03 |
|     | 1000 | 5.50 |  0.45 |

Hardware used: Intel Xeon CPUs with clock speeds of 2.1-2.6 GHz,
NVIDIA GPU, V100 SXM2, 16 GB RAM (maximum runtimes over 10 repetitions).

The pratical runtime for a full network analysis that consideres each process,
_P_, as a target can be parallelised over targets and thus depends on the
number of available computing nodes. In the worst case where
only a single node is available, the full runtime is the single-target runtime
multiplied by _P_. In the best case where the number of computing nodes is
equal to _P_, the full runtime is equal to the single-target runtime because
all targets can be analyzed in parallel.


<!-- CNS abstract:
IDTxl - The Information Dynamics Toolkit xl: a Python package for the
efficient analysis of multivariate information dynamics in networks
Patricia Wollstadt, Joseph Troy Lizier, Raul Vicente, Conor Finn, Mario
Martinez Zarzeula, Michael Lindner, Pedro Martínez Mediano, Leonardo Novelli,
Michael Wibral
https://abstracts.g-node.org/abstracts/9a0b5b62-0654-4ef0-9cf0-93b7f2a3872a
-->

<!-- ## Benchmarking on different Hardware

This section is just a stub. It will contain information on tested hardware and benchmarking results.

At the moment we're in the process of defining benchmarks for 'typical' application scenarios of IDTxl. -->