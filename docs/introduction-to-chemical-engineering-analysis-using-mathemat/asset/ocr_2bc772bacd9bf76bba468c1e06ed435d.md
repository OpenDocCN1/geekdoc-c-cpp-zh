```
f/@{2, 1, 0, 1}//N
```

```
{1., 1., 0.5, 1.}
```

```
{1., 1., 0.5, 1.}
```

It is important to note that for the input values of { 2, 1, 0, 1 } the transfer function yields { 1, 1, 0.5, 1 }. This happens because when x = 0 the transfer function evaluates to 0.5. Since the input is binary, we also want the output to be binary: we want to know “did the neuron fire?”, output = 1, or “did the neuron not fire?”, output = 0. An output of 0.5 is an indeterminate outcome; we have to push it to zero, or to one to be determinent. If we push its value to one, then the neuron fires with any or no input. This is not of any value to us. So, we must push the output value of 0.5 to zero. This is easy to do since the function Round by definition, and by convention, pushes the value of 0.5 to zero. Hence by also appending Round to the mapping we get a valuable result, namely:

```
f/@{2, 1, 0, 1}//N//Round
```

```
{1, 1, 0, 1}
```

This is useful because the neuron discriminates among the four input values, it does not fire if both of the inputs are zero, but does fire if one, or both, are one.

We just executed these steps interactively, or line-by-line, to understand how the artificial neuron works. But, we would not want to do this for repetitive computations, especially, if we will have multiple, successive, or continuous inputs. Instead, we will bundle all those lines into a small program, or script that is annotated here for clarity:

```
(* This is the set of all possible inputs *)
```

```
input = {{1, 1}, {1, 0}, {0, 0}, {0, 1}};
```

```
(* The Table function applies the linear combination,
sums the pairs of binary inputs and creates a vector
of single inputs, xi, for the transfer function *)
```

```
xi = Table[input[[n, 1]] + input[[n, 2]],
{n, 1, Length[input]]}
```