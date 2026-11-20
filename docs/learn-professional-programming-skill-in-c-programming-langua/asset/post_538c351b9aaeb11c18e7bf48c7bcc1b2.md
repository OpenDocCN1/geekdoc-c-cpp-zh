
## The Standard Template Library

The Standard Template Library (STL) is a software library in C++ programming language that provides the various built-in template based container classes. The STL is a set of abstract data types, functions, and algorithms designed to handle user-specified data types. The STL is a built-in library of template-based container classes. These container classes contain vectors, lists, queues, deques, stacks, set, multiset, map, multimap, hash map, and hash multimap. Each container class of the STL is a built-in template that can be instantiated to contain any type of object and they provide the idea of the generic programming mechanism. The STL also includes a large collection of common algorithms that manipulate the data stored in the containers. The main feature of the STL is that it gives a programming methodology to write error free programs. The STL contents are already tested, debugged, and stored in their appropriate header files for the future use. Each object of the STL has its own header file and all STL objects are defined within the namespace std. Therefore, we must either prefix all references to the object template with the std:: or include "using namespace std;" at the top of every program. The STL library provides the following three main and important components:

- Containers
- Iterators
- Algorithm

## Containers

A container is a built-in template class that allows us to organize and store the collection of related elements or objects of an arbitrary type. The container manages the storage space for its elements or objects and provides various member functions to access the elements or object either directly or through iterators. The containers classes organize and store the elements or objects either in a linear sequential order like arrays or in the form of non-linear sequential order like trees. The Containers classes are further divided into the following two types:

- Sequence Containers
- Associative Containers

## Sequence Containers

The sequence containers contain elements or objects in a linear sequential order. These containers store the elements or objects in a linear sequential order in consecutive memory locations like arrays. The sequence containers are further categorized into the following types:

- Vector Container
- List Container
- Stack Container
- Queue Container
- Deque Container

## Vector Container

A vector is a sequence container that stores elements or objects in a linear sequential order in consecutive memory locations like arrays. It stores the elements in a linear sequential order and assigns a unique index number to each element. The index number of a vector container always starts from zero. The Vector container places the first element at index 0 and the last element at index n – 1 like arrays but the main difference between arrays and vector containers is that the size of an array is fixed that is defined at the time of the declaration while the size of a vector container is not fixed because a vector container can extend its size if extra elements are assigned to it. For example, when we declare a Vector container for 10 elements and if we assign 11 elements to it then the Vector container automatically grows its size and makes a new room or new location for the 11th element. Therefore, we can say that a vector container is basically a resizable or dynamic array and it allows random access to the elements or objects. The memory requirements of vectors containers are also equivalent to the memory requirements of arrays. The header file for the STL Vector library is <vector>. The Vector containers are more efficient and powerful than arrays because a Vector container provides various built-in functions for different operations. A vector container is represented by a keyword vector.

## The Declaration of Vectors Containers

A vector container can be declared from the constructors of the vector container class. A vector container class is represented by a keyword vector. We can declare any type of vector container by specifying the data type within < and > operators. Following are the general declarations of the vectors containers:

| Description | Declaration |
|---|---|
| The Declaration of a Vector container of unspecified size | vector <data_type> vector_name; |
| The Declaration of a Vector container of a specified size | vector <data_type> vector_name(vector_size); |

In the above declarations the vector indicates a built-in keyword that is used to declare a vector container, the data_type indicates the type of the vector container we want to declare, the vector_name indicates a user-defined name of the vector container we want to declare, and the vector_size indicates the size of the vector container we want to declare. In the above declarations the first declaration of vector container declares a vector container of unspecified size that can store any number of elements or objects while the second declaration of vector container declares a vector container of a specified size that can store limited elements or objects according to the size specified at the time of the declaration using the vector_size. For example, to declare a vector container for 10 integer elements the following declaration of the vector container is used:

```
vector <int> v(10);
```

Similarly, to declare a vector container for 10 float elements the following declaration of the vector container is used:

```
vector <float> v(10);
```

## The member Functions of Vector Container

A vector container class provides different member functions that are used to perform different operations on a vector container such as insert new elements or object in a vector, delete elements or objects from a vector, determines the size of a vector, change the size of a vector etc. The STL vector container class provides the following built-in functions:

| Function | Description and Declarations |
| :--- | :--- |
| assign() | This function is used to assign new contents or elements to a vector container and replaces all its current contents or elements with the new contents or elements. Following is its general declaration:<br>void assign ( Iterator start_position, Iterator end_position );<br>This function takes two arguments start_position and end_position of iterator type that indicate the range of the elements we want to assign to a vector container. |
| insert() | This function is used to insert an element in a vector container. Following is its general declaration:<br>iterator insert(iterator position, const value_type value);<br>This function takes two arguments. The first argument position is an iterator type variable that indicates a position in a vector container where we want to insert an element and the second argument value is a constant value we want to insert in a vector container. The type of the second argument value is a value_type that indicates the type of the elements in a vector container. When this function inserts an element in a vector container then it returns an iterator that indicates the position of the inserted element. |
| push_back | This function is used to add an element to the end of a vector after its current last element and increase the size of the vector container by 1. Following is its general declaration:<br>void push_back(element);<br>This function takes one argument element that specifies an element we want to add at the end of a vector container. The program # 2 demonstrates this function in details. |
| pop_back() | This function is used to remove the last element of a vector and reduces its size by one. Following is its general declaration:<br>void pop_back();<br>The program # 3 demonstrates this function in details. |
| erase() | This function is used to remove a single element or a range of contiguous elements from a vector container and reduces its size by the number of elements removed. Following are the general declarations of the erase() function:<br>void erase( Iterator position);<br>void erase( Iterator start_position, Iterator end_position);<br>The first declaration of the erase() function removes a single element from a vector container at a time. It takes a single argument of type iterator that specifies the position of the element we want to delete. The second declaration of the erase() function removes a range of contiguous elements from a vector container. The second declaration of the erase() function takes two arguments of type iterator. The first argument start_position specifies the starting position or the first element of a range we want |
