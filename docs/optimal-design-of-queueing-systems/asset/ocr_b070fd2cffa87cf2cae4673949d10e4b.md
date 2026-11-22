Thus we have given an example where adding a zero-cost link to a network results in each user incurring a strictly larger marginal cost associated with traversing the network under a socially optimal allocation. This result parallels that for the individually optimal flow allocation and is equally counter-intuitive. That is, we have a counterexample to the (intuitive) assertion that increasing the marginal cost at any link (facility) cannot decrease the marginal cost for each user to traverse the network under a socially optimal allocation. (Recall that this assertion is true in the special case of a system consisting of a single facility or parallel facilities, just as it is for individually optimal allocations. See Chapters 2 and 6.)

# 7.4.2 Effect on Optimal Arrival Rates for the Variable-Rate Model

This surprising behavior has consequences for the problem with a variable total arrival rate, \(\lambda\), and a concave utility function \(U(\lambda)\). Recall that for this problem the individually optimal arrival rate, \(\lambda^*\), satisfies the equation

```
\(U'(\lambda) = \pi ,\)
```

where \(\pi\) is the full price of admission. For the original network, \(\pi = \pi(\lambda)\), whereas for the network with link 5 added, \(\pi = \tilde{\pi}(\lambda)\). Now suppose the solutions to both equations,

```
\(U'(\lambda) = \pi(\lambda) ,\)
```

and

```
\(U'(\lambda) = \tilde{\pi}(\lambda) ,\)
```

occur in the interval \((2/3, 2)\), in which \(\tilde{\pi}(\lambda) > \pi(\lambda)\). Call these solutions \(\lambda^*\) and \(\tilde{\lambda}^*\), respectively. Then, since \(U'(\cdot)\) is nonincreasing and both \(\pi(\lambda)\) and \(\tilde{\pi}(\lambda)\) are increasing, it follows that

```
\(\lambda^* > \tilde{\lambda}^* .\)
```

That is, the individually optimal arrival rate decreases when the zero-cost link 5 is added to the network: adding capacity to the network actually results in fewer customers receiving service from the system under an individually optimal flow allocation.

Now consider the socially optimal arrival rate, \(\lambda^*\), which satisfies the equation

```
\(U'(\lambda) = \alpha ,\)
```

where \(\alpha\) is the marginal cost of admission. For the original network, \(\alpha = \alpha(\lambda)\), whereas for the network with link 5 added, \(\alpha = \tilde{\alpha}(\lambda)\). Now suppose the solutions to both equations,

```
\(U'(\lambda) = \alpha(\lambda) ,\)
```

and

```
\(U'(\lambda) = \tilde{\alpha}(\lambda) ,\)
```

occur in the interval \((1/3, 1)\), in which \(\tilde{\alpha}(\lambda) > \alpha(\lambda)\). Call these solutions \(\lambda^*\)