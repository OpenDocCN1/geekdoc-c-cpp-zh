
Matrix<double,2> ad2(n1,n2); // 2-dimensional
Matrix<double,3> ad3(n1,n2,n3); // 3-dimensional
ad2(3,4) = 7.5; // true multidimensional subscripting
ad3(3,4,5) = 9.2;
}

So, when you define a Matrix (an object of a Matrix class), you specify the element type and the number of dimensions. Obviously, Matrix is a template, and the element type and the number of dimensions are template parameters. The result of giving a pair of arguments to Matrix (e.g., Matrix<double,2>) is a type (a class) of which you can define objects by supplying arguments (e.g., Matrix<double,2> ad2(n1,n2)); those arguments specify the dimensions. So, ad2 is a two-dimensional array with dimensions n1 and n2, also known as an n1-by-n2 matrix. To get an element of the declared element type from a one-dimensional Matrix, you subscript with one index; to get an element of the declared element type from a two-dimensional Matrix, you subscript with two indices; and so on.

Like built-in arrays, and vectors, our Matrix indices are zero-based (rather than 1-based like Fortran arrays); that is, the elements of a Matrix are numbered [0,max), where max is the number of elements.

This is simple and "straight out of the textbook." If you have problems with this, you need to look at an appropriate math textbook, not a programmer's manual. The only "cleverness" here is that you can leave out the number of dimensions for a Matrix: "one-dimensional" is the default. Note also that we can use [] for subscripting (C and C++ style) or () for subscripting (Fortran style). Having both allows us to better deal with multiple dimensions. The [x] subscript notation always takes a single subscript, yielding the appropriate row of the Matrix; if it is an N-dimensional Matrix, a[x] is an N-1-dimensional Matrix. The (x,y,z) subscript notation takes one or more subscripts, yielding the appropriate element of the Matrix; the number of subscripts must equal the number of dimensions.

Let's see what happens when we make mistakes:

```
void f(int n1, int n2, int n3)
{
    Matrix<int,0> a0; // error: no 0D matrices

    Matrix<double,1> ad1(5);
    Matrix<int,1> ai1(5);
    Matrix<double,1> ad11(7);

    ad1(7) = 0; // Matrix_error exception (7 is out of range)
    ad1 = ai1; // error: different element types
    ad1 = ad11; // Matrix_error exception (different dimensions)

    Matrix<double,2> ad2(n1); // error: length of 2nd dimension missing
    ad2(3) = 7.5; // error: wrong number of subscripts
    ad2(1,2,3) = 7.5; // error: wrong number of subscripts

    Matrix<double,3> ad3(n1,n2,n3);
    Matrix<double,3> ad33(n1,n2,n3);
    ad3 = ad33; // Ok: same element type, same dimensions
}
```

We catch mismatches between the declared number of dimensions and their use at compile time. Range errors we catch at run time and throw a Matrix_error exception.

The first dimension is the row and the second the column, so we index a 2D matrix (two-dimensional array) with (row,column). We can also use the [row] [column] notation because subscripting a 2D matrix with a single index gives the 1D matrix that is the row. We can visualize that like this:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_933_0.png)

This Matrix will be laid out in memory in "row-first" order:

| 00 | 01 | 02 | 03 | 10 | 11 | 12 | 13 | 20 | 21 | 22 | 23 |

A Matrix "knows" its dimensions, so we can address the elements of a Matrix passed as an argument very simply:

```
void init(Matrix<int,2>& a) // initialize each element to a characteristic value
{
    for (int i=0; i<a.dim1(); ++i)
        for (int j = 0; j<a.dim2(); ++j)
            a(i,j) = 10*i+j;
}
```

```
void print(const Matrix<int,2>& a) // print the elements row by row
{
    for (int i=0; i<a.dim1(); ++i) {
        for (int j = 0; j<a.dim2(); ++j)
            cout << a(i,j) << ' ';
        cout << '\n';
    }
}
```

So, dim1() is the number of elements in the first dimension. dim2() the number of elements in the second dimension, and so on. The type of the elements and the number of dimensions are part of the Matrix type, so we cannot write a function that takes any Matrix as an argument (but we could write a template to do that):

```
void init(Matrix& a); // error: element type and number of dimensions missing
```

Note that the Matrix library doesn't supply matrix operations, such as adding two 4D Matrixes or multiplying a 2D Matrix with a 1D Matrix. Doing so elegantly and efficiently is currently beyond the scope of this library. Matrix libraries of a variety of designs could be built on top of the Matrix library (see exercise 12).

## 24.5.2 1D Matrix

What can we do to the simplest Matrix, the 1D (one-dimensional) Matrix? We can leave the number of dimensions out of a declaration because 1D is the default:

