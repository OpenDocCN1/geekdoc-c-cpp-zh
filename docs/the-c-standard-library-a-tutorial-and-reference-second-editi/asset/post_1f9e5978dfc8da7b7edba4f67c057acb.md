
using namespace std;

// print three-dimensional valarray line-by-line
template <typename T>
void printValarray3D (const valarray<T>& va, int dim1, int dim2)
{
    for (int i=0; i<va.size()/(dim1*dim2); ++i) {
        for (int j=0; j<dim2; ++j) {
            for (int k=0; k<dim1; ++k) {
                cout << va[i*dim1*dim2+j*dim1+k] << ' ';
            }
            cout << '\n';
        }
        cout << '\n';
    }
    cout << endl;
}

int main()
{
    // valarray with 24 elements
    // - two groups
    // - four rows
    // - three columns
    valarray<double> va(24);

    // fill valarray with values
    for (int i=0; i<24; ++i) {
        va[i] = i;
    }

    // print valarray
    printValarray3D (va, 3, 4);

    // we need two two-dimensional subsets of three times 3 values
    // in two 12-element arrays
    size_t lengthvalues[] = { 2, 3 };
    size_t stridevalues[] = { 12, 3 };
    valarray<size_t> length(lengthvalues,2);
    valarray<size_t> stride(stridevalues,2);

    // assign the second column of the first three rows
    // to the first column of the first three rows
    va[gslice(0,length,stride)]
      = valarray<double>(va[gslice(1,length,stride)]);
    // add and assign the third of the first three rows
    // to the first of the first three rows
    va[gslice(0,length,stride)]
      += valarray<double>(va[gslice(2,length,stride)]);
    // print valarray
    printValarray3D (va, 3, 4);
}

The program has the following output:

```
0 1 2
3 4 5
6 7 8
9 10 11

12 13 14
15 16 17
18 19 20
21 22 23

3 1 2
9 4 5
15 7 8
9 10 11

27 13 14
33 16 17
39 19 20
21 22 23
```

## Masked Subsets

Mask arrays provide another way to define a subset of a valarray. You can mask the elements by using a Boolean expression. For example, in the expression

```
va[va > 7]
```

the subexpression

```
va > 7
```

returns a valarray with the size of va, where a Boolean value states whether each element is greater than 7. The subscript operator uses the Boolean valarray to specify all elements for which the Boolean expression yields true. Thus, in the valarray va, va[va > 7]

specifies the subset of elements that is greater than 7.

Apart from this, mask arrays behave the same as all valarray subsets in the following five ways:

- 1. To define a concrete subset of a valarray, you simply pass a valarray of Boolean values as the argument to the subscript operator of the valarray.
- 2. If the valarray is constant, the resulting expression is a new valarray.
- 3. If the valarray is nonconstant, the resulting expression is a mask_array that represents the elements of the valarray with reference semantics:

```
namespace std {
template <typename T>
class mask_array;
template <typename T>
class valarray {
public:
// masking a constant valarray returns a new valarray
valarray<T> operator[] (const valarray<bool>&) const;
// masking a variable valarray returns a mask_array
mask_array<T> operator[] (const valarray<bool>&);
...
};
};
```

- 4. For mask_array, the assignment and computed assignment operators are provided to modify the elements of the subset.
- 5. By using type conversions, you can combine a mask array with other valarrays and subsets of valarrays (see Section S.2.2, page 1121).

The following program demonstrates the use of masked subsets of valarrays:

```
// num/maskarray1.cpp
#include <iostream>
#include <valarray>
using namespace std;
// print valarray line-by-line
template <typename T>
void printValarray (const valarray<T>& va, int num)
{
    for (int i=0; i<va.size()/num; ++i) {
        for (int j=0; j<num; ++j) {
            cout << va[i*num+j] << ' ';
        }
        cout << endl;
    }
}
int main()
{
//valarray with 12 elements
// - four rows
// - three columns
valarray<double> va(12);

//fill valarray with values
for (int i=0; i<12; i++) {
va[i] = i;
}

printValarray (va, 3);

//assign 77 to all values that are less than 5
va[va<5.0] = 77.0;

//add 100 to all values that are greater than 5 and less than 9
va[va>5.0 && va<9.0]
= valarray<double>(va[va>5.0 && va<9.0]) + 100.0;

printValarray (va, 3);
}
```

The program has the following output:

```
0 1 2
3 4 5
6 7 8
9 10 11

77 77 77
77 77 5
106 107 108
9 10 11
```

Note that the type of a numeric value that is compared with the valarray has to match the type of the valarray exactly. So, using an int value to compare it with a valarray of doubles would not compile:

