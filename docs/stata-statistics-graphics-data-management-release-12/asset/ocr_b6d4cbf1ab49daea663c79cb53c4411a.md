# Diagnostics

ghkfast_init(n, npts, dim, method) aborts with error if the dimension, dim, is greater than 20.

ghkfast(S, X, V, ...) and ghkfast_i(S, X, V, i, ...) require that V be symmetric and positive definite. If V is not positive definite, then the returned vector (scalar) is filled with missings.

# Also see

+   [M-5] ghk() — Geweke-Hajivassiliou-Keane (GHK) multivariate normal simulator

+   [M-5] halton() — Generate a Halton or Hammersley set

+   [M-4] statistical — Statistical functions