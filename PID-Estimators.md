Different partial information decomposition (PID) estimators for discrete data are available, see the [Installation and Requirements](Installation-and-Requirements) page for software requirements.

## References

+ PID: [Williams & Beer, 2010, arXiv:1004.2515 [cs.IT]](http://arxiv.org/abs/1004.2515)

## Available Estimators

As of May 2020, the following estimators are available:

* SydneyPID (for discrete data)
* TartuPID (for discrete data): Implementation of the BROJA estimator
  ([Bertschinger et al., 2014, Entropy,16(4)](https://www.mdpi.com/1099-4300/16/4/2161);
   [Makkeh et al., 2017, Entropy, 19(10)](https://www.mdpi.com/1099-4300/19/10/530);
   [Makkeh et al., 2018, Entropy, 20(271)](https://www.mdpi.com/1099-4300/20/4/271))
* SxPID (for discrete data): Implementation of the shared exclusion estimator
  proposed in [Makkeh et al., 2020, arXiv:2002.03356 [cs.IT]](https://arxiv.org/abs/2002.03356)

For a list of available PID estimators and their documentation, enter:

```python
import idtxl.estimators_pid
import idtxl.estimators_multivariate_pid
help(idtxl.estimators_pid)
help(idtxl.estimators_multivariate_pid)
```
