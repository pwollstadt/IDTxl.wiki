To analyse the full network, use the `analyse_network`and provide the data argument.

```python
res = network_analysis.analyse_network(data=dat)
```

This will loop over all processes in the network and analyse each of them as a target.

## Restricting the target set

It is also possible to use `analyse_network()` to analyse a subset of targets by calling

```python
res = network_analysis.analyse_network(data=dat,
                                       targets=[0, 2, 3],
                                       sources='all')
```

This call will analyse the _mTE_ into processes 0, 2, and 3, each time considering all remaining processes as potential sources.

## Restricting the potential sources set

Specific sources can be specified for a list of targets by calling

```python
res = network_analysis.analyse_network(data=dat,
                                       targets=[0, 2, 3],
                                       sources=[1, 4])
```

to analyse _mTE_ from processes 1 and 4 into 0, 2, and 3, or by calling

```python
res = network_analysis.analyse_network(data=dat,
                                       targets=[0, 2, 3],
                                       sources=[[1, 2, 3], [1], [0, 1, 2, 4]])
```

to specify individual sources for each target.