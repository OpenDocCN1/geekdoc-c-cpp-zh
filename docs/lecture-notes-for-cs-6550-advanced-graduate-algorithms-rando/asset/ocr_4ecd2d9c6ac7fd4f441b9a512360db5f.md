# Alg. [BJKT '04] = Bar-Yossef, Jayram, Kumar, Sivakumar & Trevisan.

+   1. Choose a random pairwise independent hash function h:[n]->[n].

(We need n to be prime so if not choose k <= p <= 2n which is prime)

Do this by choosing a,b indpt & uniformly from {0,1...p-1} & setting h(i) = a+bi mod p.

+   2. Set Z=0 & B=∅.

+   3. Process data stream S in a one-by-one manner.

For element k in S:

```
if zeros(h(k)) >= Z then:
    B = B U (h(k), zeros(h(k)))
    while |B| >= c/eps^2: (specify c below)
        Z = Z + 1
        Remove all (x,f) from B where f <= Z.
```

+   4. Output |B|/2^Z