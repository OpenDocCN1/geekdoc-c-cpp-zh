# 40.5 A Numerical Array: valarray

Much numeric work relies on relatively simple single-dimensional vectors of floating-point values.

In particular, such vectors are well supported by high-performance machine architectures, libraries relying on such vectors are in wide use, and very aggressive optimization of code using such vectors is considered essential in many fields. The valarray from <valarray> is a single-dimensional numerical array. It provides the usual numeric vector arithmetic operations for an array type plus support for slices and strides:

# Numerical Array Classes (§iso.26.6.1)

# valarray<T>

A numerical array of type T

# slice

A BLAS-like slice (start, length, and stride); §40.5.4

# slice_array<T>

A subarray identified by a slice; §40.5.5

# gslice

A slice generalized to describe a matrix

# gslice_array<T>

A submatrix identified by a generalized slice; §40.5.6

# mask_array<T>