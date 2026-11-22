discipline, linear waiting costs, and class-dependent service rates. Although in this model the average waiting time no longer depends only on the total arrival rate, the form of the waiting-cost functions still leads to class dominance when the class utility functions are linear. We shall show this by a variant of the argument used above for the case of equal service rates (see Section 4.5.3).

Recall that the waiting-cost function for class \(i\) for this model takes the following form (cf. equation (4.3) in Section 4.1.1):

```
\( G_i(\lambda) = h_i W_i(\lambda) \)
\( = h_i \left( \frac{1}{\mu_i} + D(\lambda) \right) \) (4.77)
where
\( D(\lambda) = \frac{\sum_{k \in M} \lambda_k \mu_k / \mu_k^2}{1 - \sum_{k \in M} \lambda_k / \mu_k} . \) (4.78)
```

# 4.5.5.1 Individually Optimal Arrival Rates

We shall show that there always exists a class-dominant solution to the individual optimization problem for this model. In fact, our argument works provided only that \(G_i(\lambda)\) is given by the formula (4.77) and does not depend on the particular form of \(D(\lambda)\). The crucial property is that \(D(\lambda)\) is class independent (a consequence of our assumption that the queue discipline is FIFO).

When the utility functions take the linear form (4.55) and the waiting-cost functions are given by (4.77), an allocation, \(\lambda = (\lambda_i, i \in M)\), will be a Nash equilibrium for individually optimizing customers if and only if

```
\( r_i \le h_i / \mu_i + h_i D(\lambda) + \delta_i \)
\( r_i = h_i / \mu_i + h_i D(\lambda) + \delta_i \ , \text{if } \lambda_i > 0 \ , \)
```

for all \(i \in M\). Thus, in order to have a positive arrival rate in two classes, say \(i = 1\) and \(i = 2\), we must have

```
\( r_1 = h_1 / \mu_1 + h_1 D(\lambda) + \delta_1 \ , \) (4.79)
\( r_2 = h_2 / \mu_2 + h_2 D(\lambda) + \delta_2 \ . \) (4.80)
```

Under what circumstances can we expect there to be an arrival vector \(\lambda\) such that both (4.79) and (4.80) hold? Note first that, for an arbitrary \(\lambda\) such that

```
\( h_i D(\lambda) \le r_i - h_i / \mu_i \ , \ i = 1, 2 \ , \)
```

if we are free to choose the tells, \(\delta_1\) and \(\delta_2\), and they are permitted to be class dependent, then we can choose them such that both (4.79) and (4.80) hold for that value of \(\lambda\). (Set \(\delta_1 = r_1 - h_1 / \mu_1 - h_1 D(\lambda)\) and \(\delta_2 = r_2 - h_2 / \mu_2 - h_2 D(\lambda)\).)

On the other hand, if \(\delta_1\) and \(\delta_2\) are given, then in order for both (4.56) and (4.57) to hold, we must be able to find a value of \(\lambda\) such that

```
\( D(\lambda) = (r_1 - h_1 / \mu_1 - \delta_1) / h_1 \ , \)
\( D(\lambda) = (r_2 - h_2 / \mu_2 - \delta_2) / h_2 \ , \)
```