
Once an iterator is defined and made to point to the beginning of the container, the items in the container at the position of the iterator can be accessed by dereferencing the iterator. An iterator can be made to move to the next item in the container by incrementing it, and if the iterator is bidirectional, it can be made to move to the previous element by decrementing it. For example, the statements

```
cout << *iter;
iter++;
```

print the value of an element in the container and then move the iterator to the next element.

Because the end iterator does not point to a legitimate element, an iterator whose value is end() should not be dereferenced. Program 16-13 illustrates the use of iterators with vector containers.

## Program 16-13

```
// This program provides a simple demonstration of the
// vector STL template.
#include <iostream>
#include <vector> // Needed to use vectors
using namespace std;

int main()
{
   vector<int> vect; // Create a vector of int

   for (int x = 0; x < 10; x++)
      vect.push_back(x*x);

   // Print everything using iterators
   vector<int>::iterator iter = vect.begin();
   while (iter != vect.end())
   {
      cout << *iter << " ";
      iter ++;
   }
   return 0;
}
```

## Program Output

0 1 4 9 16 25 36 49 64 81

Notice in Program 16-13 the inclusion of the vector header file, which is required for the vector container. The vector container is one of the simplest types of containers in the STL. In the following chapters, you will see examples using other types of containers.

## The vector Container

Table 16-4 lists a selection of member functions of the vector class template. Some of these accept iterators as parameters, and some of them return iterators as results.

## Table 16-4 Selected Member Functions of the Vector Class

| Member Function | Description |
|---|---|
| at(position) | Returns the value of the element located at position in the vector. Example: x = vect.at(5); This statement assigns the value of the element in position 5 of vect to x. |
| back() | Returns a reference to the last element in the vector. Example: cout << vect.back() << endl; |
| begin() | Returns an iterator pointing to the vector's first element. Example: iter = vect.begin(); |
| capacity() | Returns the maximum number of elements that may be stored in the vector without additional memory being allocated. (This is not the same value as returned by the size member function). Example: x = vect.capacity(); This statement assigns the capacity of vect to x. |
| clear() | Clears a vector of all its elements. Example: vect.clear(); This statement removes all the elements from vect. |
| empty() | Returns true if the vector is empty. Otherwise, it returns false. Example: if (vect.empty()) cout << "The vector is empty."; |
| end() | Returns an iterator pointing to just after the last element of the vector. Example: iter = vect.end(); |
| erase(iter) | Causes the vector element pointed to by the iterator iter to be removed. Example: vect.erase(iter); |
| erase(iter1, iter2) | Removes all vector elements in the range specified by the iterators iter1 and iter2. Example: vect.erase(iter1, iter2); |
| front() | Returns a reference to the vector's first element. Example: cout << vect.front() << endl; |
| insert(iter, value) | Inserts an element into the vector. Example: vect.insert(iter, x); This statement inserts the value x just before the element pointed to by the iterator iter. |

## Table 16-4 Selected Member Functions of the Vector Class (continued)

| Member Function | Description |
|---|---|
| `insert(iter, n, value)` | Inserts n copies of value into the vector, starting just before the position pointed to by the iterator `iter`.<br>Example:<br>`vect.insert(iter, 7, x);`<br>This statement inserts 7 copies of the value x just before the element pointed to by the iterator `iter`. |
| `pop_back()` | Removes the last element from the vector.<br>Example:<br>`vect.pop_back();`<br>This statement removes the last element of `vect`, thus reducing its size by one. |
| `push_back(value)` | Stores `value` as the new last element of the vector. If the vector is already filled to capacity, it is automatically resized.<br>Example:<br>`vect.push_back(7);`<br>This statement stores 7 as the new last element of `vect`. |
| `reverse()` | Reverses the order of the elements in the vector (the last element becomes the first element, and the first element becomes the last element.)<br>Example:<br>`vect.reverse();` |
| `resize(n)`<br>`resize(n, value)` | Resizes a vector to have n elements, where n is greater than the vector's current size. If the optional `value` argument is included, each of the new elements will be initialized with that value.<br>Example where `vect` currently has 4 elements:<br>`vect.resize(6, 99);`<br>adds two elements to the end of the vector, each initialized to 99. |
| `size()` | Returns the number of elements in the `vector`.<br>Example:<br>`cout << vect.size() << endl;` |
| `swap(vector2)` | Swaps the contents of the vector with the contents of `vector2`.<br>Example:<br>`vect1.swap(vect2);`<br>The statement above swaps the contents of `vect1` and `vect2`. |

