$n_{1/2}$ method of vector algorithm analysis is presented as a technique for rationally optimising vector algorithms, or the vector parts of more complex codes that also have unavoidable scalar parts.

A survey of vectorisation techniques with reference to the CRAY-1, CYBER 205, HITACHI S9 with IAP, CL DAP and the Denelcor HEP has been made in a monograph by Gentzsch (1984). Other publications on the topic are Wang (1980), Swarztrauber (1982), Arnold (1983), Bossavit (1984) and Neves (1984). The best known automatic vectoriser is probably that developed at the University of Illinois by Kuck (1981) and co-workers, called the *parafrase* system. Vectorisation techniques are also discussed by Yasamura *et al* (1984) and Schöbauer (1987), and the performances of three automatic vectorisers, including parafrase, are compared by Arnold (1982).

# (ii) Algorithm timing

The simplest timing assumption to make is that a vector algorithm is a sequence of vector instructions, and that the time to execute a vector instruction is linearly dependent on the length of the vector involved, and characterised by the two parameters ($r_{\infty}$, $n_{1/2}$) and the timing formula (1.4a), namely

```
$t = r_{\infty}^{-1}(n + n_{1/2})$
```

The time $T$ for the execution of the algorithm can then be written

```
$T = \sum_{i=1}^{q} r_{\infty}^{-1}(n_i + n_{1/2})$
```

where $q$ is the number of vector operations making up the algorithm and $n_i$ is the vector length of the $i$th vector operation. If the parameters $r_{\infty}$ and $n_{1/2}$ are approximately the same for all the operations, or suitable average values are taken, then $r_{\infty}$ and $n_{1/2}$ may be taken out of the summation, and equation (5.3) may be written

```
$T = r_{\infty}^{-1}(s + n_{1/2}q)$
```

where

```
$s = \sum_{i=1}^{q} n_i$
```

is the total amount of arithmetic in the algorithm.

Alternatively, the timing formula (5.4a) for the execution of an algorithm can be written in terms of the average vector length, $\bar{n}$, of the algorithm:

```
$T = r_{\infty}^{-1}q(\bar{n} + n_{1/2})$
```