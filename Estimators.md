The choice of the CMI estimator is of primary importance and the estimator must be specified in the analysis settings dictionary.

Different CMI estimators are available for discrete data, jointly Gaussian continuous data, and non-linear continuous data. In the latter case (non-linear, non-Gaussian continuous data), two alternatives are available: a multithreaded Java-implementation (JidtKraskovCMI) and an OpenCL-implementation (OpenCLKraskovCMI, to be run on GPUs). See the [Installation and Requirements](Installation-and-Requirements) page for software requirements to use either of the two estimator classes.

### Example

Use JIDT KSG estimator for Conditional Mutual Information:

```python
settings = {'cmi_estimator': 'JidtKraskovCMI'}
```

## JIDT Estimators

The JIDT estimators for AIS, CMI, MI, TE ar

As of July 2017, the following estimators are available:

* JidtDiscrete
    * JidtDiscreteAIS
    * JidtDiscreteCMI
    * JidtDiscreteMI
    * JidtDiscreteTE
* JidtGaussian
    * JidtGaussianAIS
    * JidtGaussianCMI
    * JidtGaussianMI
    * JidtGaussianTE
* JidtKraskov
    * JidtKraskovAIS
    * JidtKraskovCMI
    * JidtKraskovMI
    * JidtKraskovTE

For an updated list of available JIDT estimators and their documentation, enter:

```python
import idtxl.estimators_jidt
help(idtxl.estimators_jidt)
```

## OpenCL Estimators

* OpenCLKraskov
    * OpenCLKraskovCMI
    * OpenCLKraskovMI

For an updated list of available OpenCL estimators and their documentation, enter:

```python
import idtxl.estimators_opencl
help(idtxl.estimators_opencl)
```