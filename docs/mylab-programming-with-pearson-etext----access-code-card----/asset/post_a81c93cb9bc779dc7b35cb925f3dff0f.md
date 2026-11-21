
### The declaration

```
bitset<size> b;
```

creates bitset b, in which every one of the size bits is initially 0 ("off").

### The statement

```
b.set( bitNumber );
```

sets bit bitNumber of bitset b "on." The expression b.set() sets all bits in b "on."

### The statement

```
b.reset( bitNumber );
```

sets bit bitNumber of bitset b "off." The expression b.reset() sets all bits in b "off."

### The statement

```
b.flip( bitNumber );
```

"flips" bit bitNumber of bitset b (e.g., if the bit is "on", flip sets it "off"). The expression b.flip() flips all bits in b.

### The statement

```
b[ bitNumber ];
```

returns a reference to the bit bitNumber of bitset b. Similarly, `b.at( bitNumber );` performs range checking on bitNumber first. Then, if bitNumber is in range, at returns a reference to the bit. Otherwise, at throws an out_of_range exception.

### The statement

```
b.test( bitNumber );
```

performs range checking on bitNumber first. If bitNumber is in range, test returns true if the bit is on, false if it's off. Otherwise, test throws an out_of_range exception.

### The expression

```
b.size()
```

returns the number of bits in bitset b.

### The expression

```
b.count()
```

returns the number of bits that are set in bitset b.

### The expression

```
b.any()
```

returns true if any bit is set in bitset b.

### The expression

```
b.all()
```

returns true if all of the bits are set in bitset b.

### The expression

```
b.none()
```

returns true if none of the bits is set in bitset b.

The expressions

```
b == b1
b != b1
```

compare the two bitsets for equality and inequality, respectively.

Each of the bitwise assignment operators &=, |= and ^= (discussed in detail in Section 22.5) can be used to combine bitsets. For example,

```
b &= b1;
```

performs a bit-by-bit logical AND between bitsets b and b1. The result is stored in b. Bitwise logical OR and bitwise logical XOR are performed by

```
b |= b1;
b ^= b2;
```

The expression

```
b >>= n;
```

shifts the bits in bitset right by n positions.

The expression

```
b <<= n;
```

shifts the bits in bitset left by n positions.

The expressions

```
b.to_string()
b.to_ulong()
```

convert bitset b to a string and an unsigned long, respectively.

## 15.9 Wrap-Up

In this chapter, we introduced three key components of the Standard Library—containers, iterators and algorithms. You learned about the linear sequence containers, (Chapter 7), vector, deque, forward_list and list, which all represent linear data structures. We discussed the nonlinear associative containers, set, multiset, map and multimap and their unordered versions. You also saw that the container adapters stack, queue and priority_queue can be used to restrict the operations of the sequence containers vector, deque and list for the purpose of implementing the specialized data structures represented by the container adapters. You learned the categories of iterators and that each algorithm can be used with any container that supports the minimum iterator functionality that the algorithm requires. You also learned class bitset, which makes it easy to create and manipulate bit sets as a container.

The next chapter continues our discussion of the Standard Library's containers, iterators and algorithms with a detailed treatment of algorithms. You'll also learn about function pointers, function objects and C++11's new lambda expressions.

## Summary

## Section 15.1 Introduction

- The C++ Standard Library defines powerful, template-based, reusable components for common data structures, and algorithms used to process those data structures.
- There are three container-class categories—first-class containers, container adapters and near containers.
- Iterators, which have properties similar to those of pointers, are used to manipulate container elements.
- Standard Library algorithms are function templates that perform such common data manipulations as searching, sorting and comparing elements or entire containers.

## Section 15.2 Introduction to Containers

