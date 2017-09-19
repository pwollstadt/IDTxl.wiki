The `stats` module provides the implementation of several statistical significance tests.

This tutorial shows how to specify the optional parameters for the five statistical significance tests used in the network inference algorithms. For a complete list of the parameters, refer to the [Documentation](https://pwollstadt.github.io/IDTxl/index.html). An account of the statistical significance tests is provided in the [Theoretical introduction](Theoretical-Introduction).

All tests offer the possibility of specifying both the number of permutations and the critical alpha level (p-value); however, notice that the toolbox will raise an error if the specified alpha level is lower than the minimum attainable p-value (1/number of permutations).

## Maximum test

```python
settings = {'n_perm_max_stat': 200,
            'alpha_max_stat': 0.05}
```

## Minimum test

```python
settings = {'n_perm_min_stat': 200,
            'alpha_min_stat': 0.05}
```

## Omnibus test

```python
settings = {'n_perm_omnibus': 500,
            'alpha_omnibus': 0.05}
```

## Sequential maximum test

```python
settings = {'n_perm_max_seq': 500,
            'alpha_max_seq': 0.05}
```

## FDR correction

```python
settings = {'fdr_correction': True,
            'alpha_fdr': 0.05,
            'correct_by_target': True}
```
