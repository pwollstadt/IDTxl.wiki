The choice of the estimator is of primary importance and the estimator must be specified in the analysis options dictionary.

As of July 2017, the following estimators are available:

## JIDT Estimators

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

### Example

Use JIDT KSG estimator for Conditional Mutual Information (JidtKraskovCMI):

```python
analysis_opts = {'cmi_calc_name': 'JidtKraskovCMI'}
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

### Example

Use OpenCL KSG estimator for Conditional Mutual Information (OpenCLKraskovCMI):

```python
analysis_opts = {'cmi_calc_name': 'OpenCLKraskovCMI'}
```