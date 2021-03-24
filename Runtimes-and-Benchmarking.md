
## Theoretical and practical runtimes

The number of TE calculations scales with _O(P<sup>2</sup> d l S)_ where _P_ is the number of processes, _d_ the average in-degree that is eventually inferred, l the maximum temporal search depth per process, and _S_ the number of surrogate calculations, assuming that d is independent of network size _P_. Note that in the worst case of a fully connected network, _d=P_, which leads to cubic runtimes.

IDTxl's network inference algorithm uses parallelisation to speed up network inference (_N_ is number of time series samples):

- For __CPU estimators__ we parallelise over targets, with _O(P d l S)_ TE
calculations per target for the KSG estimator and _O(P d l)_ TE calculations for
the Gaussian estimator using analytical surrogates. Each calculation takes _O(K N log N)_
for the KSG estimator and _O(N)_ for the Gaussian estimator (_N_ is number of time series samples).
- For __GPU estimators__ we parallelise over targets and surrogates. For a single target we have
_O(P d l)_ TE calculations including surrogates, assuming that all surrogates for
a source fit into the GPU's main memory and can be processed
in parallel. Each calculation on the GPU takes _O(N<sup>2</sup>)_ time. Note that we additionally
parallelise over points _N_ depending on available memory, which leads to
faster run times in practice.

For example, for network inference using the CPU and GPU KSG-implementation, we
obtain the following runtimes for a single target on one computing node (_S=200_
surrogates, indegree of _d=3_, coupled logistic map dynamics, ([Novelli, CNS, 2018](http://lizier.me/joseph/conferences/201807-CNS2018-ITW/#novelliwollstadt))):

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
http://lizier.me/joseph/conferences/201807-CNS2018-ITW/#novelliwollstadt
-->

## Practical recommendations on using GPUs versus CPUs
The abovementioned theoretical scaling of the GPU algorithm with _O(N<sup>2</sup>)_ versus the scaling on CPU with _O(N log N)_ has implications for real world datasets. As a rule of thumb datasets with low N, up to approximately N=10.000 samples, and with the requirement to run a large number of statistical surrogate datasets, like S= 1000 (e.g. for better multiple comparison correction, because there are many nodes on the network) fare a lot better on GPUs. For datasets with around 100.000 samples and S=200 to S=300 surrogate computations it is typically a draw between CPU and GPU. If you have millions of samples (which is a nice thing to have :-)) the CPU will most likely outperform GPUs at present.

<!-- ## Benchmarking on different Hardware

This section is just a stub. It will contain information on tested hardware and benchmarking results.

At the moment we're in the process of defining benchmarks for 'typical' application scenarios of IDTxl. -->