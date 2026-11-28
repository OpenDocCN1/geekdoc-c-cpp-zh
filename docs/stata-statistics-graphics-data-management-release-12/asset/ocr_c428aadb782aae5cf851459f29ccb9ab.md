The above is the same as the outline for d2 evaluators. All that differs is that v and g, which were real scalar and real rowvector in the d2 case, are now real colvector and real matrix in the gf2 case. The same applies to gf1 and gf0.

The type gf evaluators arise in statistical applications and, in such applications, there are data; that is, just knowing p is not sufficient to calculate v, g, and H. Actually, that same problem can arise when coding type d evaluators as well.

You can pass extra arguments to evaluators, whether they be d0, d1, or d2 or gf0, gf1, or gf2. The first line of all evaluators, regardless of style, is

```
void evaluator(todo, p, v, g, H)
```

If you code

```
optimize_init_argument(S, 1, X)
```

the first line becomes

```
void evaluator(todo, p, X, v, g, H)
```

If you code

```
optimize_init_argument(S, 1, X)
optimize_init_argument(S, 2, Y)
```

the first line becomes

```
void evaluator(todo, p, X, Y, v, g, H)
```

and so on, up to nine extra arguments. That is, you can specify extra arguments to be passed to your function. These extra arguments should be placed right after the parameter vector.

# Example of gf0, gf1, and gf2

You have the following data:

|   |   |
|---|---|
| 1 | .35 |
| 2 | .29 |
| 3 | .3 |
| 4 | .55 |
| 5 | .46 |
| 6 | .56 |
| 7 | .37 |
| 8 | .16 |
| 9 | .26 |
| 10 | .19 |

You believe that the data are the result of a beta distribution process with fixed parameters alpha and beta and you wish to obtain the maximum likelihood estimates of alpha and beta (a and b in what follows). The formula for the density of the beta distribution is

```
density(x) = \frac{\Gamma(a+b)}{\Gamma(a)\Gamma(b)} x^{a-1} (1-x)^{b-1}
```