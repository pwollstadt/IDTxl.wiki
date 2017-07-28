# Multivariate transfer entropy estimation

This tutorial explains how to estimate multivariate transfer entropy (_mTE_) between two or more processes observed over time (samples) and/or physical copies (replications). We assume that each process was sampled at discrete time steps. We further assume that, for each process, values at each time step are computed from its own past and the past of other processes in the network. For any given target process, the goal of _mTE_ estimation is to infer the set of processes in the network that collectively contribute to the computation of its next state.

Consider the following example network, where nodes represent processes and arrows represent interactions between processes:

![Example network _mTE_ estimation](multivariate_te_network_all.png)

Let _Y_ be the current target of interest. Nodes highlighted in blue represent the set of _informative_ sources **Z**_={_X<sub>1</sub>_, _X<sub>3</sub>_, _X<sub>4</sub>_}_, _i.e._ the sources that contribute to the computation of the target's current value _Y<sub>n</sub>_.

Once we find **Z**, we can quantify the information transfer from a single process to the target, accounting for potential collective interactions between all informative sources. For example, we can calculate the _mTE_ from _X<sub>3</sub>_ to _Y_ while conditioning on the past of all informative sources in **Z** excluding _X<sub>3</sub>_ (_i.e._ only _X<sub>4</sub>_ and _X<sub>1</sub>_ in the example).

![Example network _mTE_ estimation](multivariate_te_network.png)

## IDTxl _mTE_ algorithm

IDTxl approaches the problem of finding **Z** by identifying variables from the past of potential sources **X** and the past of the target _Y_ that are informative about the target's current value _Y<sub>n</sub>_. The set of informative variables forms a **multivariate, non-uniform embedding** of the past of the sources and the target.

The embedding **Z** is found using an iterative greedy algorithm that operates in five steps:

0) Initiliase **Z** as an empty set.

1) Define a set of candidate variables from the past of _Y_, **C**<sub>Y</sub>, that are potentially informative about _Y<sub>n</sub>_. Test candidates iteratively:
    * Compute information contribution to the current target value _Y<sub>n</sub>_, conditional on all variables already included in **Z**.
    * If a candidate adds significant information about _Y<sub>n</sub>_, add it to **Z** and remove it from the candidate set. (To test if a candidate's information contribution is significant, IDTxl uses a [maximum statistic]() to correct for multiple comparisons during the execution of the algorithm.)
    * Repeat until the remaining candidates no longer add significant new information about _Y<sub>n</sub>_ or no candidates are left.

2) Define a set of candidate variables from the past of **X**, **C<sub>X</sub>**, that are potentially informative about _Y<sub>n</sub>_. Test candidates in **C<sub>X</sub>** iteratively and add them to **Z**, according to the same criteria described in step 1.

3) Prune **Z**: exclude redundant variables using a [minimum statistic]().

4) Perform statistical tests on final set of variables selected for non-uniform embedding **Z**:
    * Perform an [omnibus test]() to test the collective information transfer from all informative source variables to the target, _I(**Z<sub>X</sub>** ; Y<sub>n</sub> |**Z**<sub>Y</sub> )_;
    * if the omnibus test is significant, perform a [sequential maximum statistic]() to test the individual information transfer from each selected variable _z ∈_ **Z** for significance.

In the first two steps, the algorithm first searches for informative variables in the target's past before searching for informative variables in the sources' past. Note that this approach makes sure to first exhaust all information in the target's own past before testing for information transfer from the potential sources. Hence, the approach tries to split the computation of the current value into information actively stored in the target and information transferred from the sources. The approach furthermore ensures that the resuling measure can be interpreted as a proper TE, i.e, a measure of Wiener-Granger-Causality.

Alternatively, one may search candidates from the sources' and target's past simultaneously. This latter approach finds the variables that are jointly maximally predictive of the current value, i.e., form the maximally informative embedding.

To define the candidate sets prior to the execution of the algoritm, the user has to set the maximum lags _l_,  _k_ and _j_, up to which variables in the past of the potential sources should be included. Specifically, _l_ is the maximum lag for the sources' past , _k_ is the minimum lag for the sources' past, and _j_ is the maximum lag for the target's past:

![Definition of the candidate sets](multivariate_te_candidate_set.png)

The minimum lag for the target is always set to 1 sample to ensure self-prediction optimality ([Wibral, 2013, PLOS 8(2)](https://www.ncbi.nlm.nih.gov/pubmed/23468850)).

The embedding **Z** returned by the algorithm may then look like this:

![Definition of the candidate sets](multivariate_te_selected_vars.png)


