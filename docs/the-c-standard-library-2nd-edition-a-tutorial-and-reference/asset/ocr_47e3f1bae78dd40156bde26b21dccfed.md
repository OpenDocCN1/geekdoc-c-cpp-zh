# 7.3.2 Vector Operations

# Create, Copy, and Destroy

Table 7.9 lists the constructors and destructors for vectors. You can create vectors with and without elements for initialization. If you pass only the size, the elements are created with their default constructor. Note that an explicit call of the default constructor also initializes fundamental types, such as int, with zero (see Section 3.2.1, page 37). See Section 7.1.2, page 254, for some remarks about possible initialization sources.

# Nonmodifying Operations

Table 7.10 lists all nonmodifying operations of vectors.6 See additional remarks in Section 7.1.2, page 254, and Section 7.3.1, page 270.

| Operation | Effect |
|---|---|
| c.empty() | Returns whether the container is empty (equivalent to size()==0 but might be faster) |
| c.size() | Returns the current number of elements |
| c.max_size() | Returns the maximum number of elements possible |
| c.capacity() | Returns the maximum possible number of elements without reallocation |
| c.reserve(num) | Enlarges capacity, if not enough yet6 |
| c.shrink_to_fit() | Request to reduce capacity to fit number of elements (since C++11)6 |
| c1 == c2 | Returns whether c1 is equal to c2 (calls == for the elements) |
| c1 != c2 | Returns whether c1 is not equal to c2 (equivalent to !(c1==c2)) |
| c1 < c2 | Returns whether c1 is less than c2 |
| c1 > c2 | Returns whether c1 is greater than c2 (equivalent to c2<c1) |
| c1 <= c2 | Returns whether c1 is less than or equal to c2 (equivalent to !(c2<c1)) |
| c1 >= c2 | Returns whether c1 is greater than or equal to c2 (equivalent to !(c1<c2)) |

Table 7.10. Nonmodifying Operations of Vectors

# Assignments

Table 7.11 lists the ways to assign new elements while removing all ordinary elements. The set of assign() functions matches the set of constructors. You can use different sources for assignments

6 reserve() and shrink_to_fit() manipulate the vector because they invalidate references, pointers, and iterators to elements. However, they are mentioned here because they do not manipulate the logical contents of the container.