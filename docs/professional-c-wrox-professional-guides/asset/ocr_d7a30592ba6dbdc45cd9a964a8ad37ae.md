The standard way for the algorithms to specify what kind of iterators they need is to use the following names for the iterator template arguments: InputIterator, OutputIterator, ForwardIterator, BidirectionalIterator, and RandomAccessIterator. These names are just names; They don't provide binding type checking. Therefore, you could, for example, try to call an algorithm expecting a RandomAccessIterator by passing a bidirectional iterator. The template doesn't do type checking, so it would allow this instantiation. However, the code in the function that uses the random access iterator capabilities would fail to compile on the bidirectional iterator. Thus, the requirement is enforced, just not where you would expect. The error message can therefore be somewhat confusing. For example, attempting to use the generic sort() algorithm, which requires a random access iterator, on a list, which provides only a bidirectional iterator, gives this error in g++:

```
```
//usr/include/c++/3.2.2/bits/stl_algo.h: In function 'void
std::sort(_RandomAccessIterator, _RandomAccessIterator) [with _RandomAccessIter =
std::_List_iterator<int, int&, int*>]':
Sorting.cpp:38: instantiated from here
//usr/include/c++/3.2.2/bits/stl_algo.h:2178: no match for '
std::List<...>::operator*(int&, int&, int*>&' operator
```
```

Most of the algorithms are defined in the <algorithm> header file, but a few algorithms are located in <numeric>. They are all in the std namespace.

# Utility Algorithms

The STL provides four utility algorithms implemented as function templates: min(), max(), swap() and the C++11 minmax(). The min() and max() functions compare two elements of any type using operator< or a user-supplied binary predicate, returning a const reference to the smaller or larger element, respectively. The swap() function takes two elements of any type by reference and switches their values. With C++11, the min() and max() algorithms can be used to compare more than two values, while the minmax() algorithm returns a pair containing the minimum and the maximum value of two or more elements.

These utilities do not work on sequences of elements, so they do not take iterator parameters.

The following program demonstrates the four algorithms:

![](bbox=[0.05, 0.72, 0.1, 0.78])

```
```
int x = 4, y = 5;
cout << "x is " << x << " and y is " << y << endl;
cout << "Max is " << max(x, y) << endl;
cout << "Min is " << min(x, y) << endl;
swap(x, y);
cout << "x is " << x << " and y is " << y << endl;
cout << "Max is " << max(x, y) << endl;
cout << "Min is " << min(x, y) << endl;
// C++11: using max and min on more than two values
int x1 = 2, x2 = 9, x3 = 3, x4 = 12;
cout << "Max of 4 elements is " << max({x1,x2,x3,x4}) << endl;
cout << "Min of 4 elements is " << min({x1,x2,x3,x4}) << endl;
```
```