# [M-5] st_dropvar() — Drop variables or observations

# Syntax

```
void st_dropvar(transmorphic rowvector vars)
void st_dropobsin(real matrix range)
void st_dropobsif(real colvector select)
void st_keepvar(transmorphic rowvector vars)
void st_keepobsin(real matrix range)
void st_keepobsif(real colvector select)
```

# Description

st_dropvar(vars) drops the variables specified. vars is a row vector that may contain either variable names or variable indices. st_dropvar() drops all variables and observations.

st_dropobs() and st_dropobsif() have to do with dropping observations.

st_dropobs(range) specifies the observations to be dropped:
st_dropobs(5) drops observation 5.
st_dropobs((5,9)) drops observations 5 through 9.
st_dropobs((5\8\12)) drops observations 5 and 8 and 12.
st_dropobs((5,7\8,11\13,13)) drops observations 5 through 7, 8 through 11, and 13.
st_dropobs(.) drops all observations (but not the variables).
st_dropobs(J(0,1,.)) drops no observations (or variables).

st_dropobsif(select) specifies a st_nobs() × 1 vector. Observations i for which select_i != 0 are dropped.

st_keepvar(), st_keepobsin(), and st_keepobsif() do the same thing, except that the variables and observations to be kept are specified.

# Remarks

To drop all variables and observations, code any of the following:

```
st_dropvar(.)
st_keepvar(J(1,0,.))
st_keepvar(J(1,0,""))
```