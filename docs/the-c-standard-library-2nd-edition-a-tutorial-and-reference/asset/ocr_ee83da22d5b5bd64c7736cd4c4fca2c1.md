+   **string : pointer**
+   * The type of character pointers.
+   * It is equivalent to `allocator_type : pointer`.
+   * For type `string`, it is equivalent to `char*`.

+   **string : const_pointer**
+   * The type of constant character pointers.
+   * It is equivalent to `allocator_type : const_pointer`.
+   * For type `string`, it is equivalent to `const char*`.

+   **string : iterator**
+   * The type of iterators.
+   * The exact type is implementation defined.
+   * For type `string`, it is typically `char*`.

+   **string : const_iterator**
+   * The type of constant iterators.
+   * The exact type is implementation defined.
+   * For type `string`, it is typically `const char*`.

+   **string : reverse_iterator**
+   * The type of reverse iterators.
+   * It is equivalent to `reverse_iterator<iterator>`.

+   **string : const_reverse_iterator**
+   * The type of constant reverse iterators.
+   * It is equivalent to `reverse_iterator<const_iterator>`.

+   **static const size_type npos**
+   * A special value that indicates either "_not found_" or "_all remaining characters_."
+   * It is an unsigned integral value that is initialized by -1.
+   * Be careful when you use `npos`. See Section 13.2.12, page 680, for details.

# 13.3.2 Create, Copy, and Destroy Operations

+   **string : string ()**
+   * The default constructor.
+   * Creates an empty string.

+   **string : string (const string& str)**
+   * The copy constructor.
+   * Creates a new string as a copy of `str`.