# Table 16-5 STL Algorithms (continued)

| Algorithm | Description |
| :--- | :--- |
| max_element | Returns an iterator to the largest object in a range.
Example:
iter3 = max_element(iter1, iter2);
In this statement, iter1 and iter2 define a range of elements within the container. (iter1 points to the first element in the range, and iter2 points to just after the last element in the range.) The statement returns an iterator to the element containing the largest value in the range. |
| min_element | Returns an iterator to the smallest object in a range.
Example:
iter3 = min_element(iter1, iter2);
In this statement, iter1 and iter2 define a range of elements within the container. (iter1 points to the first element in the range, and iter2 points to just after the last element in the range.) The statement returns an iterator to the element containing the smallest value in the range. |
| random_shuffle | Randomly shuffles the elements of a container.
Example:
random_shuffle(iter1, iter2);
In this statement, iter1 and iter2 define a range of elements within the container. (iter1 points to the first element in the range, and iter2 points to just after the last element in the range.) The statement randomly reorders the elements in the range. |
| sort | Sorts a range of elements.
Example:
sort(iter1, iter2);
In this statement, iter1 and iter2 define a range of elements within the container. (iter1 points to the first element in the range, and iter2 points to just after the last element in the range.) The statement sorts the elements in the range in ascending order. |

NOTE: The STL algorithms require the inclusion of the algorithm header file.

Program 16-14 demonstrates the use of the random_shuffle, sort, and binary_search algorithm templates.

```
Program 16-14

1 // This program provides a simple demonstration of the
2 // STL algorithms.
3
4 #include <iostream>
5 #include <vector> // Include the vector header
6 #include <algorithm> // Required for STL algorithms
7 using namespace std;
```