
- 19. Suppose a value is repeated in the array that the binary search algorithm searches. If you search for that value, which index is returned?

- 20. How can you modify the binary search algorithm to return the lowest index at which a (possibly repeated) value occurs? (Hint: If the range has length 1, the answer is easy. If a[mid] < value, then you know the lowest value must be in the upper half.)

**Practice It** Now you can try these exercises at the end of the chapter: R12.16, P12.12, P12.8.

## Library Functions for Sorting and Binary Search

![](img/a735f9b626e35f219906b2e4385b73b7_555_0.png)

If you need to sort or search values in your own programs, there is no need to implement your own algorithms. You can simply use functions in the C++ library. This note gives you a brief overview of the library functions for sorting and binary search. For more information on using library algorithms, see Big C++, 2nd ed., by Cay Horstmann and Tim Budd (John Wiley & Sons, Inc., 2009).

You sort an array by calling the sort function with a pointer to the beginning and the end of the array:

```
sort(a, a + size);
```

Here size is the size of the array. For example,

```
int a[5] = { 60, 47, 70, 39, 6 };
sort(a, a + 5); // Now a contains 6, 39, 47, 60, 70
```

For a vector, the call looks slightly different:

```
sort(v.begin(), v.end());
```

The expressions v.begin() and v.end() are iterators that denote the beginning and ending positions of the vector. (As you will see in the next chapter, an iterator denotes a position in a container.)

If you have a sorted array or vector, you can use the library's binary_search function to test whether it contains a given value. For example, the call

```
binary_search(a, a + size, value)
```

returns true if the array contains a value. (Unlike our binary search function from Section 12.6, the library function does not return the position where the value was found.)

To search a vector, you call

```
binary_search(v.begin(), v.end(), value)
```

To use the sort or binary_search functions, you must include the <algorithm> header.

## Defining an Ordering for Sorting Objects

![](img/a735f9b626e35f219906b2e4385b73b7_555_1.png)

When you use the sort library function, you must ensure that it is able to compare elements. Suppose that you want to sort an array of Employee objects. The compiler will complain that it does not know how to compare two employees.

There are several ways to overcome this problem. The simplest is to define the < operator for Employee objects:

```
bool operator<(const Employee& a, const Employee& b)
{
    return a.get_salary() < b.get_salary();
}
```

The curious name operator< indicates that this function defines a comparison operator. (See ch12/stlsort1/stl1.cpp for an example program.) For more information about defining your own operators, see Big C++, 2nd ed., by Cay Horstmann and Tim Budd, Chapter 14 (John Wiley & Sons, Inc, 2009). This operator compares employees by salary. If you call sort to sort an array of employees, they will be sorted by increasing salary.

![](img/a735f9b626e35f219906b2e4385b73b7_556_0.png)

## Random Fact 12.1 Cataloging Your Necktie Collection

People and companies use computers to organize just about every aspect of their lives. On the whole, computers are tremendously good for collecting and analyzing data. In fact, the power offered by computers and their software was one of the major reasons for wanting to learn about computer programming. It is easy to lose sight of the fact that using a computer is not always the best solution to a problem. In 1983, the author John Beer wrote about a person who had come up with a novel use for the personal computer that had recently become available. He wanted to catalog his necktie collection, putting descriptions of the ties into a database and generating reports that listed them by color, price, or style. We can hope he had another use to justify the purchase of a piece of equipment worth several thousand dollars, but that particular application was so dear to his heart that he wanted the world to know about it. Perhaps not surprisingly, few other computer users shared that excitement, and you don't find the shelves of your local software store lined with necktie-cataloging software.

The phenomenon of using technology for its own sake is quite widespread. In the "Internet bubble" of 2000, hundreds of companies were founded on the premise that the Internet made it technologically possible to order items such as groceries and pet food from a home computer, and therefore the traditional stores would be replaced by web stores. However, technological feasibility did not ensure economic success. Trucking groceries and pet food to individual homes was expensive, and few customers were willing to pay a premium for the added convenience. Many elementary schools spend tremendous resources to bring computers and the Internet into the classroom. Indeed, it is easy to understand why teachers, school administrators, parents, politicians and equipment vendors are in favor of computers in classrooms. Isn't computer literacy absolutely essential for youngsters in the new millennium? Isn't it particularly important to give low-income kids, whose parents may not be able to afford a master computer, the opportunity to master computer skills? However, the total cost of running networked far exceeds the purchase cost of the equipment. Some schools have had to make hard choices—should they lay off librarians and art instructors to hire more computer technicians, or should they let the equipment become useless? It is easy to get caught up in the technology hype without questioning whether the educational benefits justify the cost. As computer programmers, we like to computerize everything. As computer professionals, though, we owe it to our employers and clients to understand which problems they want to solve and to deploy computers and software only where they add more value than cost.

## CHAPTER SUMMARY

### Describe the selection sort algorithm.

- The selection sort algorithm sorts an array by repeatedly finding the smallest element of the unsorted tail region and moving it to the front.

### Measure the running time of a function.

- To measure the running time of a function, get the current time immediately before and after the function call.

### Use the big-Oh notation to describe the running time of an algorithm.

- Computer scientists use big-Oh notation to describe how fast a function grows.
- Selection sort is an O(n^2) algorithm. Doubling the data set means a fourfold increase in processing time.

### Describe the merge sort algorithm.

- The merge sort algorithm sorts an array by cutting the array in half, recursively sorting each half, then merging the sorted halves.

### Contrast the running times of the merge sort and selection sort algorithms.

- Merge sort is an O(n log(n)) algorithm. The n log(n) function grows much more slowly than n^2.

### Describe the linear search and binary search algorithms and their running times.

- A linear search examines all values in an array until it finds a match or reaches the end.
- A linear search locates a value in an array in O(n) steps.
- A binary search locates a value in a sorted array by determining whether the value occurs in the first or second half, then repeating the search in one of the halves.
- A binary search locates a value in an array in O(log(n)) steps.

## REVIEW EXERCISES

### R12.1

Checking against off-by-one errors. When writing the selection sort algorithm of Section 12.1, a programmer must make the usual choices of < against <=, size against size - 1, and next against next + 1. This is fertile ground for off-by-one errors. Make code walkthroughs of the algorithm with arrays of length 0, 1, 2, and 3 and check carefully that all index values are correct.

### R12.2

What is the difference between searching and sorting?

### R12.3

For the following expressions, what is the order of the growth of each?

- a. n^2 + 2n + 1
- b. n^10 + 9n^3 + 20n^8 + 145n^7
- c. (n + 1)^4
- d. (n^2 + n)^2
- e. n + 0.001n^3
- f. n^3 - 1000n^2 + 10^9
- g. n + log(n)
- h. n^2 + n log(n)
- i. (2^n + n^2) / (n^2 + 2n)
- j. (n^2 + 0.75) / (n^2 + 0.75)
