number of input variables and the number of combinations, respectively. Then, for each combination, expand the inputs to a quadratic polynomial Z.

![](bbox=[0.2, 0.18, 0.8, 0.32])

Then, using the training data set, the coefficients of the polynomial (g), described previously in Eq. (1.1), are estimated for each combination in the training set. The weights of the polynomials are found by least square fitting algorithm and calculated by Eq. (1.3).

```
W = (Z^\text{T} Z)^{-1} Z^\text{T} y. (1.3)
```

_Step 3:_ The third step is to evaluate and test the output of each polynomial using the data points in the checking data. The output of each polynomial can be calculated using Eq. (1.4)

```
g = Z * W. (1.4)
```

After calculating the output of each polynomial, the regularity criteria, for each neuron in the first layer, are calculated. Based on the regularity criteria calculations, the neurons with a regularity criterion that is less than a predefined is allowed to proceed to the next layer where the outputs of the selected neurons become the new input values. On the other hand, the remaining neurons are eliminated from the network.

_Step 4:_ Finally, the whole procedure from the second step is repeated until the condition for terminating the GMDH network is satisfied. The GMDH network will stop when the lowest regularity criteria in the current layer is no longer smaller than that of the previous layer. To obtain the final GMDH model, the path of the neurons that corresponds to the lowest regularity criteria in each layer is tracked back. The flow chart that describes the GMDH algorithm is shown in Fig. 1.5.