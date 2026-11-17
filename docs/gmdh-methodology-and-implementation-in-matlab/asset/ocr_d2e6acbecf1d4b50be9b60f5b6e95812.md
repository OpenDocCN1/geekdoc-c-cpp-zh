# Algorithm 5.17 fitn2 function (part 4)

```
Precondition: from Algorithm 5.16.
1 function fitn2()(continued from Algorithm 5.15)
2 for l <- 1 to que do
3    err(i) = err(i) + (xin(l) - y(l))^2   ▷ compute error
4    yout = xin   ▷ assign yout from xin
5    err = err/que   ▷ cumulative error
6    fit = 1/err   ▷ fitness error
7    averfit <- mean fit   ▷ average fitness
8    sortfit <- sort fit   ▷ sorted fitness
9    return yout, xpop, fit, sortfit, averfit
```

# 5.13. Multip Function

The multip() function is the final objective evaluation function. The required parameters for this function is the input file data (xin), the problem data (y), column size of xin (xin_col), best population best_pop, the data size minus the N_Prediction value (N_trn) and the method (1, 2 or 3 of metofcal).

This function mirrors that of fitn2(), the major difference being the use of the best population in the computations. Once the function is called with the parameters, the neuron(s) counter nn is initialized. The next step involves the pairwise sorting of the best population into ascending order. If the value of the 1en array n is 2, then the neuron(s) layer is obtained directly from the best population, otherwise the layer is computed as layer = log(n)/log(2). If n is 32, then the layer is decremented by 1. The neuron(s) layer counter h is initialized to 1.

The neuron(s) is updated by neuron(s) (i + 1, h) = neuron(s)(i, j) · ((xin_col + 1) ^ (2 ^ (i - 1))) + neuron(s)(i, j + 1), with the counter h being incremented after each iteration. The major difference in this calculation is the use of the xin_col and not the problem dimension ninp.

After each iteration of the layer, the population is sorted pairwise as shown in Algorithm 5.18.