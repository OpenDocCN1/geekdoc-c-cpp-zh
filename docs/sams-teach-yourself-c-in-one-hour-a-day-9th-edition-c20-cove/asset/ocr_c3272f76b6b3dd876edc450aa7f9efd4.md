# Analysis

Listing 15.1 illustrates the use of iterators in walking through `vector` and as interfaces that help connect algorithms such as `find()` to containers like `vector` that contains the data on which the algorithm is meant to operate. The iterator object `arrIterator` is declared in Line 20 and is initialized to the beginning of the container—that is, the `vector` using the return value of the member function `begin()`. Lines 22 through 29 demonstrate how this iterator is used in a loop to locate and display the elements contained in `vector`, in a manner that is quite similar to how you can display the contents of a static array. The usage of the iterator is consistent across all STL containers. They all feature a function `begin()` that points to the first element, and a function `end()` that points to the end of the container after the last element. This also explains why the while loop in Line 22 stops at the element before `end()` and not at `end()`. Line 32 demonstrates how `find` is used to locate a value in `vector`. The result of the `find` operation is an iterator as well, and the success of the `find` is tested by comparing the iterator against the end of the container, as shown in Line 36. If an element is found, it can be displayed by dereferencing that iterator (much as a pointer would be dereferenced). The algorithm `distance` is applied to compute the offset position of the element found.

If you blindly replace all instances of `vector` with `deque` in Listing 15.1, your code will still compile and work perfectly. As you can see, iterators make it very easy to work with algorithms and containers.

# Using the Keyword auto to Let a Compiler Define Type

Listing 15.1 shows a number of iterator declarations. They look similar to this:

```
20: vector<int>::iterator arrIterator = intArray.begin();
```

This iterator type definition might look intimidating, but you can simplify this line to the following:

```
20: auto arrIterator = intArray.begin(); // compiler detects type
```

Note that a variable defined as type `auto` needs to be initialized (so the compiler can detect type, depending on the type of the value the variable is being initialized to).

# Choosing the Right Container

Clearly, an application might have requirements that can be implemented using many STL containers. There is a selection to be made, and that selection is important because a poor choice could result in performance issues and scalability bottlenecks. Therefore, it is important to evaluate the advantages and disadvantages of containers before selecting one. See Table 15.1 for more details.

Table 15.1 Properties of the STL's Container Classes