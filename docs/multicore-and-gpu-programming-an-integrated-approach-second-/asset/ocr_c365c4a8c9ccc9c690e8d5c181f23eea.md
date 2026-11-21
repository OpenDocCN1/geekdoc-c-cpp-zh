The resulting code is shown below:

# Listing 8.10: OpenMP version of Listing 8.9, with loop-carried flow dependencies treated.

```
double v = start; // now irrelevant. v can be an automatic ->
variable declared inside the loop
double sum=0;

#pragma omp parallel for reduction(+ : sum) private(v) shared(<-
step)
for (int i = 0; i < N; i++)
{
  v = i * step + start;
  sum = sum + f(v);
}
```

A second option for handling induction variables is to utilize the **linear** clause.5
The `linear` clause receives as parameter a list of variables that are going to be
treated as `firstprivate`, and their values for each iteration will be calculated
by adding to their initial value outside the loop the position of the iteration
in the iteration space. As an optional parameter, the step by which the variable
will be incremented can be supplied. The default step is one. The `linear` clause
is restricted to integers or pointer-type variables.
Using the `linear` clause, we can convert the loop in the following code:

```
int i = 0, j = 1;
float x[8];

for (int k = 0; k < N; k++)
{
  x[k] = i + j * j;
  i++;
  j += 2;
}
```

To this OpenMP version, for both i and j are induction variables:

```
#pragma omp parallel for linear(i) linear(j:2)
for (int k = 0; k < N; k++)
x[k] = i + j * j;
```

Please note that we cannot combine the two `linear` clauses into a single `linear`
(i, j:2) clause, because although it is legal, it would cause both variables
to be incremented by a step of 2.