## Algorithms

The algorithms provided by the STL are implemented as function templates and perform various operations on elements of containers. There are many algorithms in the STL; Table 16-5 lists a few of them. (The table gives only general descriptions.)

## Table 16-5 STL Algorithms

| Algorithm | Description |
| :--- | :--- |
| binary_search | Performs a binary search for an object and returns true if the object is found, false if not.<br>Example:<br>`binary_search(iter1, iter2, value);`<br>In this statement, iter1 and iter2 define a range of elements within the container. (iter1 points to the first element in the range, and iter2 points to just after the last element in the range.) The statement performs a binary search on the range of elements, searching for value. The binary_search function returns true if the element was found and false if the element was not found. |
| count | Returns the number of times a value appears in a range.<br>Example:<br>`number = count(iter1, iter2, value);`<br>In this statement, iter1 and iter2 define a range of elements within the container. (iter1 points to the first element in the range, and iter2 points to just after the last element in the range.) The statement returns the number of times value appears in the range of elements. |
| for_each | Executes a function for each element in a container.<br>Example:<br>`for_each(iter1, iter2, func);`<br>In this statement, iter1 and iter2 define a range of elements within the container. (iter1 points to the first element in the range, and iter2 points to just after the last element in the range.) The third argument, func, is the name of a function. The statement calls the function func for each element in the range, passing the element as an argument. |
| find | Finds the first object in a container that matches a value and returns an iterator to it.<br>Example:<br>`iter3 = find(iter1, iter2, value);`<br>In this statement, iter1 and iter2 define a range of elements within the container. (iter1 points to the first element in the range, and iter2 points to just after the last element in the range.) The statement searches the range of elements for value. If value is found, the function returns an iterator to the element containing it, otherwise, it returns the iterator iter2. |
| max_element | Returns an iterator to the largest object in a range.<br>Example:<br>`iter3 = max_element(iter1, iter2);`<br>In this statement, iter1 and iter2 define a range of elements within the container. (iter1 points to the first element in the range, and iter2 points to just after the last element in the range.) The statement returns an iterator to the element containing the largest value in the range. |

## Table 16-5 STL Algorithms (continued)

| Algorithm | Description |
| :--- | :--- |
| min_element | Returns an iterator to the smallest object in a range.<br>Example:<br>`iter3 = min_element(iter1, iter2);`<br>In this statement, iter1 and iter2 define a range of elements within the container. (iter1 points to the first element in the range, and iter2 points to just after the last element in the range.) The statement returns an iterator to the element containing the smallest value in the range. |
| random_shuffle | Randomly shuffles the elements of a container.<br>Example:<br>`random_shuffle(iter1, iter2);`<br>In this statement, iter1 and iter2 define a range of elements within the container. (iter1 points to the first element in the range, and iter2 points to just after the last element in the range.) The statement randomly reorders the elements in the range. |
| sort | Sorts a range of elements.<br>Example:<br>`sort(iter1, iter2);`<br>In this statement, iter1 and iter2 define a range of elements within the container. (iter1 points to the first element in the range, and iter2 points to just after the last element in the range.) The statement sorts the elements in the range in ascending order. |

> NOTE: The STL algorithms require the inclusion of the algorithm header file.

Program 16-14 demonstrates the use of the random_shuffle, sort, and binary_search algorithm templates.

## Program 16-14

```
// This program provides a simple demonstration of the
// STL algorithms.

#include <iostream>
#include <vector> // Include the vector header
#include <algorithm> // Required for STL algorithms
using namespace std;

int main()
{
    vector<int> vect; // Define a vector object
    // Use push_back to push values into the vector
