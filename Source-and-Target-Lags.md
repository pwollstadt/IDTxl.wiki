The `MultivariateTE` class requires the setting of the maximum source lag and the minimum source lag.

### Source Lag

```python
network_analysis = MultivariateTE(
        max_lag_sources=16,
        min_lag_sources=6,
        options=analysis_opts)
```

### Target Lag

By default, the maximum target lag is set to be equal to the maximum source lag, unless a different value is provided:

```python
network_analysis = MultivariateTE(
        max_lag_sources=16,
        min_lag_sources=6,
        max_lag_target=9,
        options=analysis_opts)
```

### Sub-sampling

It is also possible to only include a subset of the past samples into the candidate sets. The parameter `'tau_sources'` can be set to sub-sample the past of the sources, _i.e._ only adding every _i<sup>th</sup>_ sample. Similarly for `'tau_target'`:

```python
network_analysis = MultivariateTE(
        max_lag_sources=16,
        min_lag_sources=6,
        max_lag_target=9,
        tau_sources=2,
        tau_target=4,
        options=analysis_opts)
```

This results in the following candidate sets:

![Definition of the candidate sets](multivariate_te_tau.png)