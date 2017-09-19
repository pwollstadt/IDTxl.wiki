The choice of the estimator is of primary importance and the estimator must be specified in the analysis settings dictionary.

The toolbox provides MI-, CMI-, TE-, and AIS-Estimators for discrete and continuous data, and for jointly Gaussian continuous data. 

IDTxl provides two implementations for MI- and CMI-estimators for (non-Gaussian) continuous data: a multithreaded Java-implementation (JidtKraskovCMI and JidtKraskovMI) and an OpenCL-implementation for the use with GPUs (OpenCLKraskovMI, OpenCLKraskovCMI). See the [Installation and Requirements](Installation-and-Requirements) page for software requirements to use either of the two estimator classes.

### Example

Use JIDT KSG estimator for Conditional Mutual Information:

```python
settings = {'cmi_estimator': 'JidtKraskovCMI'}
```

## JIDT Estimators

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