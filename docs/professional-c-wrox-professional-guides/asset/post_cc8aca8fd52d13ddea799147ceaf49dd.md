
## Mathematical Utilities

The C++ library provides some mathematical utility classes. Although they are templatized so that you can use them with any type, they are not generally considered part of the standard template library. Unless you are using C++ for numeric computation, you will probably not need to use these utilities.

The standard library provides a complex number class, called `complex`, which provides an abstraction for working with numbers that contain both real and imaginary components.

The standard library also contains a class called `valarray`, which is similar to the `vector` class but is more optimized for high performance numerical applications. The library provides several related classes to represent the concept of vector slices. From these building blocks, it is possible to build classes to perform matrix mathematics. There is no built-in matrix class; however, there are third-party libraries like Boost that include matrix support.

C++ also provides a new way to obtain information about numeric limits, such as the maximum possible value for an integer on the current platform. In C, you could access `#defines`, such as `INT_MAX`. While those are still available in C++, you can also use the new `numeric_limits` template class defined in the `<limits>` header file. Its use is straightforward as is shown in the following code:

```
cout << "Max int value: " << numeric_limits<int>::max() << endl;
cout << "Lowest int value: " << numeric_limits<int>::lowest() << endl;
cout << "Max double value: " << numeric_limits<double>::max() << endl;
cout << "Lowest double value: " << numeric_limits<double>::lowest() << endl;
```

Code snippet from numeric_limits/numeric_limits.cpp

## C++11 Time Utilities

C++11 adds the Chrono library to the standard. It is defined in the `<chrono>` header file. This library makes it easy to work with time; for example, to time certain durations or to perform actions based on timing. The Chrono library is discussed in detail in Chapter 16.

## C++11 Random Numbers

C++ already had support for generating pseudo-random numbers; however, it was only very basic support. For example, you could not change the distribution of the generated random numbers.

C++11 adds a complete random number library, which is much more powerful than the old C++ way of generating random numbers. The new library comes with uniform random number generators, random number engines, random number engine adaptors, and random number distributions. All of these can be used to give you random numbers more suited to your problem domain, such as normal distributions, negative exponential distributions, etc.

Consult Chapter 16 for all the details on this new library.

## C++11 Compile-Time Rational Arithmetic

The compile-time rational arithmetic library is new to C++11 and provides a ratio template class defined in the <ratio> header file. This ratio class can exactly represent any finite rational number defined by a numerator and denominator. This library is discussed in Chapter 16.

## C++11 Tuples

Tuples are sequences with a fixed size that can have heterogeneous elements and are defined in the <tuple> header file. All standard template library containers discussed further in this chapter store homogeneous elements, meaning that all the elements in a container must have the same type. A tuple allows you to store elements of completely unrelated types in one object. The number and type of elements for a tuple instantiation is fixed at compile time. Tuples are discussed in Chapter 16.

## C++11 Regular Expressions

C++11 adds the concept of regular expressions to the standard library and are defined in the <regex> header file. Regular expressions make it easy to perform so-called pattern-matching, often used in text processing. Pattern-matching allows you to search special patterns in strings and optionally replace those with a new pattern. Regular expressions are discussed in Chapter 14.

## The Standard Template Library

The standard template library (STL) supports various containers and algorithms. This section briefly introduces those containers and algorithms. Later chapters will provide the coding details for using them in your programs.

### STL Containers

The STL provides implementations of commonly-used data structures such as linked lists and queues. When you use C++, you should not need to write such data structures again. The data structures are implemented using a concept called containers, which store information called elements, in a way that implements the data structure (linked list, queue, etc.) appropriately. Different data structures have different insertion, deletion, and access behavior and performance characteristics. It is important to be familiar with the data structures available so that you can choose the most appropriate one for any given task.

All the containers in the STL are templates, so you can use them to store any type, from built-in types such as int and double to your own classes. Each container instance stores only objects of one type, that is, they are homogeneous collections. There is a new type in C++11 called tuples that allows fixed-sized heterogeneous collections of objects; but for ordinary containers, you need to store objects of one type and one type only. If you need non fixed-sized heterogeneous collections, you could create a class which has multiple subclasses, and each subclass could wrap an object of your required type.

> The C++ STL containers are homogeneous: They allow elements of only one type in each container.

Note that the C++ standard specifies the *interface*, but not the *implementation*, of each container and algorithm. Thus, different vendors are free to provide different implementations. However, the standard also specifies performance requirements as part of the interface, which the implementations must meet.

This section provides an overview of the various containers available in the STL.

#### vector

A *vector* stores a sequence of elements and provides random access to these elements. You can think of a *vector* as an array of elements that grows dynamically as you insert elements and provides some bounds checking. Like an array, the elements of a *vector* are stored in contiguous memory.

> A *vector* in C++ is a synonym for a dynamic array: an array that grows and shrinks automatically in response to the number of elements it stores.

*vectors* provide fast element insertion and deletion (amortized constant time) at the end of the *vector*. Amortized constant time insertion means that most of the time insertions are done in constant time O(1). However, sometimes the *vector* needs to grow in size to accommodate new elements which have a complexity of O(N). On average this results in O(1) complexity or amortized constant time. Details are explained in Chapter 12. A *vector* has slow (linear time) insertion and deletion anywhere else, because the operation must move all the elements “down” or “up” by one to make room for the new element or to fill the space left by the deleted element. Like arrays, *vectors* provide fast (constant time) access to any of their elements.

You should use a *vector* in your programs when you need fast access to the elements, but do not plan to add or remove elements often. A good rule of thumb is to use a *vector* whenever you would have used an array. For example, a system-monitoring tool might keep a list of computer systems that it monitors in a *vector*. Only rarely would new computers be added to the list, or current computers removed from the list. However, users would often want to look up information about a particular computer, so lookup times should be fast.

> Use a *vector* instead of an array whenever possible.

There is a template specialization available for *vector<bool>* to store Boolean values in a *vector*. This specialization optimizes space allocation for the Boolean elements; however, the standard does not specify how an implementation of *vector<bool>* should optimize space. The difference between the *vector<bool>* specialization and the *bitset* discussed further in this chapter is that the *bitset* container is of fixed size.

#### list

An STL *list* is a *doubly linked list* structure. Like an array or *vector*, it stores a sequence of elements. However, unlike an array or *vector*, the elements of a *list* are not necessarily in