```
Matrix<int,1> a1(8);        // a1 is a 1D Matrix of ints
Matrix<int> a(8);           // means Matrix<int,1> a(8);
```

So, a and a1 are of the same type (Matrix<int, 1>). We can ask for the size (the number of elements) and the dimension (the number of elements in a dimension). For a 1D Matrix, those are the same.

```
a.size();                   // number of elements in Matrix
a.dim1();                   // number of elements in 1st dimension
```

We can ask for the elements as laid out in memory, that is, a pointer to the first element:

```
int* p = a.data(); // extract data as a pointer to an array
```

This is useful for passing Matrix data to C-style functions taking pointer arguments. We can subscript:

```
a(i);                       // ith element (Fortran style), but range checked
a[i];                       // ith element (C style), range checked
a(1,2);                     // error: a is a 1D Matrix
```

It is common for algorithms to refer to part of a Matrix. Such a “part” is called a slice() (a sub-Matrix or a range of elements) and we provide two versions:

```
a.slice(i);     // the elements from a[i] to the last
a.slice(i,n);   // the n elements from a[i] to a[i+n-1]
```

Subscripts and slices can be used on the left-hand side of an assignment as well as on the right. They refer to the elements of their Matrix without making copies of them. For example:

```
a.slice(4,4) = a.slice(0,4);   // assign first half of a to second half
```

For example, if a starts out as

```
{ 1 2 3 4 5 6 7 8 }
```

we get

```
{ 1 2 3 4 1 2 3 4 }
```

Note that the most common slices are the “initial elements” of a Matrix and the “last elements”: that is, a.slice(0,i) is the range [0:i] and a.slice(i) is the range [i:a.size()]. In particular, the example above is most easily written

```
a.slice(4) = a.slice(0,4);   // assign first half of a to second half
```

That is, the notation favors the common cases. You can specify i and n so that a.slice(i,n) is outside the range of a. However, the resulting slice will refer only to the elements actually in a. For example, a.slice(i,a.size()) refers to the range [i:a.size()), and a.slice(a.size(),i) and a.slice(a.size(),i) are empty Matrices. This happens to be a useful convention for many algorithms. We borrowed that convention from math. Obviously, a.slice(i,0) is an empty Matrix. We wouldn’t write that deliberately, but there are algorithms that are simpler if a.slice(i,n) where n happens to be 0 is an empty Matrix (rather than an error we have to avoid).

We have the usual (for C++ objects) copy operations that copy all elements:

```
Matrix<int> a2 = a;   // copy initialization
a = a2;               // copy assignment
```

We can apply a built-in operation to each element of a Matrix:

```
a *= 7;               // scaling: a[i]*=7 for each i (also +=, -=, /=, etc.)
a = 7;                // a[i]=7 for each i
```

This works for every assignment and every composite assignment operator (=, +=, -=, /=, *=, %=, ^=, &=, |=, >>=, <<=) provided the element type supports that operator. We can also apply a function to each element of a Matrix:

```
a.apply(f);       // a[i][j]=f(a[i][j]) for each element a[i][j]
a.apply(f,7);     // a[i][j]=f(a[i][j],7) for each element a[i][j]
```

The composite assignment operators and apply() modify the elements of their Matrix argument. If we instead want to create a new Matrix as the result, we can use

```
b = apply(abs,a); // make a new Matrix with b(i)==abs(a(i))
```

This abs is the standard library’s absolute value function (§24.8). Basically, apply(f,x) relates to x.apply(f) as + relates to +=. For example:

```
b = a = 7;      // b[i][j] = a[i][j] = 7 for each i
a = 7;          // a[i][j] = 7 for each i
y = apply(f,x);   // y[i][j] = f(x[i][j]) for each i
x.apply(f);       // x[i][j] = f(x[i][j]) for each i
```

Here we get a==b and x==y.

In Fortran, this second apply is called a “broadcast” function and is typically written f(x) rather than apply(f,x). To make this facility available for every function f (rather than just selected few functions as in Fortran), we need a name for the “broadcast” operation, so we (re)use apply.

In addition, to match the two-argument version of the member apply, a.apply(f,x), we provide

```
b = apply(f,a,x); // b[i][j]==f(a[i][j],x) for each i
```

For example:

```
double scale(double d, double s) { return d*s; }
b = apply(scale,a,7); // b[i][j] = a[i][j]*7 for each i
```

Note that the “freestanding” apply() takes a function that produces a result from its argument; apply() then uses that result to initialize the resulting Matrix. Typically it does not modify the Matrix to which it is applied. The member apply() differs in that it takes a function that modifies its argument; that is, it modifies elements of the Matrix to which it is applied. For example:

```
void scale_in_place(double& d, double s) { d *= s; }
b.apply(scale_in_place,7); // b[i][j] *= 7 for each i
```
