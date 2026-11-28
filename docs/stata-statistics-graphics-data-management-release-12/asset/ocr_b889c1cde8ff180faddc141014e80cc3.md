# Title

# [M-5] st_tsevar() — Create time-series op.varname variables

# Syntax

```
real rowvector st_tsevar(string rowvector s)
real rowvector _st_tsevar(string rowvector s)
```

# Description

st_tsevar() is the equivalent of Stata's [TS] tsevar programming command: it generates temporary variables containing the evaluation of any op.varname combinations appearing in s.

_st_tsevar() does the same thing as st_tsevar(). The two functions differ in how they respond to invalid elements of s. st_tsevar() aborts with error, and _st_tsevar() places missing in the appropriate element of the returned result.

# Remarks

Both of these functions help achieve efficiency when using views and time-series variables. Assume that in vars, you have a list of Stata variable names, some of which might contain time-series op.varname combinations such as l.gnp. For example, vars might contain

```
vars = "gnp r l.gnp"
```

If you wanted to create in V a view on the data, you would usually code

```
st_view(V, ., vars)
```

We are not going to do that, however, because we plan to do many calculations with V and, to speed execution, we want any op.varname combinations evaluated just once, as V is created. Of course, if efficiency were our only concern, we would code

```
V = st_data(., vars)
```

Assume, however, that we have lots of data, so memory is an issue, and yet we still want as much efficiency as possible given the constraint of not copying the data. The solution is to code

```
st_view(V, ., st_tsevar(tokens(vars)))
```

st_tsevar() will create temporary variables for each op.varname combination (1.gnp in our example), and then return the Stata variable indices of each of the variables, whether newly created or already existing. If gnp was the second variable in the dataset, r was the 23rd, and in total there were 54 variables, then returned by st_tsevar() would be (2, 23, 55). Variable 55 is new, created by st_tsevar(), and it contains the values of l.gnp. The new variable is temporary and will be dropped automatically at the appropriate time.