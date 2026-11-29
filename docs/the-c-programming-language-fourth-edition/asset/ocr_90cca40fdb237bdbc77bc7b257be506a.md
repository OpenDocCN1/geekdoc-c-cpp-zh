model is very commonly used to manage data that can vary in size during the lifetime of an object. The technique of acquiring resources in a constructor and releasing them in a destructor, known as Resource Acquisition Is Initialization or RAII, allows us to eliminate “naked new operations,” that is, to avoid allocations in general code and keep them buried inside the implementation of well-behaved abstractions. Similarly, “naked delete operations” should be avoided. Avoiding naked new and naked delete makes code far less error-prone and far easier to keep free of resource leaks (§5.2).

# 3.2.1.3 Initializing Containers

A container exists to hold elements, so obviously we need convenient ways of getting elements into a container. We can handle that by creating a Vector with an appropriate number of elements and then assigning to them, but typically other ways are more elegant. Here, I just mention two favorites:

+   * Initializer-list constructor: Initialize with a list of elements.

+   * **push_back()**: Add a new element at the end (at the back of) the sequence.

These can be declared like this:

```
class Vector {

public:

Vector(std::initializer_list<double>); // initialize with a list

// ...

void push_back(double);

// add element at end increasing the size by one
```