to randomly access an element in the array when given a position, most implementations of vector keep all elements in contiguous locations. Therefore, if vector needs to resize itself, it can often reduce the performance of the application, depending on the type of the object it contains. Lesson 4, “Managing Arrays and Strings,” briefly introduced you to vector in Listing 4.4. This container is discussed extensively in Lesson 17, “STL Dynamic Array Classes.”

You can think of the STL list as STL’s implementation of a regular linked list. Although elements in list cannot be randomly accessed, as they can be in vector, list can organize elements in noncontiguous sections of memory. Therefore, std::list is not subject to the performance issues that are applicable to vector when vector needs to reallocate its internal array. The STL list class is discussed extensively in Lesson 18, “STL list and forward list.”

# Associative Containers

Associative containers are containers that store elements in a sorted order—much like a dictionary. This results in slower insertion times but presents significant advantages when it comes to searching.

The associative containers supplied by STL are

+   - `std::set`: Stores unique values sorted on insertion in a container featuring logarithmic complexity.
+   - `std::unordered set`: Stores unique values sorted on insertion in a container featuring near-constant-time complexity.
+   - `std::map`: Stores key/value pairs sorted by their unique keys in a container with logarithmic complexity.
+   - `std::unordered map`: Stores key/value pairs sorted by their unique keys in a container with near-constant-time complexity.
+   - `std::multiset`: Akin to `set` and also supports the ability to store multiple items that have the same value; that is, the value doesn’t need to be unique.
+   - `std::unordered multiset`: Akin to `unordered set` and also supports the ability to store multiple items that have the same value; that is, the value doesn’t need to be unique. Features constant-time complexity.
+   - `std::multimap`: Akin to a `map` and also supports the ability to store key/value pairs where keys don’t need to be unique.
+   - `std::unordered multimap`: Akin to a `unordered map` and also supports the ability to store key/value pairs where keys don’t need to be unique. Features constant-time complexity.

# Note

> Complexity in this case is an indication of the performance of the container in relation to the number of elements contained by it. Therefore, when we speak of constant-time complexity, as with std::unordered map, we mean that the performance of the container is unrelated to the number of elements