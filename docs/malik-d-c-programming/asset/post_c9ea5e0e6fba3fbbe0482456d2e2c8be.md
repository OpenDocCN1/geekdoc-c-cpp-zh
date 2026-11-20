
## Queue

Chapter 17 discussed the data structure queue in detail. Because a queue is an important data structure, the STL provides a class to implement queues in a program. The name of the class defining the queue is `queue`, and the name of the header file containing the definition of the `class queue` is `queue`. TABLE 21-20 defines the various operations supported by the queue container class.

### TABLE 21-20 Various Operations on a queue Object

| Operation | Description |
| :--- | :--- |
| size | Returns the actual number of elements in the queue. |
| empty | Returns `true` if the queue is empty, `false` otherwise. |
| push(item) | Inserts a copy of `item` into the queue. |
| front | Returns the next—that is, first—element in the queue, but does not remove the element from the queue. This operation is implemented as a value-returning function. |
| back | Returns the last element in the queue, but does not remove the element from the queue. This operation is implemented as a value-returning function. |
| pop | Removes the next element in the queue. |

In addition to the operations size, empty, push, front, back, and pop, the queue container class provides relational operators to compare two queues. For example, the relational operator == can be used to determine whether two queues are identical.

The program in Example 21-11 illustrates how to use the queue container class.

```cpp
#include <iostream>
#include <queue>
using namespace std;
int main()
{
    queue<int> intQueue; //Line 1
    intQueue.push(26); //Line 2
    intQueue.push(18); //Line 3
    intQueue.push(50);       //Line 4
    intQueue.push(33);       //Line 5
    cout << "Line 6: The front element of intQueue: "
         << intQueue.front() << endl;   //Line 6
    cout << "Line 7: The last element of intQueue: "
         << intQueue.back() << endl;    //Line 7
    intQueue.pop();          //Line 8
    cout << "Line 9: After the pop operation, "
         << "the front element of intQueue: "
         << intQueue.front() << endl;   //Line 9
    cout << "Line 10: intQueue elements: "; //Line 10
    while (!intQueue.empty())
    {
        cout << intQueue.front() << " "; //Line 12
        intQueue.pop();                  //Line 13
    }
    cout << endl;            //Line 14
    return 0;
}
```

### Sample Run:

Line 6: The front element of intQueue: 26
Line 7: The last element of intQueue: 33
Line 9: After the pop operation, the front element of intQueue: 18
Line 10: intQueue elements: 18 50 33

The preceding output is self-explanatory. The details are left as an exercise for you.

## Containers, Associated Header Files, and Iterator Support

The previous sections discussed various types of containers. Recall that every container is a class. The definition of the class implementing a specific container is contained in the header file. TABLE 21-21 describes the container, its associated header file, and the type of iterator supported by the container.

### TABLE 21-21 Containers, Their Associated Header Files, and the Type of Iterator Supported by Each Container

| Sequence containers | Associated header file | Type of iterator support |
|---|---|---|
| vector | <vector> | Random access |
| deque | <deque> | Random access |
| list | <list> | Bidirectional |
| Associative containers | Associated header file | Type of iterator support |
| map | <map> | Bidirectional |
| multimap | <map> | Bidirectional |
| set | <set> | Bidirectional |
| multiset | <set> | Bidirectional |
| Adapters | Associated header file | Type of iterator support |
| stack | <stack> | No iterator support |
| queue | <queue> | No iterator support |
| priority queue | <queue> | No iterator support |

## Algorithms

Several operations can be defined for a container. Some of the operations are very specific to a container and, therefore, are provided as part of the container definition (that is, as member functions of the class implementing the container). However, several operations—such as find, sort, and merge—are common to all containers. These operations are provided as generic algorithms and can be applied to all containers, as well as the built-in array type. The algorithms are bound to a particular container through an iterator pair.

The generic algorithms are contained in the header file algorithm. This section describes several of these algorithms and shows how to use them in a program. Because algorithms are implemented with the help of functions, in this section, the terms function and algorithm mean the same thing.

## STL Algorithm Classification

In earlier sections, you applied various operations on a sequence container, such as `clear`, `sort`, `merge`, and so on. However, those algorithms were tied to a specific container in terms of the members of a specific class. All of those and a few others are also available in more general forms, called **generic algorithms**, and can be applied in a variety of situations. This section discusses some of these generic algorithms.

