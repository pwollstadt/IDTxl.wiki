Algorithms for network inference implemented in IDTxl. IDTxl implements
transfer entropy (TE,  [Schreiber, 2000, Phys. Rev.
Lett.](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.85.461)) as a
measure of information transfer between a single source and the target (called
'bivariate TE) or a set of sources and the target (called 'multivariate TE').
IDTxl further allows to calculate bivariate and multivariate Granger causality
by setting the estimtator to Gaussian (see [CMI
Estimators](CMI-Estimators) for details).


## Bivariate TE/Granger causality

Estimates the information transfer between a single source process, _X_, and the
target process, Y, as _TE(X->Y)_. TE es estimated as a conditional mutual
information between the past of _X_, the current value in _Y_, conditional on
the past of _Y_. The pasts of _X_ and _Y_ are identified using non-uniform
embedding, similar as for multivariate TE (see below).

Demo: [Bivariate TE / Granger
causality](https://github.com/pwollstadt/IDTxl/blob/master/demos/demo_bivariate_te.py)

## Multivariate Transfer Entropy/Granger causality

Estimates the multivariate information transfer between a set of source
processes, _**X**_={_**X**<sub>i</sub>_, i=1,...,M}, and the target, _Y_.
For a target, _Y_, the algorithm identifies the set of relevant past variables
over all sources,
_**Z**_. From this set, the information transfer between a single source,
_**X**<sub>i</sub>_, and _Y_ is calculated as the TE,
_TE(**X<sub>i</sub>**->Y|**Z**\\**X<sub>i</sub>**)_, i.e., the TE between a
single source and the target, conditional on all relevant sources excluding
_**X**<sub>i</sub>_. Relevant variables in the pasts of _**X**_ and _Y_ are
identified through non-uniform embedding.

See the [theoretical introduction](Theoretical-Introduction) and
the demo [Multivariate Transfer Entropy / Granger
causality](https://github.com/pwollstadt/IDTxl/blob/master/demos/demo_multivariate_te.py)
 for details.

## Bivariate mutual information

Estimates the mutual information (MI) between the past or current value of a
single process, _X_, and the current value in the target, _Y_.

Demo: [Bivariate mutual information](https://github.com/pwollstadt/IDTxl/blob/master/demos/demo_bivariate_mi.py)

## Multivariate mutual information

Estimates the mutual information (MI) between the pasts or current values of a
set of source processes, _**X**_={_**X**<sub>i</sub>_, i=1,...,M}, and the
target's current value, _Y<sub>n</sub>_. For a target, _Y_, the algorithm
identifies the set of relevant past variables over all sources,
_**Z**_. From this set, the MI between a single source,
_**X**<sub>i</sub>_, and _Y_ is calculated as
_I(**X<sub>i</sub>**; Y<sub>n</sub>|**Z**\\**X<sub>i</sub>**)_, i.e., the TE between a
single source's past variables and the target's current value, conditional on all relevant sources excluding
_**X**<sub>i</sub>_. Relevant variables in the pasts of _**X**_ are
identified through non-uniform embedding.

Demo: [Multivariate mutual information](https://github.com/pwollstadt/IDTxl/blob/master/demos/demo_multivariate_mi.py)

