Before C++11, you had to, and still can, declare the type of the iterator explicitly for read access:

colltype::const_iterator pos;
for (pos=coll.begin(); pos!=coll.end(); ++pos) {
  ...;
}

or for write access

colltype::iterator pos;
for (pos=coll.begin(); pos!=coll.end(); ++pos) {
  ...;
}

All containers except vectors and deques guarantee that iterators and references to elements remain valid if other elements are deleted. For vectors, only the elements before the point of erase remain valid.

If you remove all elements by using clear(), for vectors, deques, and strings any past-the-end iterator returned by end() or cend() may become invalid.

If you insert elements, only lists, forward lists, and associative containers guarantee that iterators or references to elements remain valid. For vectors, this guarantee is given if insertions don't exceed the capacity. For unordered containers, that guarantee is given to references in general but to iterators only when no rehashing happens, which is guaranteed as long as insertions of the number of resulting elements is less than the bucket count times the maximum load factor.

# 7.1.3 Container Types

All containers provide common type definitions, which are listed in Table 7.3.

| Type | Req | Effect |
| :--- | :--- | :--- |
| size_type | Yes | Unsigned integral type for size values |
| difference_type | Yes | Signed integral type for difference values |
| value_type | Yes | Type of the elements |
| reference | Yes | Type of element references |
| const_reference | Yes | Type of constant element references |
| iterator | Yes | Type of iterators |
| const_iterator | Yes | Type of iterators to read-only elements |
| pointer | – | Type of pointers to elements (since C++11) |
| const_pointer | – | Type of pointers to read-only elements (since C++11) |

Table 7.3. Common Types Defined by All Container Classes