
For example, you can use this header file to print the internal layout of an unordered set:

```cpp
// cont/unorderedset1.cpp
#include <unordered_set>
#include <iostream>
#include "buckets.hpp"

int main()
{
    // create and initialize an unordered set
    std::unordered_set<int> inset = { 1,2,3,5,7,11,13,17,19 };
    printHashTableState(inset);

    // insert some additional values (might cause rehashing)
    inset.insert({-7,17,33,4});
    printHashTableState(inset);
}
```

Comparing first and second call of printHashTableState(), the program might have the following output (details depend on the concrete platform layout and rehashing strategy of the standard library used):

| | |
|---|---|
| size: 9 | size: 12 |
| buckets: 11 | buckets: 23 |
| load factor: 0.818182 | load factor: 0.521739 |
| max load factor: 1 | max load factor: 1 |
| chaining style: singly-linked | chaining style: singly-linked |
| data: | data: |
| b[0]: 11 | b[0]: |
| b[1]: 1 | b[1]: 1 |
| b[2]: 13 2 | b[2]: 2 |
| b[3]: 3 | b[3]: 3 |
| b[4]: | b[4]: 4 |
| b[5]: 5 | b[5]: 5 -7 |
| b[6]: 17 | b[6]: |
| b[7]: 7 | b[7]: 7 |
| b[8]: 19 | b[8]: |
| b[9]: | b[9]: |
| b[10]: | b[10]: 33 |
| | b[11]: 11 |
| | b[12]: |
| | b[13]: 13 |
| | b[14]: |
| | b[15]: |
| | b[16]: |
| | b[17]: 17 |
| | b[18]: |
| | b[19]: 19 |
| | b[21]: |
| | b[22]: |

As another example for the application of the bucket interface, the following program creates a dictionary of string values mapped to other string values (compare this example with a corresponding version for maps in Section 7.8.5, page 348):

```cpp
// cont/unorderedmultimap.cpp

#include <unordered_map>
#include <string>
#include <iostream>
#include <utility>
#include "buckets.hpp"

using namespace std;

int main()
{
  // create and initialize an unordered multimap as dictionary
  std::unordered_multimap<string,string> dict = {
    {"day","Tag"},
    {"strange","fremd"},
    {"car","Auto"},
    {"smart","elegant"},
    {"trait","Merkmal"},
    {"strange","seltsam"}
  };
  printHashTableState(dict);

  // insert some additional values (might cause rehashing)
  dict.insert({{"smart","raffiniert"},
               {"smart","klug"},
               {"clever","raffiniert"}
              });
  printHashTableState(dict);

  // modify maximum load factor (might cause rehashing)
  dict.max_load_factor(0.7);
  printHashTableState(dict);
}
```

Again, the output of this program is implementation specific. For example, the output of this program might be as follows (slightly modified to fit the page width):

```
size: 6
buckets: 7
current load factor: 0.857143
max load factor: 1
rehashing style: singly
data:
b[0]: [day,Tag]
b[1]: [car,Auto]
b[2]:
b[3]: [smart,elegant]
b[4]: [trait,Merkmal]
b[5]: [strange,fremd]
b[6]: [strange,seltsam]
```

```
size: 9
buckets: 11
current load factor: 0.818182
max load factor: 1
rehashing style: singly
data:
b[0]: [smart,elegant]
b[1]: [smart,klug]
b[2]:
b[3]:
b[4]: [clever,raffiniert]
b[5]: [strange,seltsam]
b[6]: [strange,fremd]
b[7]:
b[8]: [strange,seltsam]
b[9]: [trait,Merkmal]
b[10]: [day,Tag]
```

```
size: 9
buckets: 17
current load factor: 0.529412
max load factor: 0.7
rehashing style: singly
data:
b[0]:
b[1]:
b[2]:
b[3]: [car,Auto]
b[4]:
b[5]: [smart,elegant]
b[6]: [smart,raffiniert]
b[7]:
b[8]: [day,Tag]
b[9]: [clever,raffiniert]
b[10]:
b[11]: [trait,Merkmal]
b[12]:
b[13]:
b[14]: [strange,fremd]
b[15]: [strange,seltsam]
b[16]:
```

Whereas on another platform the output of this program might be as follows (again, slightly modified to fit the page width):

```
size: 6
buckets: 11
current load factor: 0.545455
max load factor: 1
rehashing style: singly
data:
b[0]:
b[1]: [trait,Merkmal]
b[2]: [car,Auto]
b[3]: [day,Tag]
b[4]:
b[5]:
b[6]:
b[7]: [smart,elegant]
b[8]: [smart,elegant]
b[9]: [strange,seltsam]
b[10]: [strange,fremd]
```

```
size: 9
buckets: 11
current load factor: 0.818182
max load factor: 1
rehashing style: singly
data:
b[0]:
b[1]:
b[2]: [clever,raffiniert]
b[3]: [trait,Merkmal]
b[4]: [car,Auto]
b[5]: [day,Tag]
b[6]:
b[7]:
b[8]: [smart,elegant]
b[9]: [strange,fremd]
b[10]: [strange,seltsam]
```

