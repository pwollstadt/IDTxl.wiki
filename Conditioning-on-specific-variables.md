In order to enforce the conditioning on a specific variable, include `'add_conditionals'` to the analysis options dictionary:

```python
analysis_opts = {
        'add_conditionals': 'faes'
        }
```

By setting `'add_conditionals'` to 'faes', the algorithm adds the current value of all sources to **Z** to correct for instantaneous mixing in the sources ([Faes, 2013, Entropy 15(1)](http://www.mdpi.com/1099-4300/15/1/198)). It is also possible to explicitly add variables to condition on, where variables are defined as tuples `(process index, lag)`, e.g. `(1, 3)` to include the variable in process 1 with a lag of 3 samples with respect to _Y<sub>n</sub>_.