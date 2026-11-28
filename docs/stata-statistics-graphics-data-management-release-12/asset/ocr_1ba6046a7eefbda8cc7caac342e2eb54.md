For a second example, let’s pretend that you are processing a panel dataset and making calculations from matrix X within panel. Your code looks something like

```
st_view(id, ., "panelid", 0)
for (i=1; i<=rows(id); i++) {
    j = endobs(id, i)
    st_view(X, (i,j), "v1 v2 ...", 0)
    ...
}
```

where you have previously written function endobs() to be

```
scalar endobs(vector id, scalar i)
{
    scalar j
    for (j=i+1; j<=rows(id); j++) {
        if (id[j]==id[i]) return(j-1)
    }
    return(rows(id))
}
```

In any case, there could be a problem. Missing values of variable panelid might not align with missing values of variables v1, v2, etc. The result could be that observation and row numbers are not in accordance or that there appears to be a group that, in fact, has all missing data. The right way to handle the problem is

```
st_view(M, ., "panelid v1 v2 ...", 0)
st_subview(id, M, ., 1)
for (i=1; i<=rows(id); i++) {
    j = endobs(id, i)
    st_subview(X, M, (i,j), (2\\cols(M)))
    ...
}
```

# Conformability

```
st_subview(X, V, i, j):
    input:
        V:   r x c
        i:   1 x 1, 1 x m x 1, or m2 x 2
        j:   1 x 1, 1 x k, or 2 x k2
    output:
        X:   n x k
```

# Diagnostics

st_subview(X, V, i, j) aborts with error if i or j are out of range. i and j refer to row and column numbers of V, not observation and variable numbers of the underlying Stata dataset.