```
size: 9
buckets: 13
current load factor: 0.692308
max load factor: 0.7
rehashing style: singly
data:
b[0]:
b[1]: [day,Tag]
b[2]:
b[3]: [smart,elegant]
b[4]: [clever,raffiniert]
b[5]: [smart,klug]
b[6]:
b[7]:
b[8]: [clever,raffiniert]
b[9]: [strange,seltsam]
b[10]: [strange,seltsam]
b[11]: [strange,fremd]
b[12]: [trait,Merkmal]
b[13]: [clever,raffiniert]
```

Note that in any case rehashing preserves the relative ordering of equivalent elements. However, the order of equivalent elements might not match the order of their insertion.

## 7.10 Other STL Containers

The STL is a framework. In addition to the standard container classes, the STL allows you to use other data structures as containers. You can use strings or ordinary arrays as STL containers, or you can write and use special containers that meet special needs. Doing so has the advantage that you can benefit from algorithms, such as sorting or merging, for your own type. Such a framework is a good example of the Open Closed Principle: open to extension; closed to modification.17

There are three different approaches to making containers "STL-able":

- 1. The invasive approach.18 You simply provide the interface that an STL container requires. In particular, you need the usual member functions of containers, such as begin() and end(). This approach is invasive because it requires that a container be written in a certain way.

- 2. The noninvasive approach.18 You write or provide special iterators that are used as an interface between the algorithms and special containers. This approach is noninvasive. All it requires is the ability to step through all the elements of a container, an ability that any container provides in some way.

- 3. The wrapper approach. Combining the two previous approaches, you write a wrapper class that encapsulates any data structure with an STL container-like interface.

This subsection first discusses strings as a standard container, which is an example of the invasive approach. It then covers an important standard container that uses the noninvasive approach: ordinary C-style arrays. However, you can also use the wrapper approach to access data of an ordinary array.

Whoever wants to write an STL container might also support the ability to get parametrized on different allocators. The C++ standard library provides some special functions and classes for programming with allocators and uninitialized memory. See Section 19.3, page 1026, for details.

### 7.10.1 Strings as STL Containers

The string classes of the C++ standard library (introduced and discussed in Chapter 13) are an example of the invasive approach of writing STL containers. Strings can be considered containers of characters. The characters inside the string build a sequence over which you can iterate to process the individual characters. Thus, the standard string classes provide the container interface of the STL. They provide the begin() and end() member functions, which return random-access iterators to iterate over a string. The string classes also provide some operations for iterators and iterator adapters. For example, push_back() is provided to enable the use of back inserters.

Note that string processing from the STL's point of view is a bit unusual. Normally you process strings as a whole object (you pass, copy, or assign strings). However, when individual character processing is of interest, the ability to use STL algorithms might be helpful. For example, you could read the characters with stream iterators, or you could transform string characters by making them
17 I first heard of the Open Closed Principle from Robert C. Martin, who himself heard it from Bertrand Meyer. 18 Instead of invasive and noninvasive, the terms intrusive and nonintrusive are sometimes used.
uppercase or lowercase. In addition, by using STL algorithms you can use a special comparison criterion for strings. The standard string interface does not provide that ability.

Section 13.2.14, page 684, discusses the STL aspects of strings in more detail and gives examples.

### 7.10.2 Ordinary C-Style Arrays as STL Containers

You can use ordinary C-style arrays as STL containers. However, ordinary C-style arrays are not classes, so they don't provide member functions such as begin() and end(), and you can't define member functions for them. Here, either the noninvasive approach or the wrapper approach must be used.

Using the noninvasive approach is simple. You need only objects that are able to iterate over the elements of an array by using the STL iterator interface. Such iterators already exist: ordinary pointers. An STL design decision was to use the pointer interface for iterators so that you could use ordinary pointers as iterators. This again shows the generic concept of pure abstraction. Anything that behaves like an iterator is an iterator. In fact, pointers are random-access iterators (see Section 9.2.5, page 438). The following example demonstrates how to use C-style arrays as STL containers since C++11:

```cpp
// cont/cstylearray1.cpp

#include <iterator>
#include <vector>
#include <iostream>

int main()
{
    int vals[] = { 33, 67, -4, 13, 5, 2 };

    // use begin() and end() for ordinary C arrays:
    std::vector<int> v(std::begin(vals), std::end(vals));

    // use global begin() and end() for containers:
    std::copy (std::begin(v), std::end(v),
               std::ostream_iterator<int>(std::cout, " "));
    std::cout << std::endl;
}
```

Here, we use a helper function defined in <iterator> and every container header, which allows using a global begin() and end() for ordinary C-style arrays. As you can see, for any ordinary C-style array, vals std::begin() and std::end() yield the corresponding begin and end to use it in the STL framework:
