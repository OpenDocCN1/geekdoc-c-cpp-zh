All do the same thing. Dropping all the variables clears the dataset.
Dropping all the observations, however, leaves the variables in place.

# Conformability

```
st_dropvar(vars), st_keepvar(vars):
vars: 1 x k
result: void

st_dropobsin(range), st_keepobsin(range):
range: k x 1 or k x 2
result: void

st_dropobsif(select), st_keepobsif(select):
select: st_nobs() x 1
result: void
```

# Diagnostics

st_dropvar(vars) and st_keepvar(vars) abort with error if any element of vars is missing unless vars is 1 x 1, in which case they drop or keep all the variables.

st_dropvar(vars) and st_keepvar(vars) abort with error if any element of vars is not a valid variable index or name, or if vars is a view. If vars is specified as names, abbreviations are not allowed.

st_dropvar() and st_keepvar() set st_updata() (see [M-5] st_updata()) unless all variables dropped are temporary; see [M-5] st_tempname().

st_dropobsin(range) and st_keepobsin(range) abort with error if any element of range is missing unless range is 1 x 1, in which case they drop or keep all the observations.

st_dropobsin(range) and st_keepobsin(range) abort with error if any element of range is not a valid observation number (is not between 1 and st_nobs()) (see [M-5] st_nobs()) inclusive or if range is a view.

st_dropobsif(select) and st_keepobsif(select) abort with error if select is a view.

st_dropobsin(), st_dropobsif(), st_keepobsin(), and st_keepobsif() set st_updata() if any observations are removed from the data.

Be aware that, after dropping any variables or observations, any previously constructed views (see [M-5] st_view()) are probably invalid because views are internally stored in terms of variable and observation numbers. Subsequent use of an invalid view may lead to unexpected results or an abort with error.

# Also see

[M-4] stata — Stata interface functions