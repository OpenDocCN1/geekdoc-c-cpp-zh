or graphically:

| | 0 | 4 | 8 |
|---|---|---|---|
| | 00 | 01 | 02 | 03 | 10 | 11 | 12 | 13 | 20 | 21 | 22 | 23 |
| row 0 | 0 | 1 | 2 | 3 |

Row x is described by slice(x:4,4,1). That is, the first element of row x is the x*4th element of the vector, the next element of the row is the (x*4+1)th, etc., and there are 4 elements in each Row. For example, slice(0,4,1) describes the first row of v (row 0): 00, 01, 02, 03, and slice(1,4,1) describes the second row (row 1).

Column y is described by slice(y,3,4). That is, the first element of column y is the yth element of the vector, the next element of the column is the (y+4)th, etc., and there are 3 elements in each column. For example, slice(0,3,4) describes the first column (column 0): 00, 10, 20, and slice(1,3,4) describes the second column (column 1).

In addition to its use for simulating two-dimensional arrays, a slice can describe many other sequences. It is a fairly general way of specifying very simple sequences. This notion is explored further in §40.5.6.

One way of thinking of a slice is as an odd kind of iterator: a slice allows us to describe a sequence of indices for a valarray. We could build an STL-style iterator based on that:

```
template<typename T>
class Slice_iter {
valarray<T>& v;
slice s;
size_t curr; // index of current element
public:
T& ref(size_t t) const { return (*v)[s.start()+t*s.stride()]; }
Slice_iter(valarray<T>& vv, vv, size_t pos = 0)
:v(vv), s(ss), curr(0) { }
Slice_iter end() const { return (this,s,s.size()); }
Slice_iter& operator++() { ++curr; return *this; }
Slice_iter operator++(int) { Slice_iter t = *this; ++curr; return t; }
T& operator[](size_t i) { return ref(i); } // C-style subscript
T& operator()(size_t i) { return ref(i); } // Fortran-style subscript
T& operator*() { return ref(curr); } // current element
bool operator==(const Slice_iter& q) const
{
return curr==q.curr && s.stride()==q.s.stride() && s.start()==q.s.start();
}
}
```