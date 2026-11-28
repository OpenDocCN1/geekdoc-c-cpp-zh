# Type v evaluators

In some statistical applications, you will find type v evaluators more convenient to code than type d evaluators.

In statistical applications, one tends to think of a dataset of values arranged in matrix X, the rows of which are observations. The function h(p, X[, i, ...]) can be calculated for each row separately, and it is the sum of those resulting values that forms the function f(p) from which we would like to compute derivatives.

Type v evaluators are for such cases.

In a type d evaluator, you return scalar v = f(p).

In a type v evaluator, you return a column vector, v, such that colsum(v) = f(p).

The code outline for type v evaluators is the same as those for d evaluators. All that differs is that v, which is a real scalar in the d case, is now a real colvector in the v case.

# User-defined arguments

The type v evaluators arise in statistical applications and, in such applications, there are data; that is, just knowing p is not sufficient to calculate v, g, and H. Actually, that same problem can also arise when coding type d evaluators.

You can pass extra arguments to evaluators. The first line of all evaluators, regardless of type, is

```
void evaluator(p, v)
```

If you code

```
deriv_init_argument(D, 1, X)
```

the first line becomes

```
void evaluator(p, X, v)
```

If you code

```
deriv_init_argument(D, 1, X)
```

```
deriv_init_argument(D, 2, Y)
```

the first line becomes

```
void evaluator(p, X, Y, v)
```

and so on, up to nine extra arguments. That is, you can specify extra arguments to be passed to your function.