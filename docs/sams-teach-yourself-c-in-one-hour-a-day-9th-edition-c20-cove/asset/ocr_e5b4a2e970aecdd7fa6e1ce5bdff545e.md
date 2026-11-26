```
14:     std::vector<int> tenElemInit(10, 90);
15:
16:     // Initialize vector to the contents of another
17:     std::vector<int> copyVector(tenElemInit);
18:
19:     // Vector initialized to 5 elements from another using iterators
20:     std::vector<int> partialCopy(tenElements.cbegin(),
21:                                tenElements.cbegin() + 5);
22:
23:     return 0;
24: }
```

# Analysis

This code features a template specialization of the `vector` class for type `int`; in other words, it instantiates a vector of integers. This vector, named `integers`, uses the default constructor in Line 5, which is useful when you do not know the minimal size requirements of the container—that is, when you do not know how many integers you want to hold in it. The second form of instantiation, which is shown in Line 8, uses the concept of list initialization introduced in C++11 to initialize `initVector` with three elements containing the values 202, 2017, and -1, respectively.

The vector instantiations in Lines 11 and 14 are ones where you know you need a vector that contains at least 10 elements. Note that these instantiations do not limit the size the container can grow to but just set the number of elements at initialization time.

Finally, Lines 17 and 20 demonstrate how a vector can be used to instantiate the contents of another vector—in other words, to create one `vector` object that is a copy of another vector or part of a vector. This is also a construct that works for all STL containers. The last form is the one that uses iterators. `partialCopy` contains the first five elements from `vecWithTenElements`.

# Note

> The fourth construct can work only with objects of like types. So, you could instantiate `vecArrayCopy`—a vector of integer objects using another vector of integer vectors. If one of them were to be a vector of, say, type `float`, the code would not compile.

# Inserting Elements at the End of a Vector by Using push_back()

After you instantiate a vector of integers, the obvious next task is to insert elements (integers) into it. Insertion in a vector happens at the end of the array, and elements are “pushed” to the end of the array using the member function `push_back()`:

```
vector<int> integers; // declare a vector of type int
```