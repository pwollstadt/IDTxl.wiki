```python
import pickle
from idtxl.stats import network_fdr

# Set target numbers to combine
targets = [0, 1, 2]

# Load results using pickle
res_list = []
for target_id in targets:
    path = 'my_directory/res.{}.pkl'.format(str(target_id))
    res_list.append(pickle.load(open(path, 'rb')))

# Choose whether to perform FDR correction
fdr_correction = True

# Combine results
if fdr_correction:
    alpha_fdr = res_list[0].settings['alpha_fdr']
    res = network_fdr({'alpha_fdr': alpha_fdr}, *res_list)
else:
    res = res_list[0]
    res.combine_results(*res_list[1:])

# Do something with the combined results
print(res)
```