The STL contains algorithms that look only at the elements of a container and that move the elements of a container. It also has algorithms that can perform specific calculations, such as finding the sum of the elements of a numeric container. In addition, the STL contains algorithms for basic set theory operations, such as set union and intersection. You have already encountered some of the generic algorithms, such as the copy algorithm. This algorithm copies the elements from a given range of elements to another place, such as another container or the screen. The algorithms in the STL can be classified into the following categories:

- Nonmodifying algorithms
- Modifying algorithms
- Numeric algorithms
- Heap algorithms

The next four sections describe these algorithms. Most of the generic algorithms are contained in the header file `algorithm`. Certain algorithms, such as the numeric algorithms, are contained in the header file `numeric`.

### NONMODIFYING ALGORITHMS

Nonmodifying algorithms do not modify the elements of the container; they merely investigate the elements. TABLE 21-22 lists the nonmodifying algorithms.

### TABLE 21-22 Nonmodifying Algorithms

| adjacent_find | find_end | max |
|---|---|---|
| binary_search | find_first_of | max_element |
| count | find_if | min |
| count_if | for_each | min_element |
| equal | includes | search |
| equal_range | lower_bound | search_n |
| find | mismatch | upper_bound |

### MODIFYING ALGORITHMS

Modifying algorithms, as the name implies, modify the elements of the container by rearranging, removing, or changing the values of the elements. TABLE 21-23 lists the modifying algorithms.

### TABLE 21-23 Modifying Algorithms

| copy | prev_permutation | rotate_copy |
| :--- | :--- | :--- |
| copy_backward | random_shuffle | set_difference |
| fill | remove | set_intersection |
| fill_n | remove_copy | set_symmetric_difference |
| generate | remove_copy_if | set_union |
| generate_n | remove_if | sort |
| inplace_merge | replace | stable_partition |
| iter_swap | replace_copy | stable_sort |
| merge | replace_copy_if | swap |
| next_permutation | replace_if | swap_ranges |
| nth_element | reverse | transform |
| partial_sort | reverse_copy | unique |
| partial_sort_copy | rotate | unique_copy |
| partition | | |

Modifying algorithms that change the order of the elements, not their values, are also called mutating algorithms. For example, next_permutation, partition, prev_permutation, random_shuffle, reverse, reverse_copy, rotate, rotate_copy, and stable_partition are mutating algorithms.

### NUMERIC ALGORITHMS

Numeric algorithms are designed to perform numeric calculations on the elements of a container. TABLE 21-24 lists these algorithms.

### TABLE 21-24 Numeric Algorithms

| accumulate | inner_product |
| :--- | :--- |
| adjacent_difference | partial_sum |

### HEAP ALGORITHMS

A special type of sorting algorithm, called the heap sort algorithm, is used to sort the data stored in an array. In the heap sort algorithm, the array containing the data is viewed as a binary tree. Thus, a heap is a form of binary tree represented as an array. In a heap, the first element is the largest element, and the element at the ith position (if it exists) is larger than the elements at positions 2i and 2i + 1 (if they exist). In the heap sort algorithm, first the array containing the data is converted into a heap, and then the array is sorted using a special type of sorting algorithm. TABLE 21-25 lists the basic algorithms required by the heap sort algorithm.

### TABLE 21-25 Heap Algorithms

| make_heap | push_heap |
| :--- | :--- |
| pop_heap | sort_heap |

Most of the STL algorithms are explained later in this chapter. For the most part, the function prototypes of these algorithms are given along with a brief explanation of what each algorithm does. You will then learn how to use these algorithms with the help of a C++ program. The STL algorithms are very powerful and accomplish amazing results. Furthermore, they have been made general, in the sense that other than using the natural operations to manipulate containers, they allow the user to specify the manipulating criteria. For example, the natural sorting order is ascending, but the user can specify criteria to sort the container in descending order. Thus, every algorithm is typically implemented with the help of overloaded functions. Before starting to describe these algorithms, we discuss function objects, which allow the user to specify the manipulating criteria.

### Function Objects

To make the generic algorithms flexible, the STL usually provides two forms of an algorithm using the mechanism of function overloading. The first form of an algorithm uses the natural operation to accomplish this goal. In the second form, the user can specify criteria based on which algorithm processes the elements. For example, the algorithm adjacent_find searches the container and returns the position of the first two elements that are equal. In the second form of this algorithm, we can specify criteria (say, less than) to look for the first two elements, such that the second element is less than the first element.
