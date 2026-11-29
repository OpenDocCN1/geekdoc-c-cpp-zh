The ability to grow a **vector** using `push_back()` and related operations implies that low-level C-style use of `malloc()` and `realloc()` (§43.5) is as unnecessary as it is tedious and error-prone.

# 31.4.1.2 vector and Nesting

A **vector** (and similar contiguously allocated data structures) has three major advantages compared to other data structures:

+   •

The elements of a **vector** are compactly stored: there is no per-element memory overhead.

ptg10564057

The amount of memory consumed by a vec of type vector<X> is roughly

**sizeof(vector<X>)+vec.size()*sizeof(X)**. The **sizeof(vector<X>)** is about 12 bytes, which is insignificant for larger vectors.

+   •

Traversal of a **vector** is very fast. To get to the next element, the code does not have to indirect through a pointer, and modern machines are optimized for consecutive access through a **vector**-like structure. This makes linear scans of **vector** elements, as in `find()` and `copy()`, close to optimal.

+   •