This tutorial provides a short introduction to multivariate transfer entropy estimation. Wherever possible, we point to the literature for a more in-depth treatment of the topics discussed. For code examples see the [tutorial section](https://github.com/pwollstadt/IDTxl/wiki#tutorials) in the Wiki.

## Why *multivariate* transfer entropy estimation?

Multivariate transfer entropy (mTE) is an extension of transfer entropy (TE), a directed measure of information transfer between a source and a target process, introduced by Thomas Schreiber ([2000, Phys. Rev. Lett.](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.85.461), see also [Bossomaier, 2016](https://www.springer.com/de/book/9783319432212)). Schreiber formulated the TE for the bivariate case, i.e., between a single source and a single target. In a multivariate setting, however, bivariate analysis may lead to false positive or false negative results. In particular, bivariate analysis may infer spurious or redundant interactions, where multiple sources provide the same information about the target. Conversely, bivariate analysis may also miss synergistic interactions between multiple relevant sources and the target, where these multiple sources jointly transfer more information into the target than what could be detected from examining source contributions individually. Hence, tools for multivariate TE estimation, accounting for all relevant sources of a target, are required. Yet, an exhaustive multivariate approach is computationally intractable, even for a small number of potential sources in the data. Thus, a suitable approximate approach is needed.

IDTxl implements such an approach in the form of a greedy, iterative algorithm for mTE estimation that has been proposed individually by Lizier [(2012, Max Planck Preprint No. 25)](https://www.mis.mpg.de/preprints/2012/preprint2012_25.pdf) and Faes [(2011, Phys. Rev. E)](https://journals.aps.org/pre/abstract/10.1103/PhysRevE.83.051112). The algorithm infers all relevant sources of a target by iteratively including variables from a source's past that maximise a conditional mutual information criterion. IDTxl thus builds the set of parent sources for each target node in the network [(Lizier, 2012, Max Planck Preprint No. 25](https://www.mis.mpg.de/preprints/2012/preprint2012_25.pdf); [Faes, 2011, Phys. Rev. E)](https://journals.aps.org/pre/abstract/10.1103/PhysRevE.83.051112). This iterative conditioning is designed to both remove redundancies and capture synergistic interactions in building each parent set. The inclusion of source variables requires repeated statistical testing of each investigated past variable in each iteration. IDTxl handles this multiple testing, in particular the family-wise error rate (FWER), by implementing a so-called maximum statistic. Further statistical tests are aimed at pruning the selected parent set and providing control of the FMER also at the network level (see below). At the same time, IDTxl automates the optimization of parameters necessary for the estimation of mTE.

## Toy example: multivariate transfer entropy estimation in IDTxl

For an example for mTE estimation, consider the following toy network, where nodes represent processes and arrows represent interactions between processes:

![Example network _mTE_ estimation](images/multivariate_te_network_all.png)

Let _Y_ be the current target of interest. Nodes highlighted in blue represent the set of _relevante_ sources **Z**_={_X<sub>1</sub>_, _X<sub>3</sub>_, _X<sub>4</sub>_}_, _i.e._ the sources that contribute to the target's current value _Y<sub>n</sub>_.

To estimate mTE into the target _Y_, we have to infer the set **Z**, containing relevant sources or parents of _Y_. Once we have inferred **Z**, we can quantify the mTE from a single process into the target: we calculate the information transfer from a single target, e.g., _X<sub>3</sub>_, into _Y_ while accounting for potential effects of the remaining relevant sources through conditioning on sources in **Z** excluding _X<sub>3</sub>_:

![Example network _mTE_ estimation](images/multivariate_te_network.png)

To infer mTE for each source-target pair in the network, the process of mTE estimation is repeated for each node in the network, i.e., the algorithm iteratively treats each node in the network as the current target and infers its relevant sources in the network.

## IDTxl _mTE_ algorithm

### Input

To perform mTE estimation IDTxl expects a data set consisting of realisations of at least two processes as input. Cealisations can either be collected over time to form a time series, or they can be collected over multiple replications, i.e., physical or temporal copies of the process, to form an ensemble of realisations. The input can also be a combination of both and thus form a 3D-structure. (See also [Wollstadt, 2014, PLOS 9(7)](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0102833) and [Gomez-Herrero, 2015, Entropy](http://www.mdpi.com/1099-4300/17/4/1958) for details on the estimation of TE from ensembles of time series.)

We assume that each process is sampled at discrete time steps. We further assume that, for each process, values at each time step are computed from its own past and the past of other processes in the network to allow for mTE estimation. For any given target process, the goal of _mTE_ estimation is to infer the set of processes in the network that collectively contribute to the computation of its next state.

### Overview of mTE calculation and the greedy algorithm

TE quantifies how much information the past of a source process _X_ contains about the current value of a target process _Y_, _Y<sub>n</sub>_, in the context of  _Y_'s own past. For multivariate TE, we consider a _set_ of sources, _**X**<sub>i</sub>_, and quantify the mTE as the information the past of a single source from this set, _**X**<sub>i</sub>_, has about _Y<sub>n</sub>_, while conditioning on  _Y_'s past and additionally on all other relevant sources in _**X**_. In principle, we can calculate the mTE between _X={X<sub>i</sub>}_ and _Y_ by conditioning on _all_ other sources in the network. However, in practice we want to reduce this conditioning set to only relevant sources (sources that influence the information transfer from _X<sub>i</sub>_ to _Y_) to minimise the dimensionality of variables when estimating mTE. We term the set of relevant sources or parents, _**Z**_.

To calculate the mTE we thus have to first infer _**Z**_ from _**X**_. Note that a brute force algorithm would require to test all _2<sup>|**X**|</sup>_ subsets that can be constructed from _**X**_, which becomes intractable already for small numbers of sources. Instead, IDTxl iteratively builds **Z** while maximising a conditional mutual information criterion: first, a set of candidate variables, _c ∈ **C**_, is defined from the pasts of sources _**X**_; second, **Z** is built by iteratively including candidate variables _c_ that have significant maximum information about the current value _Y<sub>n</sub>_, conditionally on all sources that have already been selected. In other words, in each step, the algorithm selects the past variable that maximises the conditional mutual information _I(c ; Y<sub>n</sub> | **Z**)_. The set of selected variables forms a **multivariate, non-uniform embedding** ([Faes, 2011, Phys. Rev. E](https://journals.aps.org/pre/abstract/10.1103/PhysRevE.83.051112)).

### Defining a set of candidate variables

To define the candidate set of past variables, **C**, the user has to set the maximum lags up to which past variables of target and potential source processes should be investigated as potential parents. Note that IDTxl first tests variables from the target's past before testing variables from the sources' past (see below). _l<sub>3</sub>_ denotes the maximum lag for the sources' past , _l<sub>1</sub>_ the minimum lag for the sources' past, and _l<sub>2</sub>_ is the maximum lag for the target's past:

![Definition of the candidate sets](images/multivariate_te_candidate_set.png)

The minimum lag for the target is always set to 1 sample to ensure self-prediction optimality ([Wibral, 2013, PLOS 8(2)](https://www.ncbi.nlm.nih.gov/pubmed/23468850)).

Note that IDTxl requires no further parameters set by the user, beyond the lags and parameters for statistical testing (number of permutations and critical alpha level). Stopping criteria for parent selection are realised by statistically testing a candidate's information contribution for significance. Statistical testing of the estimated conditional mutual information is necessary to assess whether the estimated value is significantly different from zero. Non-zero estimates may occur also for independent variables due to a finite number of samples and estimator bias (see also [Vicente, 2011, J. Comp. Neurosci., 20(1)]() and [Kraskov, 2004, Phys. Rev. E 69(6)]()).

The embedding **Z** returned by the algorithm may then look like this (filled rectangles indicate selected variables):

![Definition of the candidate sets](images/multivariate_te_selected_vars.png)

### IDTxl's greedy algorithm for mTE estimation

The greedy algorithm operates in five steps:

1) Initialise **Z** as an empty set, define candidate sets for _Y_'s past, **C**<sub>Y</sub>, and _**X**_'s past, **C**<sub>X</sub>.

2) Select variables from Y's past<sup>1</sup>: iteratively test candidates _c ∈ **C**<sub>Y</sub>_:
    * For each candidate, c, estimate its information contribution to _Y<sub>n</sub>_ as _I(c ; Y<sub>n</sub> | **Z**)_
    * Find the candidate with maximum information contribution, _c*_, and perform a  significance test<sup>2</sup>; if significant, add _c*_ to **Z** and remove it from  **C**<sub>Y</sub>. We use a so-called [maximum statistic](https://github.com/pwollstadt/IDTxl/wiki/Theoretical-Introduction#maximum-statistic) to test for significance while controlling the FWER.
    * Terminate if _I(c* ; Y<sub>n</sub> | **Z**)_ is not significant or **C**<sub>Y</sub> is empty.

3) Find variables in **X**'s past: Define a set of candidate variables **X**'s past, **C<sub>X</sub>**. Iteratively test and include candidates in **C<sub>X</sub>** following the procedure described in step 2.

4) Prune **Z**: Test for and remove redundant variables in **Z** using a so-called [minimum statistic](https://github.com/pwollstadt/IDTxl/wiki/Theoretical-Introduction#minimum-statistic). The minimum statistic computes the conditional mutual information between every selected variable in **Z** and the current value, conditional on all remaining variables in **Z**. If a selected variable's information contribution is no longer significant when conditioning on the full set of selected variables, it is removed. See [Lizier, 2012, Max Planck Preprint No. 25](https://www.mis.mpg.de/preprints/2012/preprint2012_25.pdf).

5) Perform statistical tests on final set **Z**:
    * Perform an [omnibus test](https://github.com/pwollstadt/IDTxl/wiki/Theoretical-Introduction#omnibus-test) to test the collective information transfer from all informative source variables into the target, _I(**Z<sub>X</sub>** ; Y<sub>n</sub> |**Z**<sub>Y</sub> )_; the omnibus p-value is used later for correction of the FWER on the network level.
    * If the omnibus test is significant, perform a [sequential maximum statistic](https://github.com/pwollstadt/IDTxl/wiki/Theoretical-Introduction#sequential-maximum-statistic) on each selected variable _z ∈ **Z**_ to obtain each variable's final information contribution and p-value

Finally, the mTE between a single source _X<sub>i</sub>_ and target _Y_ can be computed from the inferred non-uniform embedding **Z**: collect from **Z** all of _X<sub>i</sub>_'s selected past variables, __X<sub>i</sub>__, and calculate the mTE as _I(**X<sub>i</sub>** ; Y<sub>n</sub> | **Z**\\**X<sub>i</sub>**)_. Note that time lag between  _X<sub>i</sub>_'s selected past variables and the current value at time _n_ indicates the information-transfer delay ([Wibral, 2013, PLOS 8(2)](https://www.ncbi.nlm.nih.gov/pubmed/23468850)). The delay can be estimated as the lag of the past variable with the maximum individual information contribution (the maximum contribution is indicated either by the maximum raw TE estimate or by the minimum p-value over all variables from that source).

Repeat the greedy algorithm for each node in the network.

## Statistical tests used in the mTE algorithm

### Maximum statistic

The maximum statistic is used during the inclusion of candidate variables to test for a candidate's information contribution to the target's current value. The maximum statistic is constructed to mirror the process of candidate selection and to control the FWER when selecting past variables for a single target. The statistic works as follows:

We have picked the candidate, _c*_, that has maximum information contribution, _I(c* ; Y<sub>n</sub> | **Z**)_, over the set of all candidates, _c ∈ **C**_, and want to test _I(c* ; Y<sub>n</sub> | **Z**)_ for statistical significance:
1. for each _c ∈ **C**_, permute realisations of _c_ to obtain _c'_ and calculate _I(c' ; Y<sub>n</sub> |**Z**)_
2. pick the value _I(c' ; Y<sub>n</sub> |**Z**)_ that is _maximal_ over all permuted candidates _c' ∈ **C**_
3. repeat steps 1 and 2 a sufficient<sup>3</sup> number of times to obtain a distribution of maximum surrogate values
4. calculate a p-value for _c*_ as the fraction of surrogate values larger than _I(c* ; Y<sub>n</sub> | **Z**)_ and compare against the critical alpha-level.

Note that for Gaussian estimators, a surrogate distribution can be derived analytically and steps 1-3 can be omitted.

### Minimum statistic

The minimum statistic is used during the pruning of the set of selected source candidates, _**Z**<sub>X</sub>_, after the inclusion of candidates has terminated. The pruning step aims to remove selected variables that have become redundant given the final set _**Z**_. The minimum statistic works similar to the maximum statistic:

We have picked the selected variable _z*_ from _**Z**<sub>X</sub>_ that has minimum information contribution _I(z* ; Y<sub>n</sub> | **Z**\\z*)_, over the set of all selected source variables, _z ∈ **Z**<sub>X</sub>_. We want to test if _I(z* ; Y<sub>n</sub> | **Z**\\z*)_ is still significant given the full conditioning set **Z**:
1. for each _z ∈ **Z**<sub>X</sub>\\z*_ permute realisations of _z_ to obtain _z'_ and calculate _I(z' ; Y<sub>n</sub> |**Z**)_
2. pick the value _I(z' ; Y<sub>n</sub> |**Z**)_ that is _minimal_ over all permuted candidates _z' ∈ **Z**<sub>X</sub>_
3. repeat steps 1 and 2 a sufficient number of times to obtain a distribution of minimum surrogate values
4. calculate a p-value for _z*_ as the fraction of surrogate values that is larger than _I(z* ; Y<sub>n</sub> | **Z**\\z*)_ and compare against the critical alpha-level.

Note that for Gaussian estimators, a surrogate distribution can be derived analytically and steps 1-3 can be omitted.

### Omnibus test

The omnibus test is used to test the total information transfer from all selected source variables, _**Z**<sub>X</sub>_, into the target:

1. permute realisations of _Y<sub>n</sub>_ to obtain Y'<sub>n</sub> and calculate _I(**Z**<sub>X</sub> ; Y'<sub>n</sub> | **Z**<sub>Y</sub>)_
2. repeat step 1 a sufficient number of times
3. calculate the omnibus p-value as the fraction of surrogate values larger than _I(**Z**<sub>X</sub> ; Y<sub>n</sub> | **Z**<sub>Y</sub>)_ and compare against the critical alpha-level.

Note that for Gaussian estimators, a surrogate distribution can be derived analytically and steps 1-2 can be omitted. The omnibus test's p-value is used to control the FWER at the level of links in the network by applying a FDR-correction ([Benjamini et al. (1995)](http://www.math.tau.ac.il/~ybenja/MyPapers/benjamini_hochberg1995.pdf)).

### Sequential maximum statistic

If the omnibus test finds significant total information transfer,
_I(**Z**<sub>X</sub> ; Y<sub>n</sub> | **Z**<sub>Y</sub>)_, into the target,
the sequential maximum statistic tests each selected source variable, _z_, in
the final set _**Z**<sub>X</sub>_. The sequential maximum statistic works in a
fashion similar to the maximum statistic. Other as for the maximum statistic,
not only the maximum surrogate is kept, but all surrogate values are ordered by
their magnitude in each round of permutations. This results in a distribution
of maximum values, a distribution of second to maximum values, third to maximum
values, and so forth. The sequential maximum statistic then orders each
selected variables by their individual information contribution. The variable
with the maximum information contribution is compared against the maximum
distribution, the variable with second to maximum contribution against the
second to maximum distribution, and so forth. As soon as a variable is no
longer significant compared to its surrogate distribution of equal rank, the
variable and all variables of lower rank are removed from the candidate set.

---

<sup>1</sup> We first find all relevant variables in the target's own past, otherwise the information from the sources' pasts may be overestimated later (see [Wibral, 2013, PLOS 8(2)](https://www.ncbi.nlm.nih.gov/pubmed/23468850) for a discussion of this self-prediction optimality).

<sup>2</sup> In IDTxl, statistical testing of estimated quantities is usually carried out by performing a test against a distribution estimated from surrogate data. The distribution is obtained by first permuting data to obtain surrogate data, and second re-estimating the quantity from surrogate data. This is repeated a sufficient number of times to obtain a test-distribution of estimates from surrogate data. Against this distribution, the original estimate is then compared. A p-value is obtained as the fraction of surrogate estimates that are more extreme than the original estimate. If an estimator with a known test-distribution is used (e.g., Gaussian), surrogate estimates can be created analytically instead to save computing time.

<sup>3</sup> The number of permutations is considered sufficient if it at least allows to theoretically obtain a p-value that is smaller than the critical alpha-level. The p-value is calculated as the fraction of surrogate values larger than the tested quantity. In the most extreme case, where no surrgoate value is larger, the p-value is calculates as (1/number of permutations). This is the lowest obtainable p-value in the test. If the critical alpha level is lower than (1/number of permutations), the test can never return a significant result. Hence, the number of permutations and critical alpha-level should be set such that alpha > 1/no. permutations.
