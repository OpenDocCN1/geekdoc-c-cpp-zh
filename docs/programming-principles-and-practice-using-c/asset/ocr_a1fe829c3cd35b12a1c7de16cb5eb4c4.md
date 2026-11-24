Note that the Matrix library doesn't supply matrix operations, such as adding two 4D Matrixes or multiplying a 2D Matrix with a 1D Matrix. Doing so elegantly and efficiently is currently beyond the scope of this library. Matrix libraries of a variety of designs could be built on top of the Matrix library (see exercise 12).

# 24.5.2 1D Matrix

What can we do to the simplest Matrix, the 1D (one-dimensional) Matrix?

We can leave the number of dimensions out of a declaration because 1D is the default:

```
```
Matrix<int,1> a1(10); // a1 is a 1D Matrix of ints
Matrix<int> a1(10); // means Matrix<int,1> a(10);
```
```

So, a and a1 are of the same type (Matrix<int,1>). We can ask for the size (the number of elements) and the dimension (the number of elements in a dimension). For a 1D Matrix, those are the same.

```
```
a.size(); // number of elements in Matrix
a.dim1(); // number of elements in 1st dimension
```
```

We can ask for the elements as laid out in memory, that is, a pointer to the first element:

```
```
int* p = a.data(); // extract data as a pointer to an array
```
```

This is useful for passing Matrix data to C-style functions taking pointer arguments. We can subscript:

```
```
a(i); // ith element (fortran style), but range checked
a[i]; // ith element (C style), range checked
a(1,2); // error: a is a 1D Matrix
```
```

It is common for algorithms to refer to part of a Matrix. Such a “part” is called a slice() (a sub-Matrix or a range of elements) and we provide two versions:

![](bbox=[0.84, 0.73, 0.88, 0.76])

```
```
a.slice(i); // the elements from the a[i] to the last
a.slice(i,n); // the n elements from the a[i]to a[i+n-1]
```
```

Subscripts and slices can be used on the left-hand side of an assignment as well as on the right. They refer to the elements of their Matrix without making copies of them. For example: