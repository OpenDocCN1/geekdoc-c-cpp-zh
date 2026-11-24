# Iterator categories (continued)

**random-access iterator** We can can iterate forward (using `++`) and backward (using `--`) and read and write (unless the elements are `const`) element values using `*` or `[]`. We can subscript and add an integer to a random-access iterator using `+` and subtract an integer using `-`. We can find the distance between two random access iterators to the same sequence by subtracting one from the other. This is the kind of iterator that **vector** offers. If `(*p).m` is valid, `p->m` can be used as a shorthand.

From the operations offered, we can see that wherever we can use an output iterator or an input iterator, we can use a forward iterator. A bidirectional iterator is also a forward iterator and a random-access iterator is also a bidirectional iterator. Graphically, we can represent the iterator categories like this:

![](bbox=[0.3, 0.41, 0.68, 0.62])

Note that since the iterator categories are not classes, this hierarchy is not a class hierarchy implemented using derivation.

# Drill

+   1. Define an array of `int`s with the ten elements { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 }.
+   2. Define a `vector<int>` with those ten elements.
+   3. Define a `list<int>` with those ten elements.
+   4. Define a second array, vector, and list, each initialized as a copy of the first array, vector, and list, respectively.
+   5. Increase the value of each element in the array by 2; increase the value of each element in the vector by 3; increase the value of each element in the list by 5.