```
valarray<double> va(12);
...
va[va<=5] = 77; // ERROR
```

## Indirect Subsets

Indirect arrays provide the fourth and last way to define a subset of a valarray. Here, you simply define the subset of a valarray by passing an array of indices. Note that the indices that specify the subset don't have to be sorted and may occur twice.

Apart from this, indirect arrays behave the same as all valarray subsets in the following five ways:

- 1. To define a concrete subset of a valarray, you simply pass a valarray of elements of type size_t as the argument to the subscript operator of the valarray.
- 2. If the valarray is constant, the resulting expression is a new valarray.
- 3. If the valarray is nonconstant, the resulting expression is an indirect_array that represents the elements of the valarray with reference semantics:

```
namespace std {
 template <typename T>
 class indirect_array;

 template <typename T>
 class valarray {
 public:
 // indexing a constant valarray returns a new valarray
 valarray<T> operator[] (const valarray<size_t>&) const;

 // indexing a variable valarray returns an indirect_array
 indirect_array<T> operator[] (const valarray<size_t>&);
 };
 ...
```

- 4. For indirect_array, the assignment and computed assignment operators are provided to modify the elements of the subset.
- 5. By using type conversions, you can combine an indirect array with other valarrays and subsets of valarrays (see Section 5.2.2, page 1121).

The following program demonstrates how to use indirect arrays:

```
// num/indirectarray1.cpp
#include <iostream>
#include <valarray>
using namespace std;

// print valarray as two-dimensional array
template <typename T>
void printValarray (const valarray<T>& va, int num)
{
    for (int i=0; i<va.size()/num; i++) {
        for (int j=0; j<num; j++) {
            cout << va[i*num+j] << ' ';
        }
        cout << endl;
    }
    cout << endl;
}

int main()
{
    // create valarray for 12 elements
    valarray<double> va(12);

    // initialize valarray by values 1.01, 2.02, ... 12.12
    for (int i=0; i<12; i++) {
        va[i] = (i+1) * 1.01;
    }
    printValarray(va,4);

    // create array of indexes
    // - note: element type has to be size_t
    valarray<size_t> idx(4);
    idx[0] = 8;
    idx[1] = 0;
    idx[2] = 3;
    idx[3] = 7;

    // use array of indexes to print the ninth, first, fourth, and eighth elements
    printValarray(valarray<double>(va[idx]), 4);
}
// change the first and fourth elements and print them again indirectly
va[0] = 11.11;
va[3] = 44.44;
printValarray(valarray<double>(va[idx]), 4);

// now select the second, third, sixth, and ninth elements
// and assign 99 to them
idx[0] = 1;
idx[1] = 2;
idx[2] = 5;
idx[3] = 8;
va[idx] = 99;

// print the whole valarray again
printValarray (va, 4);
}
```

The valarray idx is used to define the subset of the elements in valarray va. The program has the following output:

```
1.01 2.02 3.03 4.04
5.05 6.06 7.07 8.08
9.09 10.1 11.11 12.12
```

```
9.09 1.01 4.04 8.08
```

```
9.09 11.11 44.44 8.08
```

```
11.11 99 99 44.44
5.05 99 7.07 8.08
99 10.1 11.11 12.12
```

## S.2.3 Class valarray in Detail

The class template valarray<> is the core part of the valarray component. It is parametrized by the type of the elements:

```
namespace std {
    template <typename T>
    class valarray;
}
```

The size is not part of the type. Thus, in principle, you can process valarrays with different sizes and can change the size. However, changing the size of a valarray is provided only to make a two-step initialization (creating and setting the size), which is necessary to manage arrays of valarrays. Note that the result of combining valarrays of different size is undefined.

### Create, Copy, and Destroy Operations

`valarray::valarray ()`

- The default constructor.
- Creates an empty valarray.
- This constructor is provided only to enable the creation of arrays of valarrays. The next step is to give them the correct size by using the `resize()` member function.

`explicit valarray::valarray (size_t num)`

- Creates a valarray that contains `num` elements.
- The elements are initialized by their default constructors, which is 0 for fundamental data types.

`valarray::valarray (initializer-list)`

- Creates a valarray that contains the values of initializer-list.
- Available since C++11.

`valarray::valarray (const T& value, size_t num)`

- Creates a valarray that contains `num` elements.
- The elements are initialized by `value`.
- Note that the order of parameters is unusual. All other classes of the C++ standard library provide an interface in which `num` is the first parameter and `value` is the second parameter.

`valarray::valarray (const T* array, size_t num)`

- Creates a valarray that contains `num` elements.
- The elements are initialized by the values of the elements in `array`.
- The caller must ensure that `array` contains `num` elements; otherwise, the behavior is undefined.