- Containers are divided into sequence containers, ordered associative containers, unordered associative containers and container adapters (p. 640).
- The sequence containers (p. 640) represent linear data structures.
- Associative containers are nonlinear containers that quickly locate elements stored in them, such as sets of values or key-value pairs (p. 641).
- Sequence containers and associative containers are collectively referred to as first-class containers.
- Class templates stack, queue and priority_queue are container adapters that enable a program to view a sequence container in a constrained manner.
- Near containers (p. 641; built-in arrays, bitsets and valarrays) exhibit capabilities similar to those of the first-class containers, but do not support all the first-class-container capabilities.
- Most containers provide similar functionality. Many operations apply to all containers, and other operations apply to subsets of similar containers.
- First-class containers define many common nested types that are used in template-based declarations of variables, parameters to functions and return values from functions.

## Section 15.3 Introduction to Iterators

- Iterators have many similarities to pointers and are used to point to first-class container elements.
- First-class container function begin (p. 644) returns an iterator pointing to the first element of a container. Function end (p. 644) returns an iterator pointer after the container’s last element (one past the end)—typically used in a loop to indicate when to terminate processing of the container’s elements.
- An istream_iterator (p. 645) is capable of extracting values in a type-safe manner from an input stream. An ostream_iterator (p. 645) is capable of inserting values in an output stream.
- A random-access iterator (p. 647) has the capabilities of a bidirectional iterator and the ability to directly access any element of the container.
- A bidirectional iterator (p. 646) has the capabilities of a forward iterator and can move backwards.
- A forward iterator (p. 646) combines the capabilities of input and output iterators.
- Input and output iterators (p. 646) can move only in the forward direction one element at a time.

## Section 15.4 Introduction to Algorithms

- The Standard Library algorithms operate on container elements only indirectly through iterators.
- Many algorithms operate on sequences of elements defined by iterators pointing to the first element of the sequence and to one element past the last element.

## Section 15.5 Sequence Containers

- The Standard Library provides sequence containers array, vector, forward_list, list and deque. Class templates array, vector and deque are built on built-in arrays. Class templates forward_list and list implement a linked-list data structure.

### Section 15.5.1 vector Sequence Container

- Function capacity (p. 652) returns the number of elements that can be stored in a vector before the vector dynamically resizes itself to accommodate more elements.
- Sequence container function push_back (p. 652) adds an element to the end of a container.
- vector member function cbegin (p. 653; new in C++11) returns a const_iterator to the vector’s first element.
- vector member function cend (p. 653; new in C++11) returns a const_iterator to the location past the last element of the vector.
- vector member function crbegin (p. 654; new in C++11) returns a const_reverse_iterator to the vector’s last element.
- vector member function crend (p. 654; new in C++11) returns a const_reverse_iterator to the location before the first element of the vector.
- As of C++11, you can ask a vector or deque to return unneeded memory to the system by calling member function shrink_to_fit (p. 654).
- As of C++11, you can use list initializers to initialize the elements of vectors and other containers.
- Algorithm copy (p. 656; from header <algorithm>) copies each element in a range starting with the location specified by its first iterator argument up to, but not including, the one specified by its second iterator argument.
- Function front (p. 656) returns a reference to the first element in a sequence container. Function begin returns an iterator pointing to the beginning of a sequence container.
- Function back (p. 656) returns a reference to the last element in a sequence container (except forward_list). Function end returns an iterator pointing to the element one past the end of a sequence container.
- Sequence container function insert (p. 657) inserts value(s) before the element at a specific location and returns an iterator pointing to the inserted item or the first of the inserted items.
- Function erase (p. 657; in all first-class containers except forward_list) removes specific element(s) from the container.
- Function empty (p. 657; in all containers and adapters) returns true if the container is empty.
- Function clear (p. 658; in all first-class containers) empties the container.

### Section 15.5.2.1 list Sequence Container

- The list sequence container (p. 658; from header <list>) implements a doubly linked list that provides an efficient implementation for inserting and deleting anywhere in the container.
- The forward_list sequence container (p. 658; from header <forward_list>) implements a singly linked list that supports only forward iterators.
- list member function push_front (p. 661) inserts values at the beginning of a list.
- list member function sort (p. 661) arranges the elements in the list in ascending order.
- list member function splice (p. 661) removes elements in one list and inserts them into another list at a specific position.
- list member function unique (p. 662) removes duplicate elements in a list.
