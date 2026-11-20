+   e. Suppose `vecList` is a vector object. The expression `vecList.capacity()` returns the number of elements that can be currently added to `vecList`. (4)

+   f. The function `resize` is common to all containers. (4)

+   g. The function `end` returns the position of the last element in the container. (5)

+   h. The function `copy` is used to copy the elements from one place to another. (6)

+   i. A range-based `for` loop can be used on sequence containers even if they are declared as formal parameters to a function. (7)

+   j. In a `deque` container, elements cannot be inserted in the middle. (8)

+   k. List containers are implemented as single linked lists. (8)

+   l. Elements in an associative container are sorted according to some ordering criteria. (10)

+   m. You can use iterators to step through the elements of container adapters. (11)

+   n. A function object is a class template that overloads the function call operator. (13)

+   o. Predicate function objects return `int` values. (13)

+   p. The function `replace_if` replaces all occurrences, within a given range, of a given element with a new value. (14)

+   q. The function `adjacent_find` is used to find the first occurrence of consecutive elements that meet certain criteria. (14)

+   2. What is the difference between an STL container and an STL iterator? (2)

+   3. What is the difference between an STL container and an STL algorithm? (2)

+   4. What is the difference between a set and a multiset? (10)

+   5. What is an STL function object? (13)

+   6. Suppose that `vecList` is a vector container and:
+   `vecList = { 22, 44, 3, 90, 13, 5, 75, 80, 10, 60 }`
+   Show `vecList` after the following statement executes: (3)
+   `copy(vecList.begin() + 4, vecList.end(), vecList.begin() + 2);`

+   7. Suppose that `vecList` is a vector container and:
+   `vecList = { 14, 22, 60, 55, 12, 9, 45, 16, 25, 92, 11, 6 }`
+   Show `vecList` after the following statement executes: (3)
+   `copy(vecList.rbegin() + 1, vecList.rend(), vecList.rbegin());`