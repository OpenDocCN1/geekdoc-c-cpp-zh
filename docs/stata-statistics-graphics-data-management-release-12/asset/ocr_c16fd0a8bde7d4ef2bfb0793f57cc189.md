# [M-5] halton() — Generate a Halton or Hammersley set

# Syntax

```
real matrix  halton(real scalar n, real scalar d)
real matrix  halton(real scalar n, real scalar d, real scalar start)
real matrix  halton(real scalar n, real scalar d, real scalar start,
real scalar hammersley)
void         _halton(real matrix x)
void         _halton(real matrix x, real scalar start)
void         _halton(real matrix x, real scalar start,
real scalar hammersley)
real colvector ghalton(real scalar n, real scalar base, real scalar u)
```

# Description

halton(n, d) returns an n × d matrix containing a Halton set of length n and dimension d.
halton(n, d, start) does the same thing, but the first row of the returned matrix contains the sequences starting at index start. The default is start = 1.
halton(n, d, start, hammersley). with hammersley ≠ 0, returns a Hammersley set of length n and dimension d with the first row of the returned matrix containing the sequences starting at index start.
_halton() modifies the n × d matrix x so that it contains a Halton set of dimension d of length n.
_halton(x, start) does the same thing, but the first row of the returned matrix contains the sequences starting at index start. The default is start = 1.
_halton(x, start, hammersley). with hammersley ≠ 0, returns a Hammersley set of length n and dimension d with the first row of the returned matrix containing the sequences starting at index start.
ghalton(n, base, u) returns an n × 1 vector containing a (generalized) Halton sequence using base base and starting from scalar 0 ≤ u < 1. For u = 0, the standard Halton sequence is generated. If u is uniform (0, 1), a randomized Halton sequence is generated.

# Remarks

The Halton sequences are generated from the first d primes and generally have more uniform coverage over the unit cube of dimension d than that of sequences generated from pseudo-uniform random numbers. However, Halton sequences based on large primes (d > 10) can be highly correlated, and their coverage can be worse than that of the pseudorandom uniform sequences.
The Hammersley set contains the sequence (2 * i − 1)/(2 * n), i = 1, ..., n, in the first dimension and Halton sequences for dimensions 2, ..., d.