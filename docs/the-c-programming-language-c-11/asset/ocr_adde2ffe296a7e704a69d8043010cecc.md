+   * A gslice of a non-const valarray:
+     gslice_array<T> operator[]([const gslice&]); // references to elements
+     // ...
+     valarray<char> v0 {"abcdefghijklmnop",16};
+     valarray<char> v1 {"ABCDE",5};
+     const valarray<size_t> len {(2,3)};
+     const valarray<size_t> str {(7,2)};
+     v0[gslice(1,len,str)] = v1; // v0=="aBcAbEgCjDiENp",16

+   * A valarray<bool> (a mask) of a const valarray:
+     valarray<T> operator[]([const valarray<bool>&] const); // copies of elements
+     // ...
+     const valarray<char> v0 {"abcdefghijklmnop",16};
+     valarray<char> v1 {"ABCDE",5};
+     const bool vd[] {false, true, true, false, true};
+     valarray<char> v1 {v0[valarray<bool>{vb,6}]}; // v1=="cdef",3

+   * A valarray<bool> (a mask) of a non-const valarray:
+     mask_array<T> operator[]([const valarray<bool>&]); // references to elements
+     // ...
+     valarray<char> v0 {"abcdefghijklmnop",16};
+     valarray<char> v1 {"ABCDE",5};
+     const bool vd[] {false, true, true, false, true};
+     v0[valarray<bool>{vb,6}] = v1; // v0=="aBcAbEgCjDiENp",16

+   * A valarray<size_t> (a set of indices) of a const valarray:
+     valarray<T> operator[]([const valarray<size_t>&] const); // references to elements
+     // ...
+     const valarray<char> v0 {"abcdefghijklmnop",16};
+     const valarray<size_t> v1 {7,2,3};
+     const size_t vid [] {7,5,2,3,8};
+     v0[valarray<size_t> {vid,5}] = v1; // v0=="aBcAbEgCjDiENp",16

+   * A valarray<size_t> (a set of indices) of a non-const valarray:
+     indirect_array<T> operator[]([const valarray<size_t>&]); // references to elements
+     // ...
+     valarray<char> v0 {"abcdefghijklmnop",16};
+     valarray<char> v1 {"ABCDE",5};
+     const size_t vid [] {7,5,2,3,8};
+     v0[valarray<size_t> {vid,5}] = v1; // v0=="aBcAbEgCjDiENp",16

Note that subscribing with a mask (a valarray<bool>) yields a mask_array, and subscribing with a set of indices (a valarray<size_t>) yields an indirect_array.

# 40.5.3 Operations

The purpose of valarray is to support computation, so a host of basic numerical operations are directly supported: