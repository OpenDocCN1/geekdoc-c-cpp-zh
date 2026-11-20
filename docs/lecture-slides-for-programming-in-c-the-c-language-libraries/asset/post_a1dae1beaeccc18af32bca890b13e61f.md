
# Intrusive Doubly-Linked List: Code

```
1 // type encapsulating links for list (i.e., part of list node)
2 template <class T> struct list_hook {
3 // ...
4 T* next_; // pointer to next node in list
5 T* prev_; // pointer to previous node in list
6 };
7
8 // iterator class (C determines if const_iterator)
9 template <class T, list_hook<T> T::* P, bool C> class list_iterator {
10 // ...
11 // node_ptr is either T* or const T* depending on C
12 node_ptr node_; // pointer to node of referenced element
13 node_ptr const* tail_; // pointer to list tail node pointer
14 };
15
16 template <class T, list_hook<T> T::* P> class list {
17 // ...
18 T* head_; // pointer to first node in list
19 T* tail_; // pointer to last node in list
20 std::size_t size_; // number of elements in list
21 };
```

```
// list node with user data
struct Widget {
  // ...
  list_hook<Widget> hook; // public
  // ...
};
// type for list of Widget objects
using Widget_list = list<Widget, &Widget::hook>;
```

### List
head_
tail_
size_ 3

### Widget
hook
next_
prev_ 0

### Widget
hook
next_
prev_

### Widget
hook
next_ 0
prev_

### Iterator
node_
tail_

# Remarks on Intrusive Doubly-Linked List

- node pointer and value pointer are equivalent (i.e., pointers to next and previous nodes have type T*)

- storage cost of iterator is two pointers (but one pointer would be more desirable)

- iterator state requires pointer to list tail pointer in order to handle case of decrementing end iterator (which has null node pointer)

- implementation does not require any non-portable constructs

- intrusive doubly-linked list with sentinel node is circular doubly-linked list with dummy node that serves as sentinel (instead of using null pointer)

- value type (which stores user data) and node type (which is used to maintain list) are distinct

- in particular, value type contains node type as data member

- effectively sentinel node makes list circular

- in order for elements of type T to be used with container, T must include special type as data member (which encapsulates next/previous pointers for linked list)

```
1 // list node class
2 struct list_hook {
3 // ...
4 list_hook* next_; // pointer to next node in list
5 list_hook* prev_; // pointer to previous node in list
6 };
7
8 // list traits class (no data members)
9 template <class T, list_hook<T> T::* P> class list_traits {
10 // functions for mapping between object and node pointers
11 };
12
13 // list iterator class (C determines if const_iterator)
14 template <class T, list_hook<T> T::* P, bool C> class list_iterator :
15 list_traits<T, P>{
16 // ...
17 list_hook* node_; // pointer to node of referenced element
18 };
19
20 // list
21 template <class T, list_hook<T> T::* P> class list :
22 list_traits<T, P> {
23 // ...
24 list_hook node_; // sentinel node
25 std::size_t size_; // number of elements in list
26 };
```

```
1 // list node with user data
2 struct Widget {
3 // ...
4     list_hook hook; // public
5 // ...
6 };
7
8 // type of list of Widget objects
9 using Widget_list = list<Widget, &Widget::hook>;
```

### List
node_
next_ [ ]
prev_ [ ]
size_ [3]

### Widget
...
hook
next_ [ ]
prev_ [ ]
...

### Widget
...
hook
next_ [ ]
prev_ [ ]
...

### Widget
...
hook
next_ [ ]
prev_ [ ]
...

### Iterator
node_ [ ]

# Remarks on Intrusive Doubly-Linked List With Sentinel Node

- circular list avoids many special cases in implementation of list class (since circular list never empty and list has no beginning or end)

- node and value types are distinct (i.e., node pointers are of type `list_hook`, not T)

- storage cost of iterator is one pointer

- implementation requires non-portable construct to determine value pointer from node pointer

- determining value pointer from node pointer cannot work in all cases (in particular, if value type uses virtual inheritance)

- limitations on what types can be placed in container

- another variation on this intrusive list approach can be obtained by using inheritance to add required list state to user's type (instead of adding by data members), which has some advantages

# Examples of Intrusive Containers

- as of C++17, all container classes in standard library are nonintrusive

- Boost library has good selection of intrusive containers, which includes (amongst others):

- boost::intrusive::slist (intrusive singly-linked list)

- boost::intrusive::list (intrusive doubly-linked list)

- boost::intrusive::set (intrusive set/map)

- boost::intrusive::multiset (intrusive multiset/multimap)

- boost::intrusive::unordered_set (intrusive unordered set/map)

- boost::intrusive::unordered_multiset (intrusive unordered multiset/multimap)

- boost::intrusive_ptr (intrusive reference-counted smart pointer)

# Section 6.3.8

# Miscellany

- for reasons of efficiency or functionality (or even correctness), often necessary to:
  - separate memory allocation from construction
  - separate memory deallocation from destruction

- operator new can be used to perform only memory allocation (without construction)

- placement new can be used to perform only construction (without memory allocation)

- operator delete can be used to perform only memory deallocation (without destruction)

- direct invocation of destructor can be used to perform only destruction (without memory deallocation)

- allocator type provides interface that decouples allocation/deallocation and construction/destruction

- numerous convenience functions provided by standard library for dealing with uninitialized storage

# Section 6.3.9

# References

1. T. H. Cormen, C. E. Leiserson, R. L. Rivest, and C. Stein. *Introduction to Algorithms*. MIT Press, Cambridge, MA, USA, 3rd edition, 2009.

2. N. Dale. *C++ Plus Data Structures*. Jones and Bartlett, Sudbury, MA, USA, 3rd edition, 2003.

3. M. A. Weiss. *Data Structures and Algorithm Analysis in C++*. Pearson, Boston, MA, USA, 4th edition, 2014.

4. F. M. Carrano and J. J. Prichard. *Data Abstraction and Problem Solving With C++: Walls and Mirrors*. Addison Wesley, 3rd edition, 2001.

5. A. Drozdek. *Data Structures and Algorithms in C++*. Brooks/Cole, Pacific Grove, CA, USA, 2nd edition, 2001.

6. G. Adelson-Velskii and E. M. Landis. An algorithm for the organization of information.
Proc. of the USSR Academy of Sciences, 146:263–266, 1962.
In Russian.

7. R. Bayer. Symmetric binary B-trees: Data structure and maintenance algorithms.
Acta Informatica, 1(4):290–306, 1972.

8. Boost C++ Libraries Web Site, http://www.boost.org.

9. M. Austern, The Standard Librarian: Defining Iterators and Const Iterators, Dr. Dobb's Journal, Jan. 2001, Available online at http://www.drdobbs.com/the-standard-librarian-defining-iterato/184401331.

10. R. Matthethat, Implementing Splay Trees in C++, Dr. Dobb's Journal, Sept. 2005, Available online at http://www.drdobbs.com/cpp/implementing-splay-trees-in-c/184402007.

# Section 6.4

# Finite-Precision Arithmetic

# Code Example

What do each of the following functions output when executed?

```
void func1() {
  double x = 0.1;
  double y = 0.3;
  double z = 0.4;
  if (x + y == z) {
    std::cout << "true\n";
  } else {
    std::cout << "false\n";
  }
}
```

```
void func2() {
  double x = 1e50;
  double y = -1e50;
  double z = 1.0;
  if (x + y + z == z + y + x) {
    std::cout << "true\n";
  } else {
    std::cout << "false\n";
  }
}
```

```
void func3() {
  for (double x = 0.0; x != 1.0; x += 0.1) {
    std::cout << "hello\n";
  }
}
```

- Note: All numbers are base 10, unless explicitly indicated otherwise.

- What is the representation of 1/3 in base 3?
  1/3 = 0.3̅ = 0.1₃

- What is the representation of 1/10 in base 2?
  1/10 = 0.1 = 0.00011₂

- A number may have a representation with a finite number of non-zero digits in one particular number base but not in another.

- Therefore, when a value must be represented with a limited number of significant digits, the number base matters (i.e., affects the approximation error).

- For example, in base 2, 1/10 cannot be represented exactly using only a finite number of significant digits.
  0.00011₂ = 0.09375
  0.000110011₂ = 0.099609375
  ...
