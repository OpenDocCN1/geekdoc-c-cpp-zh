![](bbox=[0.32, 0.06, 0.66, 0.31])

FIGURE 5.33: A graph-based depiction of brain functional connectivity. Nodes are select regions in the brain and edge weights are the correlation coefficient between the time courses of the nodes. The thickness of the weight is proportional to the correlation coefficient and the size of the nodes is representative of the degree (number of connections) of that node.

# 5.6.2.4 Effective Connectivity

Functional connectivity in the brain is typically studied as being nondirectional, though the underlying connections may be directional. This is due to the limitations in the functional MR imaging technology. Since we indirectly measure a neuronal signal using a (variably) lagged vascular response, the temporal lag between different regions between the neuronal signals is difficult to ascertain. With certain assumptions and physiological constraints, claims have been made about the ability to find neuronal lags as short as 100 ms using Granger causality. Using Granger causality, activity in region A is said to be caused by region B when region B’s current value can be predicted from the previous values of region A and region B. If x and y are the signals from region A and B respectively, x is caused by y when

```
x(n) = \sum_{l=-\infty}^{n-1} [a_l x(i) + b_l y(i)] (5.62)
```

where, $a_i$ and $b_i$ are constants.

Despite several reports on how effective connectivity using Granger causality is more sensitive to differences between diseases than conventional functional connectivity [32], the field is controversial and active. The primary controversy arises from the theoretical inability to measure Granger causality from a signal whose delay is uncertain.

# 5.6.2.5 Parcellation (Clustering)

For rs-fMRI, since the correlation coefficient is computed for every pair of voxel independently, no spatial priors are used while using it in 3D functional imaging data. The relationship of the connectivity with spatial neighbors can be used to find functionally homogenous regions and functional boundaries. This method provides a way to functionally parcellate the brain. The parcellation itself has been shown to be changed over development and different in diseases [94].