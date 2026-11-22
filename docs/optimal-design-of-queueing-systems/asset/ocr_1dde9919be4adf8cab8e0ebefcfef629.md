this, note that the necessary and sufficient conditions for this allocation to be individually optimal are:

```
\pi = G_1(\nu_1) + G_2(\nu_2) = \nu_1 + 1 = \lambda/2 + 1 ,
\pi = G_3(\nu_3) + G_4(\nu_4) = 1 + \nu_4 = \lambda/2 + 1 ,
\pi \le G_1(\nu_1) + G_5(\nu_5) + G_4(\nu_4) = \nu_1 + 0 + \nu_4 = \lambda/2 + 0 + \lambda/2 = \lambda .
```

These conditions are satisfied if (and only if) \(\lambda \ge 2\).

Now let us compare the average cost, \(\bar{\pi}(\lambda)\), of the individually optimal allocation with link 5 included in the network to the average cost, \(\pi(\lambda)\), of the individually optimal allocation for the original network. We see that

```
\bar{\pi}(\lambda) < \pi(\lambda) , \text{for } 0 \le \lambda < 2/3 ,
\bar{\pi}(\lambda) = \pi(\lambda) , \text{for } \lambda = 2/3 ,
\bar{\pi}(\lambda) > \pi(\lambda) , \text{for } 2/3 < \lambda < 2 ,
\bar{\pi}(\lambda) = \pi(\lambda) , \text{for } \lambda \ge 2 .
```

In particular, the average cost with link 5 included exceeds that for the original network for \(2/3 < \lambda < 2\), with the maximum percentage difference (as well as the maximum percentage difference) occurring at \(\lambda = 1\), where \(\pi(\lambda) = 3/2\) and \(\bar{\pi}(\lambda) = 2\) (a 33 1/3 % difference).

Thus, as promised, we have given an example where adding a zero-cost link to a network results in each user incurring a strictly larger total cost to traverse the network under an individually optimal allocation.^\u2021 As noted above, this example is therefore a counterexample to the (intuitive) assertion that increasing the cost at any link (facility) cannot decrease the average cost for each user to traverse the network under an individually optimal allocation. (Recall that this assertion is true in the special case of a system consisting of a single facility or parallel facilities.)

What about the socially optimal allocation for the new network? In particular, does its marginal cost exceed the average cost of the individually optimal allocation?

The socially optimal allocation now also depends on \(\lambda\), and we consider three cases.

# Case 1: \(0 \le \lambda \le 1/2\)

The socially optimal allocation for this case assigns all \(\lambda\) units of flow to route 3, that is, \(\lambda_1 = \lambda_2 = 0\), \(\lambda_3 = \lambda\). The marginal cost is \(\bar{\alpha}(\lambda) = 2\lambda + 0 + 2\lambda = 4\lambda\). To see this, note that the necessary and sufficient conditions for this allocation to be a social optimum are:

```
\alpha \le 2\nu_1 + 1 = 2\lambda + 1 ,
\alpha \le 1 + 2\nu_4 = 1 + 2\lambda ,
\alpha = 2\nu_1 + 0 + 2\nu_4 = 2\lambda + 0 + 2\lambda = 4\lambda .
```

^\u2021 Brass's original example was slightly different, and more complicated. Our example is taken from Correa et al. [45].