# Diagnostics

conj(Z) returns a real matrix if Z is real and a complex matrix if Z is complex.

conj(Z), if Z is real, returns Z itself and not a copy. This makes conj() execute instantly when applied to real matrices.

conj(A) does nothing if A is real (and hence, does not abort if A is a view).

# Also see

+   [M-5] _transpose() — Transposition in place

+   [M-4] scalar — Scalar mathematical functions