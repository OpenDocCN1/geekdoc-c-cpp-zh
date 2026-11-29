# Section 40.7.3

# Distributions

1187

Bernoulli distributions reflect sequences of tosses of coins with varying degrees of loading: Bernoulli Distributions (§iso.26.5.8.3)

Distribution Precondition

Defaults

Result

```
bernoulli_distribution(p)
```

```
0<=p<1 (0.5)
```

```
{true,false}
```

```
[ p
```

```
if b = true
```

```
P( b | p) = {1- p if b = false binomial_distribution<I>(t,p)
```

```
0 <= p <= 1 and 0 <= t
```

```
(1,0.5) [0:∞)
```

```
t]
```

```
P( i | t, p) = ( i ) pi(1 - p) t - i geometric_distribution<I>(p)
```

```
0 < p < 1 (0.5)
```

```
[0:∞)
```