
## Chapter 23 Standard Template Library

### 23.1 Introduction

One of the real strengths of C++ language is its support for template. A template allows the programmer to create classes and functions that are required for generic programming. A standard template library (STL) is another feature of C++ for generic programming developed by Alexander Stepanov and Meng Lee of Hewlett Packard. It is basically a collection of generic classes and functions for storing and processing data. Almost everything in STL is a template. Most of the popular C++ compilers support STL as a part of C++ class library. Due to the availability of large number of in-built functions and operators in STL, programmer develop efficient programs easily with minimum number of lines of source code. STL consists of C++ template classes to provide common programming data structures such as lists, vectors, string storage and manipulation. An important characteristic of STL is its portability that means it is not limited to a particular operating system. This book will not make an attempt to cover the entire STL, instead here, we will give an overview of STL and discuss the usage of STL with example of common algorithms and containers.

### 23.2 Components of Standard Template Library

STL is a collection of several components. The three basic components of STL are:

- 1. Containers
- 2. Algorithms
- 3. Iterators

STL components are available as a part of C++ standard library and are defined in the namespace std. To use STL components, we must include the directive using namespace std. These components work in associated manner and can be used for different programming problems. The next section discusses these components and their applicability for programming different problems.

#### 23.2.1 Containers

A container is a collection of objects for storing data. It is a way data is organized in memory. Container contains data or other objects. Since containers are implemented by template classes, they can be customized to hold data of heterogeneous type. STL supports containers of ten different types categorized into three main types:

- (i) Sequence containers
- (ii) Associated containers
- (iii) Derived containers

Each of the container classes has several functions for manipulating the data available in that particular class. Table 23.1 lists the different STL container classes and their usage

| Container | Category | Defined in the header file | Purpose |
|---|---|---|---|
| Vector | Sequence | <vector> | A type of array which is dynamic in nature and permits insertion and deletion of data items at the back. Elements can be accessed directly. |
| List | Sequence | <list> | A bidirectional linear list. Here insertion and deletion can be done at any position |
| Deque | Sequence | <deque> | Insertion and deletion can be at both the ends of the queue. It is a double-ended queue. Similar to vector permits direct access. |
| Set | Associated | <set> | Stores unique data items |
| Multiset | Associated | <set> | Stores data items which may not be unique. |
| Map | Associated | <map> | A container for storing unique key or value pair. There is one-to-one association between key and value. |
| Multimap | Associated | <map> | Similar to map container storing key/value pair but a single key may be associated with multiple values. |
| Stack | Derived | <stack> | Data items are removed in the reverse order in which they are inserted. It is a last in first out. |
| Queue | Derived | <queue> | Data items are removed in the same order in which they are inserted. It is a first in first out list. |
| Priority queue | Derived | <queue> | Data items are removed based on their priority. |

(i) Sequence containers: These containers store elements in a linear fashion. They allow sequential and random access to the members of the container. They contain features for controlling common programming operations. The elements of the sequence container are related to each other by its position and it is referenced by its position in the sequence. The schematic representation of data items in a sequence container is shown in Fig. 23.1. STL provides three different sequence containers:

- (a) Vector
- (b) List
- (c) Deque

![](img/bc211b2924a9211e08d4110028fe6150_652_0.png)

Fig. 23.1 Sequence container class.

Let us consider each of these sequence containers in detail and their functionality.

**(a) Vector** A vector is similar to an array in that it stores elements of same data type and the elements are stored in consecutive location. An array has a fixed size, which cannot be altered during execution. But in many situations, the size of the array cannot be determined in advance. If more memory is allocated, some of the memory locations may remain unutilized if less number of elements is stored. On the other hand, to store more elements than the specified size, the program needs to be recompiled after altering the size specified. A vector is a way to overcome the above-mentioned drawbacks of an array and, hence, it is nothing but dynamic array. The size of the vector is arbitrary in nature and allows quick access to its elements and, hence, vector is more efficient than an array.

Whenever a new element is added to a vector beyond its specified size, the vector expands and permits the insertion of new element. It is defined in the header file <vector>. Vector permits direct access to its element.

### Advantages:

- Size is not fixed and is more suitable for real-time application.
- Permits random access.
- Quick to insert or delete element at the end.

### Disadvantages:

- Insertion and deletion in the middle is slow.
- Elements of same type can be stored.

### Table 23.2 Functions of Vector Class

| Function name | Purpose |
|---|---|
| Swap() | Interchanges the elements of two vectors |
| Size() | Returns the number of elements |
| Resize() | Alters the size of the vector |
| Push_back() | Inserts a new element at the end |
| Pop_back() | Removes the last element |
| Insert() | Inserts new items in the vector |
| Erase() | Removes the specified elements |
| Empty() | Checks whether the given vector is empty |
| End() | Provides reference to the end of the vector |
| Clear() | Removes all the elements of the vector and size becomes 0 |
| Capacity() | Provides the capacity of the vector |
| Begin() | Provides reference to the first element of the vector |
| Back() | Provides reference to the last element |
| At() | Provides reference to an element |

The general syntax of declaration of vector is

```
vector<type> vobject
```

where vector is the container class, type specifies the type of element in the vector and vobject is vector object name.

### EXAMPLE

- `vector<int> v` declares vector object v for storing integer elements.
- `vector<float> f` declares vector object f for storing float elements.
- `vector<int> v(10)` declares vector object v for storing 10 integer elements

### Program 23.1 To Illustrate The Usage of Vector Class Templates

```
#include<iostream.h>
#include<vector>
using namespace std;

int main(void)
{
    vector<int> x;
    int i, n;

    cout << "enter the number of elements to store in the vector" <<
    endl;
    cin >> n;

    // Add n elements to vector object
    for(i = 0; i < n; i++)
    {
        cout << "enter a integer number" << endl;
        cin >> num;

        // Add num to vector object
        x.push_back(num);
    }

    // Display the contents of newly created vector
    for(i = 0; i < n; i++)
        cout << x[i] << endl;

    // 100 is added as n+1 element in x
    x.push_back(100);

    // Display the size after insertion
    cout << "Vector size become" << x.size() << endl;
    // Display the elements of the vector after insertion of new element
    for(i = 0; i < x.size(); i++)
        cout << x[i] << endl;
    // Declares an iterator it and initialize it to points to the first element of the vector
    vector<int>::iterator it = x.begin();
    it++; // Now the iterator points to the second element after increment
    x.insert(it, 100); // Now 100 is inserted as the second element
    // Display the new content of the vector
    for(i = 0; i < x.size(); i++)
        cout << x[i] << endl;
    return 0;
}
```

### Explanation

In Program 23.1, x is declared as a vector object to store int data items. The statement x.begin() + 2 refers to third element while x.begin() + 4 refers to the 5th element of the vector.

**(b) List** A list is another sequence container which permits bidirectional access. This behaves like a doubly linked list in which each element not only points to its next element but also to its previous element. It is defined in the header file <list>. Similar to the vector, the list also provides a number of functions for manipulating its elements. The list container elements are accessed using an iterator, which is similar to the pointer. Insertion and deletion of elements from the middle can perform efficiently on the list.

### Advantages:

- Permits bidirectional access.

### Disadvantages:

- Access of the element is sequential and hence slow
