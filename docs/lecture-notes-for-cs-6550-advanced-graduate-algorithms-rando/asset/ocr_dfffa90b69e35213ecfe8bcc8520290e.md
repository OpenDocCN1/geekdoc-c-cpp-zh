# What is the probability of a false positive?

First, what's the prob. an entry H[i] is 0 or 1?

```
Pr(H[i]=0)=Pr( \forall yes, \forall j<=k, h_j(y)!=i )
= (1 - 1/n)^{km} |H|=n, |S|=m
= (1 - 1/cm)^{km} n=cm, c>=1
<= e^{-k/c}
```

in fact, (1 - 1/cm)^{km} \approx e^{-k/c} for m large

So we'll use this approximation.

# False Positive:

```
Pr(output x \in S | x \notin S) = Pr( \forall j, H[h_j(x)] = 1 )
\approx (1 - e^{-k/c})^k
```

Let f := Pr(false Positive) = (1 - e^{-k/c})^k