# ## Definition of M

M, if it is declared, should be declared transmorphic. M is obtained from optimize_init() and then passed as an argument to the other optimize() functions.

```
```
optimize_init() returns M, called an optimize() problem handle. The function takes no arguments. M holds the information about the optimization problem.
```
```

# ## Setting the sample

Various optimize_init_*() functions set values for dependent variables, independent variables, etc. When you set those values, you do that either by specifying Stata variable names or by specifying Mata matrices containing the data themselves. Function optimize_init_touse() specifies the sample to be used when you specify Stata variable names.

```
```
optimize_init_touse(M, "tousevarname") specifies the name of the variable in the Stata dataset that marks the observations to be included. Observations for which the Stata variable is nonzero are included. The default is "", meaning all observations are to be used.
```
```

You need to specify tousevarname only if you specify Stata variable names in the other optimize_init_*() functions, and even then it is not required. Setting tousevar when you specify the data themselves via Mata matrices, whether views or not, has no effect.

# ## Specifying dependent variables

D and j index dependent variables:

| index | Description |
|---|---|
| D | number of dependent variables, D >= 0 |
| j | dependent variable index, 1 <= j <= D |

D and j are real scalars.

You set the dependent variables one at a time. In a particular optimization problem, you may have no dependent variables or have more dependent variables than equations.

```
```
optimize_init_depvar(M, j, y) sets the jth dependent variable to be y. y may be a string scalar containing a Stata variable name that in turn contains the values of the jth dependent variable, or y may be a real colvector directly containing the values.
```
```

```
```
optimize_init_depvars(M, D) sets the total number of dependent variables. You can set D before defining dependent variables, and that speeds execution slightly, but it is not necessary because D is automatically set to the maximum j.
```
```

# ## Specifying independent variables

Independent variables are defined within parameters or, equivalently, equations. The words parameter and equation mean the same thing. m, i, and l2 index parameters: