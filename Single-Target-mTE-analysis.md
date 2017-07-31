In order to restrict the _mTE_ analysis to a specific target process in the system, run the `analyse_single_target` method and provide both the `data` and `target` arguments. By default, when we choose a target process (e.g. process `0`), all the other processes (excluding process `0`) will be considered as potential sources.

```python
res = network_analysis.analyse_single_target(data=dat,
                                             target=0)
```

## Specify potential sources

The optional argument `sources` can be additionally passed to the `analyse_single_target` method in order to restrict the list of potential sources taken into account in the estimation of the _mTE_.

```python
res = network_analysis.analyse_single_target(data=dat,
                                             target=0,
                                             sources=[1, 2, 3])
```
