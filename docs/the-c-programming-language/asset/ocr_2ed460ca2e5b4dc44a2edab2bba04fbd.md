# 29.1.1 Basic Matrix Uses

Matrix<T,N> is an N-dimensional matrix of some value type **T**. It can be used like this:

```
Matrix<double,0> m0 {1}; // zero dimensions: a scalar
Matrix<double,1> m1 {1,2,3,4}; // one dimension: a vector (4 elements)
Matrix<double,2> m2 { // two dimensions (4*3 elements)
    {0,01,02,03}, // row 0
    {10,11,12,13}, // row 1
    {20,21,22,23} // row 2
};
Matrix<double,3> m3{4,7,9}; // three dimensions (4*7*9 elements), all 0-initialized
Matrix<complex<double>,17> m17; // 17 dimensions (no elements so far)
```

The element type must be something we can store. We do not require every property that we have for a floating-point number from every element type. For example:

```
Matrix<double,2> md; // OK
Matrix<cstring,2> ms; // OK: just don't try arithmetic operations
```

```
Matrix<Matrix<cint,2>,2> mm { // 3-by-2 matrix of 2-by-2 matrices
    // a matrix is a plausible "number"
    { // row 0
        {{1, 2}, {3, 4},}, // col 0
        {{4, 5}, {6, 7},}, // col 1
    },
    { // row 1
        {{8, 9}, {0, 1},}, // col 0
        {{2, 3}, {4, 5},}, // col 1
    },
    // row 2
    { // col 0
        {{1, 2}, {3, 4}},
        // col 1
        {{4, 5}, {6, 7}},
    }
};
```

Matrix arithmetic doesn't have exactly the same mathematical properties as integer or floating-point arithmetic (e.g., matrix multiplication is not commutative), so we must be careful how we use such a matrix.

As for **vector**, we use () to specify sizes and {} to specify element values (§17.3.2.1, §17.3.4.1). The number rows must match the specified number of dimensions and the number of elements in each dimension (each column) must match. For example:

```
Matrix<char,2> mc1{2,3,4}; // error: too many dimension sizes
Matrix<char,2> mc2 {
    {'1','2','3'} // error: initializer missing for second dimension
};
Matrix<char,2> mc2 {
    {'1','2','3'},
    {'4','5'} // error: element missing for third column
};
```