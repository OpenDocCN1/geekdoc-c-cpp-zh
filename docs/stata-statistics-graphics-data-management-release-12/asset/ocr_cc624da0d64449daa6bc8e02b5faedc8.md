# Diagnostics

st_addobs(n[, nofill]) and _st_addobs(n[, nofill]) abort with error if n < 0. They do nothing if n = 0.

st_addobs() aborts with error if there is insufficient memory to add the requested number of observations.

_st_addobs() aborts with error if n < 0 but otherwise returns the appropriate Stata return code if the observations cannot be added. If they are added, 0 is returned.

st_addobs() and _st_addobs() do not set st_update() (see [M-5] st_update()): you must set it if you want it set.

# Also see

[M-4] stata — Stata interface functions