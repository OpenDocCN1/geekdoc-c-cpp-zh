# ### 29.4.1 slice()

A simple slice as used for slice subscripting describes a mapping from an integer (subscript) to an element location (index) in terms of three values:

```
```cpp
struct slice {
    slice():start(-1), length(-1), stride(1) { }
    explicit slice(size_t s) :start(s), length(-1), stride(1) { }
    slice(size_t s, size_t l, size_t n = 1) :start(s), length(l), stride(n) { }

    size_t operator()(size_t i) const { return start+i*stride; }

    static slice all;

    size_t start;    // first index
    size_t length;   // number of indices included (can be used for range checking)
    size_t stride;   // distance between elements in sequence
};
```
```

There is a standard-library version of slice; see §40.5.4 for a more thorough discussion. This version provides notational convenience (e.g., the default values provided by the constructors).

# ### 29.4.2 Matrix Slices

A Matrix_slice is the part of the Matrix implementation that maps a set of subscripts to the location of an element. It uses the idea of generalized slices (§40.5.6):

```
```cpp
template<size_t N>
struct Matrix_slice {
    Matrix_slice() = default;              // an empty matrix: no elements

    Matrix_slice(size_t s, initializer_list<size_t> exts); // extents
    Matrix_slice(size_t s, initializer_list<size_t> exts, initializer_list<size_t> strs);// extents and strides

    template<typename... Dims>
        Matrix_slice(Dims... dims);

    template<typename... Dims,
             typename = Enable_if<All(Convertible<Dims,size_t>()...)> >
        size_t operator()(Dims... dims) const;  // calculate index from a set of subscripts

    size_t size;                // total number of elements
    size_t start;               // starting offset
    array<size_t,N> extents;    // number of elements in each dimension
    array<size_t,N> strides;    // offsets between elements in each dimension
};
```
```

In other words, a Matrix_slice describes what is considered rows and columns in a region of memory. In the usual C/C++ row-major layout of a matrix, the elements of rows are contiguous, and the elements of a column are separated by a fixed number of elements (a stride). A Matrix_slice is a function object, and its operator() does a stride calculation (§40.5.6):