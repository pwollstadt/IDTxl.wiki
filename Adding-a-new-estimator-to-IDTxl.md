IDTxl is easily extendable with regards to the estimators used by the implemented algorithms. To add a new estimator, just add a function to the respective module 'estimators_XYZ.py', where 'XYZ' is the quantity to be estimated (currently these are mutual information 'mi', conditional mutual information 'cmi', transfer entropy 'te'. Functions should stick to naming conventions and must provide an interface specified below. To use the estimator, use the function name as parameter 'estimator_name' (usually in the options dictionary) when calling an algorithm.

Naming conventions for estimators are '<implementation>_<name>', where <implementation> describes the third party programming language or toolbox used, and <name> is the estimator name. For example 'jidt_kraskov' is an implementation in JIDT of the estimator developed by Kraskov.

Function interface
------------------

Estimators can be of one of two types:

 - parallel estimator: estimate quantity for several data sets in parallel
 - serial estimator: estimate quantity for one data set

If you add a new estimator, add the estimator name to the dictionary in the `is_parallel` function at the top of the estimator module `estimators_XYZ.py`. Otherwise, IDTxl will not recognize the estimator as parallel and will execute it serially per default.

**Parallel estimators** should defined as
```
def my_estimator(self, **variables, n_chunks=1, opts=None):
```
where `self` is mandatory because the function is later used as a method in the `Estimator` class ([code](https://github.com/pwollstadt/IDTxl/blob/master/idtxl/set_estimator.py)), and `n_chunks` defines the number of data sets from which the quantitiy should be estimated in parallel, for example:

```
def opencl_kraskov(self, var1, var2, conditional=None, n_chunks=1, opts=None)
```

defines a parallel Kraskov-type estimator from three variables (where the last one is optional).

**Serial estimators** should be defined in a similar fashion:
```
def my_estimator(self, **variables, opts=None):
```
