Note that the type of a numeric value that is compared with the valarray has to match the type of the valarray exactly. So, using an int value to compare it with a valarray of doubles would not compile:

```
valarray<double> va(12);
...
va[va<=5] = 77; // ERROR
```

# Indirect Subsets

Indirect arrays provide the fourth and last way to define a subset of a valarray. Here, you simply define the subset of a valarray by passing an array of indices. Note that the indices that specify the subset don't have to be sorted and may occur twice.

Apart from this, indirect arrays behave the same as all valarray subsets in the following five ways:

+   1. To define a concrete subset of a valarray, you simply pass a valarray of elements of type size_t as the argument to the subscript operator of the valarray.
+   2. If the valarray is constant, the resulting expression is a new valarray.

+   3. If the valarray is nonconstant, the resulting expression is an indirect_array that represents the elements of the valarray with reference semantics:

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

+   4. For indirect_array, the assignment and computed assignment operators are provided to modify the elements of the subset.
+   5. By using type conversions, you can combine an indirect array with other valarrays and subsets of valarrays (see Section 5.2.2, page 1121).