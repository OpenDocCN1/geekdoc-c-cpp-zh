+   valarray& operator=(initializer_list<T> il);
+   
+   7 Effects: Equivalent to: return *this = valarray(il);
+   
+   valarray& operator=(const T& v);
+   
+   8 Effects: Assigns v to each element of *this.
+   
+   9 Returns: *this.
+   
+   valarray& operator=(const slice_array<T>&);
+   valarray& operator=(const gslice_array<T>&);
+   valarray& operator=(const mask_array<T>&);
+   valarray& operator=(const indirect_array<T>&);
+   
+   10 Requires: The length of the array to which the argument refers equals size(). The value of an element in the left-hand side of a valarray assignment operator does not depend on the value of another element in that left-hand side.
+   
+   11 These operators allow the results of a generalized subscripting operation to be assigned directly to a valarray.

# 29.7.2.4 valarray element access [valarray.access]

+   const T& operator[](size_t n) const;
+   T& operator[](size_t n);
+   
+   1 Requires: n < size().
+   
+   2 Returns: A reference to the corresponding element of the array. [Note: The expression (a[i] = q, a[i]) == q evaluates to true for any non-const valarray<T> a, any T q, and for any size_t i such that the value of i is less than the length of a. — end note]
+   
+   3 Remarks: The expression &a[i+j] == &a[i] + j evaluates to true for all size_t i and size_t j such that i+j < a.size().
+   
+   4 The expression &a[i] == &b[j] evaluates to true for any two arrays a and b and for any size_t i and size_t j such that i < a.size() and j < b.size()). [Note: This property indicates an absence of aliasing and may be used to advantage by optimizing compilers. Compilers may take advantage of inlining, constant propagation, loop fusion, tracking of pointers obtained from operator new, and other techniques to generate efficient valarrays. — end note]
+   
+   5 The reference returned by the subscript operator for an array shall be valid until the member function resize(size_t, T) (29.7.2.8) is called for that array or until the lifetime of that array ends, whichever happens first.

# 29.7.2.5 valarray subset operations [valarray.sub]

+   1 The member operator[] is overloaded to provide several ways to select sequences of elements from among those controlled by *this. Each of these operations returns a subset of the array. The const-qualified versions return this subset as a new valarray object. The non-const versions return a class template object which has reference semantics to the original array, working in conjunction with various overloads of operator= and other assigning operators to allow selective replacement (slicing) of the controlled sequence. In each case the selected element(s) shall exist.

+   valarray operator[](slice slicearr) const;
+   
+   2 Returns: A valarray containing those elements of the controlled sequence designated by slicearr. [Example:
+   const valarray<char> v0("abcdefghijklmop", 16);
+   // v0[valarray<2, 5, 3]> returns valarray<char>("filo", 5)