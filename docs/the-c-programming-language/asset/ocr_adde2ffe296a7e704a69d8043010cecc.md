+   A **gslice** of a non-const valarray:
+   
+   ```cpp
+   gslice  array<T> operator[] (const gslice&);   // references to elements
+   // ...
+   valarray<char> v0 ("abcdefghijklmnop", 16);
+   valarray<char> v1 ("ABCDE", 5);
+   const valarray<size_t> len {2,3};
+   const valarray<size_t> str {7,2};
+   v0[gslice(3, len, str)] = v1;  // v0=={"abcABcBgCDjIDeFp",16}
+   ```

+   A **valarray<bool>** (a mask) of a **const** valarray:
+   
+   ```cpp
+   valarray<T> operator[] (const valarray<bool> bool) const;  // copies of elements
+   // ...
+   const valarray<char> v0 ("abcdefghijklmnop", 16);
+   const bool vb[] {false, false, true, true, false, true};
+   valarray<char> v1 {v0[valarray<bool>{vb, 6}]};    // v1=={"cdd",3}
+   ```

+   A **valarray<bool>** (a mask) of a non-const valarray:
+   
+   ```cpp
+   mask_array<T> operator[] (const valarray<bool>&);   // references to elements
+   // ...
+   valarray<char> v0 ("abcdefghijklmnop", 16);
+   valarray<char> v1 ("ABC", 3);
+   const bool vb[] {false, false, true, true, false, true};
+   v0[valarray<bool>(vb,6)] = v1;  // v0=="abABcCgGhiJklmnop",16
+   ```

+   A **valarray<size_t>** (a set of indices) of a **const** valarray:
+   
+   ```cpp
+   valarray<T> operator[] (const valarray<size_t>&) const; // references to elements
+   // ...
+   const valarray<char> v0 ("abcdefghijklmnop", 16);
+   const size_t vi[] {7, 5, 2, 3, 8};
+   valarray<char> v1 {v0[valarray<size_t> (vi,5)]};    // v1=={"hiacd",5}
+   ```

+   A **valarray<size_t>** (a set of indices) of a non-const valarray:
+   
+   ```cpp
+   indirect_array<T> operator[] (const valarray<size_t>&); // references to elements
+   // ...
+   valarray<char> v0 ("abcdefghijklmnop", 16);
+   valarray<char> v1 ("ABCDE", 5);
+   const size_t vi[] {7, 5, 2, 3, 8};
+   v0[valarray<size_t> (vi,5)] (v1);   // v0=="abCDcDEBgAEijklmnop",16
+   ```

Note that subscripting with a mask (a **valarray<bool>**) yields a **mask_array**, and subscripting with a set of indices (a **valarray<size_t>**) yields an **indirect_array**.

# 40.5.3 Operations

The purpose of **valarray** is to support computation, so a host of basic numerical operations are directly supported: