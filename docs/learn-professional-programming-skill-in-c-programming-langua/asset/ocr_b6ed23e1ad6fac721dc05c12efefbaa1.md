+   - Sequence Containers
+   - Associative Containers

# Sequence Containers

The sequence containers contain elements or objects in a linear sequential order. These containers store the elements or objects in a linear sequential order in consecutive memory locations like arrays. The sequence containers are further categorized into the following types:

+   - Vector Container
+   - List Container
+   - Stack Container
+   - Queue Container
+   - Deque Container

# Vector Container

A vector is a sequence container that stores elements or objects in a linear sequential order in consecutive memory locations like arrays. It stores the elements in a linear sequential order and assigns a unique index number to each element. The index number of a vector container always starts from zero. The Vector container places the first element at index 0 and the last element at index n – 1 like arrays but the main difference between arrays and vector containers is that the size of an array is fixed that is defined at the time of the declaration while the size of a vector container is not fixed because a vector container can extends its size if extra elements are assigned to it. For example, when we declare a Vector container for 10 elements and if we assign 11 elements to it then the Vector container automatically grows its size and makes a new room or new location for the 11th element. Therefore, we can say that a vector container is basically a resizable or dynamic array and it allows random access to the elements or objects. The memory requirements of vectors containers are also equivalent to the memory requirements of arrays. The header file for the STL Vector library is <vector>. The Vectors containers are more efficient and powerful than arrays because a Vector container provides various built-in functions for different operations. A vector container is represented by a keyword vector.